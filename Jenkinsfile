pipeline {
    agent any

    environment {
        DOCKER_CREDS = credentials('dockerhub-creds')
        GITHUB_CREDS = credentials('github-creds')
        IMAGE_NAME   = "docker-aviv-app"
        GITOPS_REPO  = "github.com/avivshavit2001-sys/gitops.git"
        DEPARTMENT   = "hr"
        ENV_NAME     = "dev"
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
        stage('Update GitOps') {
            steps {
                sh '''
                    set -e
                    rm -rf gitops-repo
                    git clone "https://$GITHUB_CREDS_USR:$GITHUB_CREDS_PSW@$GITOPS_REPO" gitops-repo
                    mkdir -p "gitops-repo/systems/$DEPARTMENT/$ENV_NAME"
                    helm template "$IMAGE_NAME" ./chart \
                        --set image.repository="$DOCKER_CREDS_USR/$IMAGE_NAME" \
                        --set image.tag="$BUILD_NUMBER" \
                        > "gitops-repo/systems/$DEPARTMENT/$ENV_NAME/$IMAGE_NAME.yaml"
                    cd gitops-repo
                    git config user.name "Jenkins CI"
                    git config user.email "jenkins@local"
                    git add "systems/$DEPARTMENT/$ENV_NAME/$IMAGE_NAME.yaml"
                    git diff --cached --quiet || git commit -m "Update $IMAGE_NAME to build $BUILD_NUMBER"
                    git push origin main
                    cd ..
                    rm -rf gitops-repo
                '''
            }
        }
    }
}