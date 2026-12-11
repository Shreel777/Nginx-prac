
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        DOCKERHUB_USER = "shreel1928"
        DOCKERHUB_REPO = "nginx-repo"

        IMAGE_NAME = "shreel1928/nginx-repo"

        CONTAINER_NAME = "nginx-dockerhub-app"
        HOST_PORT = "18088"
        CONTAINER_PORT = "80"

        PREVIOUS_IMAGE = ""
        DEPLOYMENT_STARTED = "false"
        DEPLOYMENT_SUCCESS = "false"
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code from GitHub'

                checkout scm

                sh '''
                    echo "Current workspace:"
                    pwd

                    echo "Project files:"
                    ls -la
                '''
            }
        }

        stage('Verify Source Code') {
            steps {
                sh '''
                    echo "Checking required files"

                    test -f dockerfile
                    test -f nginx/html/index.html

                    echo "Dockerfile:"
                    cat dockerfile

                    echo "nginx application files verified"
                '''
            }
        }

        
        stage('Build Docker Image') {
            steps {
                sh '''
                    echo "Building nginx Docker image"

                    docker build \
                      -t ${IMAGE_NAME}:${BUILD_NUMBER} \
                      .

                    docker tag \
                      ${IMAGE_NAME}:${BUILD_NUMBER} \
                      ${IMAGE_NAME}:latest
                '''
            }
        }

        stage('Verify Docker Image') {
            steps {
                sh '''
                    echo "Checking Docker images"

                    docker images | grep nginx-cicd

                    docker image inspect \
                      ${IMAGE_NAME}:${BUILD_NUMBER}

                    echo "Image verification successful"
                '''
            }
        }

        stage('Docker Hub Login') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_PASSWORD" | docker login \
                          -u "$DOCKER_USERNAME" \
                          --password-stdin
                    '''
                }
            }
        }

      
        stage('Tag Docker Hub Image') {
            steps {
                sh '''
                    echo "Tagging image for Docker Hub"

                    docker tag \
                      ${IMAGE_NAME}:${BUILD_NUMBER} \
                      ${IMAGE_NAME}:${BUILD_NUMBER}

                    docker tag \
                      ${IMAGE_NAME}:${BUILD_NUMBER} \
                      ${IMAGE_NAME}:latest

                    docker images | grep nginx-cicd
                '''
            }
        }

   
        stage('Push to Docker Hub') {
            steps {
                sh '''
                    echo "Pushing versioned image"

                    docker push ${IMAGE_NAME}:${BUILD_NUMBER}

                    echo "Pushing latest image"

                    docker push ${IMAGE_NAME}:latest
                '''
            }
        }

 
        stage('Pull from Docker Hub') {
            steps {
                sh '''
                    echo "Pulling image from Docker Hub"

                    docker pull ${IMAGE_NAME}:${BUILD_NUMBER}

                    docker images | grep nginx-cicd
                '''
            }
        }

    
        stage('Capture Previous Deployment') {
            steps {
                script {
                    def previous = sh(
                        script: """
                            docker inspect \
                              --format='{{.Config.Image}}' \
                              ${CONTAINER_NAME} 2>/dev/null || true
                        """,
                        returnStdout: true
                    ).trim()

                    env.PREVIOUS_IMAGE = previous

                    echo "Previous image: ${env.PREVIOUS_IMAGE}"
                }
            }
        }

        
        stage('Deploy Nginx') {
            steps {
                script {
                    env.DEPLOYMENT_STARTED = "true"
                }

                sh '''
                    echo "Removing previous application container"

                    docker rm -f ${CONTAINER_NAME} || true

                    echo "Starting new nginx container"

                    docker run -d \
                      --name ${CONTAINER_NAME} \
                      --restart unless-stopped \
                      -p ${HOST_PORT}:${CONTAINER_PORT} \
                      ${IMAGE_NAME}:${BUILD_NUMBER}

                    echo "Deployment container started"

                    docker ps
                '''
            }
        }

        

     
        stage('Verify Deployment') {
            steps {
                sh '''
                    echo "Checking running container"

                    docker ps --filter name=${CONTAINER_NAME}

                    echo "Checking nginx logs"

                    docker logs --tail 30 ${CONTAINER_NAME}

                    echo "Application URL:"
                    echo http://10.0.0.48:${HOST_PORT}
                '''
            }

            post {
                success {
                    script {
                        env.DEPLOYMENT_SUCCESS = "true"
                    }
                }
            }
        }
    }

    // Post-build actions
    post {

        success {
            echo '======================================'
            echo 'APACHE CI/CD PIPELINE SUCCESSFUL'
            echo '======================================'

            echo "Docker Hub image: ${IMAGE_NAME}:${BUILD_NUMBER}"
            echo "Application URL: http://10.0.0.48:${HOST_PORT}"
        }

        failure {
            echo 'Pipeline failed. Checking rollback conditions.'

            script {
                if (env.DEPLOYMENT_STARTED == "true" &&
                    env.PREVIOUS_IMAGE?.trim()) {

                    echo "Restoring previous image: ${env.PREVIOUS_IMAGE}"

                    sh """
                        docker rm -f ${CONTAINER_NAME} || true

                        docker run -d \
                          --name ${CONTAINER_NAME} \
                          --restart unless-stopped \
                          -p ${HOST_PORT}:${CONTAINER_PORT} \
                          '${env.PREVIOUS_IMAGE}'
                    """

                    echo 'Previous container restoration attempted.'

                } else {
                    echo 'No previous deployment available for rollback.'
                }
            }
        }

        always {
            echo 'Logging out of Docker Hub'

            sh 'docker logout || true'

            echo 'Pipeline execution finished.'
        }
    }
}

