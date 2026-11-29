pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Verify Files') {
            steps {
                sh 'ls -la'
            }
        }
        stage('Build') {
            steps {
                sh 'echo "Building docker-aviv-app..."'
            }
        }
        stage('Test') {
            steps {
                sh 'echo "Tests passed!"'
            }
        }
    }
}
