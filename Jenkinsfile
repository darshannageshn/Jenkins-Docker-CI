
pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    environment {
        DOCKERHUB_USERNAME = "darshannageshn"
        IMAGE_NAME = "abh-app"
        PYTHON_PATH = "C:/Users/USER/AppData/Local/Python/pythoncore-3.14-64/python.exe"
        DOCKER_PATH = "C:/Program Files/Docker/Docker/resources/bin/docker.exe"
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                echo 'Downloading source code from GitHub'
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                echo 'Running Python application'
                bat '"%PYTHON_PATH%" --version'
                bat '"%PYTHON_PATH%" app.py'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                echo 'Building Docker image'

                bat '"%DOCKER_PATH%" --version'

                bat '"%DOCKER_PATH%" build -t %DOCKERHUB_USERNAME%/%IMAGE_NAME%:%BUILD_NUMBER% -t %DOCKERHUB_USERNAME%/%IMAGE_NAME%:latest .'

                echo 'Docker image built and tagged successfully'
            }
        }

        stage('4. Push Image to Docker Hub') {
            steps {
                echo 'Logging into Docker Hub'

                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DH_USER',
                        passwordVariable: 'DH_TOKEN'
                    )
                ]) {

                    bat 'echo %DH_TOKEN% | "%DOCKER_PATH%" login -u "%DH_USER%" --password-stdin'

                    bat '"%DOCKER_PATH%" push %DOCKERHUB_USERNAME%/%IMAGE_NAME%:%BUILD_NUMBER%'

                    bat '"%DOCKER_PATH%" push %DOCKERHUB_USERNAME%/%IMAGE_NAME%:latest'
                }

                echo 'Docker images pushed successfully to Docker Hub'
            }
        }
    }

    post {

        success {
            echo '======================================'
            echo 'PIPELINE EXECUTED SUCCESSFULLY!'
            echo 'Docker image pushed to Docker Hub.'
            echo '======================================'
        }

        failure {
            echo 'PIPELINE FAILED!'
            echo 'Check Console Output for errors.'
        }

        always {
            echo 'Jenkins pipeline execution completed.'
        }
    }
}
