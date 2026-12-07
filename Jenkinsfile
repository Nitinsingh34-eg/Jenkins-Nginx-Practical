pipeline {

    agent any

    environment {
        DOCKER_IMAGE = "nitindevops01/nitin-website:v1"
        CONTAINER_NAME = "nitin-nginx"
    }

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {

        stage('Checkout Code') {
            steps {
                echo 'Pulling code from GitHub'
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $DOCKER_IMAGE .'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login \
                        -u "$DOCKER_USER" --password-stdin

                        docker push $DOCKER_IMAGE
                    '''
                }
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                    docker rm -f nitin-nginx || true

                    docker run -d \
                    --name nitin-nginx \
                    -p 8082:80 \
                    $DOCKER_IMAGE
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'sleep 3'
                sh 'curl -f http://localhost:8082'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Website deployed!'
        }

        failure {
            echo 'FAILURE: Pipeline failed!'
        }

        always {
            sh 'docker logout || true'
            echo 'Docker logout completed'
        }
    }
}
