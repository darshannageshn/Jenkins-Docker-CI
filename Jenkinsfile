
pipeline {
    agent any

    environment {
        DOCKERHUB_USERNAME = "darshannageshn"
        IMAGE_NAME = "abh-app"
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
    steps {
        bat '"C:/Users/hithe_20kpkg8/AppData/Local/Python/pythoncore-3.14-64/python.exe" app.py'
    }
}

        stage('3. Build & Tag Docker Image') {
            steps {
                bat "docker build -t ${DOCKERHUB_USERNAME}/${IMAGE_NAME}:${BUILD_NUMBER} -t ${DOCKERHUB_USERNAME}/${IMAGE_NAME}:latest ."
            }
        }

        stage('4. Push Image to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DH_USER',
                    passwordVariable: 'DH_TOKEN'
                )]) {

                    bat 'echo %DH_TOKEN% | docker login -u %DH_USER% --password-stdin'

                    bat "docker push ${DOCKERHUB_USERNAME}/${IMAGE_NAME}:${BUILD_NUMBER}"

                    bat "docker push ${DOCKERHUB_USERNAME}/${IMAGE_NAME}:latest"
                }
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded! Image pushed successfully to Docker Hub."
        }

        failure {
            echo "Pipeline failed. Check Console Output."
        }
    }
}
