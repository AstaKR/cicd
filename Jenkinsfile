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
                sh '''
                    docker build -t django-app:${BUILD_NUMBER} .
                    docker tag django-app:${BUILD_NUMBER} django-app:latest
                '''
            }
        }

        stage('Run Tests') {
            steps {
                sh '''
                    docker run --rm django-app:latest python manage.py test
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker compose down
                    docker compose up -d --build
                '''
            }
        }
    }

    post {
        success {
            echo 'Deployment successful!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}
