
pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'yashikaagrawal/url-shortener'
        NODE_IMAGE = 'node:26-alpine'
    }

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install and Test') {
            steps {
                sh '''
                    set -e

                    REDIS_CONTAINER="url-shortener-ci-redis-${BUILD_NUMBER}"

                    docker run -d \
                        --name "$REDIS_CONTAINER" \
                        --health-cmd "redis-cli ping" \
                        --health-interval 2s \
                        --health-timeout 1s \
                        --health-retries 15 \
                        redis:7-alpine

                    cleanup() {
                        docker rm -f "$REDIS_CONTAINER" >/dev/null 2>&1 || true
                    }

                    trap cleanup EXIT

                    STATUS=""

                    for i in $(seq 1 30); do
                        STATUS=$(docker inspect \
                            -f '{{.State.Health.Status}}' \
                            "$REDIS_CONTAINER")

                        if [ "$STATUS" = "healthy" ]; then
                            break
                        fi

                        sleep 1
                    done

                    if [ "$STATUS" != "healthy" ]; then
                        echo "Redis did not become healthy"
                        exit 1
                    fi

                    docker run --rm \
                        --link "$REDIS_CONTAINER:redis" \
                        -u "$(id -u):$(id -g)" \
                        -e HOME=/tmp \
                        -e REDIS_HOST=redis \
                        -e REDIS_PORT=6379 \
                        -v "$WORKSPACE:/workspace" \
                        -w /workspace \
                        ${NODE_IMAGE} \
                        sh -lc "npm ci && npm test"
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build \
                        -t ${DOCKER_IMAGE}:${BUILD_NUMBER} .
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    sh '''
                        set +x

                        echo "$DOCKER_TOKEN" | docker login \
                            -u "$DOCKER_USER" --password-stdin

                        docker push ${DOCKER_IMAGE}:${BUILD_NUMBER}

                        docker logout
                    '''
                }
            }
        }

        stage('Verify EKS Access') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'aws-jenkins-deploy',
                    usernameVariable: 'AWS_ACCESS_KEY_ID',
                    passwordVariable: 'AWS_SECRET_ACCESS_KEY'
                )]) {
                    sh '''
                        set -e
                        set +x
                        export AWS_DEFAULT_REGION=us-east-1

                        aws sts get-caller-identity

                        aws eks update-kubeconfig \
                            --name url-shortener-lab \
                            --region us-east-1 \
                            --alias jenkins-url-shortener-eks \
                            --kubeconfig "$WORKSPACE/kubeconfig"

                        kubectl --kubeconfig "$WORKSPACE/kubeconfig" \
                            get deployment url-shortener \
                            --namespace url-shortener
                    '''
                }
            }
        }

        stage('Deploy to EKS') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'aws-jenkins-deploy',
                    usernameVariable: 'AWS_ACCESS_KEY_ID',
                    passwordVariable: 'AWS_SECRET_ACCESS_KEY'
                )]) {
                    sh '''
                        set -e
                        set +x
                        export AWS_DEFAULT_REGION=us-east-1

                        KUBECONFIG="$WORKSPACE/kubeconfig"
                        NAMESPACE="url-shortener"
                        DEPLOYMENT="url-shortener"
                        IMAGE="${DOCKER_IMAGE}:${BUILD_NUMBER}"

                        CONTAINER_NAME=$(kubectl \
                            --kubeconfig "$KUBECONFIG" \
                            get deployment "$DEPLOYMENT" \
                            --namespace "$NAMESPACE" \
                            -o jsonpath='{.spec.template.spec.containers[0].name}')

                        if [ -z "$CONTAINER_NAME" ]; then
                            echo "Could not find app container name"
                            exit 1
                        fi

                        echo "Deploying image: $IMAGE"
                        echo "Container: $CONTAINER_NAME"

                        kubectl --kubeconfig "$KUBECONFIG" \
                            set image deployment/"$DEPLOYMENT" \
                            "$CONTAINER_NAME=$IMAGE" \
                            --namespace "$NAMESPACE"

                        kubectl --kubeconfig "$KUBECONFIG" \
                            rollout status deployment/"$DEPLOYMENT" \
                            --namespace "$NAMESPACE" \
                            --timeout=180s

                        echo "Deployment completed successfully."
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'CI tests, Docker build, Docker Hub push, EKS verification, and deployment completed!'
        }

        failure {
            echo 'Pipeline failed. Check the Jenkins console output.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
