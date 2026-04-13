pipeline {

    agent any

    environment {
        DOCKER_IMAGE     = "gowdamohan2/cicd-e2e"
        IMAGE_TAG        = "${BUILD_NUMBER}"
        GIT_REPO         = "https://github.com/Gowdamohan2/jenkins-end-to-end-ci-cd.git"
        GIT_CREDENTIALS  = "github-credentials"
        DOCKER_CREDENTIALS = "dockerhub-credentials"
    }

    stages {

        stage('Checkout App Source') {
            steps {
                git credentialsId: "${GIT_CREDENTIALS}",
                    url: "${GIT_REPO}",
                    branch: 'main'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    sh "docker build -t ${DOCKER_IMAGE}:${IMAGE_TAG} ."
                    sh "docker tag ${DOCKER_IMAGE}:${IMAGE_TAG} ${DOCKER_IMAGE}:latest"
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: "${DOCKER_CREDENTIALS}",
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh """
                        echo "\$DOCKER_PASS" | docker login -u "\$DOCKER_USER" --password-stdin
                        docker push ${DOCKER_IMAGE}:${IMAGE_TAG}
                        docker push ${DOCKER_IMAGE}:latest
                    """
                }
            }
        }

        stage('Update K8S Manifest & Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: "${GIT_CREDENTIALS}",
                    usernameVariable: 'GIT_USER',
                    passwordVariable: 'GIT_PASS'
                )]) {
                    sh """
                        sed -i "s|image: ${DOCKER_IMAGE}:.*|image: ${DOCKER_IMAGE}:${IMAGE_TAG}|g" deploy/deploy.yaml
                        git config user.email "jenkins@ci.local"
                        git config user.name "Jenkins"
                        git add deploy/deploy.yaml
                        git commit -m "ci: update image tag to ${IMAGE_TAG} [skip ci]"
                        git push https://\${GIT_USER}:\${GIT_PASS}@github.com/Gowdamohan2/jenkins-end-to-end-ci-cd.git HEAD:main
                    """
                }
            }
        }
    }

    post {
        success {
            echo "✅ Build ${BUILD_NUMBER} pushed. ArgoCD will sync automatically."
        }
        failure {
            echo "❌ Pipeline failed at build ${BUILD_NUMBER}."
        }
    }
}
