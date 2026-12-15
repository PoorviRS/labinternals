
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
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
                bat 'python app.py'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                bat 'dir'
                bat 'docker build -t localhost:5000/abh-app:%BUILD_NUMBER% .'
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                bat 'docker push localhost:5000/abh-app:%BUILD_NUMBER%'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }
    }
}
