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

        stage('Push Docker Image') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker tag devops-cicd-demo-app:latest $DOCKER_USER/devops-cicd-demo-app:latest
                        docker push $DOCKER_USER/devops-cicd-demo-app:latest
                    '''
                }
            }
        }

        stage('Deploy Application') {
    steps {
        sh '''
            docker pull hianjanijha/devops-cicd-demo-app:latest
            docker rm -f devops-cicd-container || true
            docker run -d -p 8081:8080 --name devops-cicd-container hianjanijha/devops-cicd-demo-app:latest
        '''
    }
}
    }
}