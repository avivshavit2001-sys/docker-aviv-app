pipeline {
    agent any

    environment {
        DOCKER_CREDS = credentials('dockerhub-creds')
        IMAGE_NAME = "docker-aviv-app"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t "$DOCKER_CREDS_USR/$IMAGE_NAME:$BUILD_NUMBER" -t "$DOCKER_CREDS_USR/$IMAGE_NAME:latest" .'
            }
        }
        stage('Push to Docker Hub') {
            steps {
                sh '''
                    echo "$DOCKER_CREDS_PSW" | docker login -u "$DOCKER_CREDS_USR" --password-stdin
                    docker push "$DOCKER_CREDS_USR/$IMAGE_NAME:$BUILD_NUMBER"
                    docker push "$DOCKER_CREDS_USR/$IMAGE_NAME:latest"
                    docker logout
                '''
            }
        }
    }
}
