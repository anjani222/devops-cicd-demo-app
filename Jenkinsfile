pipeline {
    agent any

    stages {
        stage('Build and Test') {
            steps {
                sh 'chmod +x mvnw'
                sh './mvnw clean package'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t devops-cicd-demo-app .'
            }
        }
    }
}