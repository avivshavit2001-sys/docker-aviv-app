pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Build Docker Image') {
            steps {
                sh "docker build -t docker-aviv-app:${BUILD_NUMBER} ."
            }
        }
        stage('Verify Image') {
            steps {
                sh "docker images | grep docker-aviv-app"
            }
        }
    }
}
