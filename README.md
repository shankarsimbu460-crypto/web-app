pipeline {
    agent any

    stages {

        stage('Checkout Code') {
            steps {
                echo "Code already checked out from GitHub"
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t mywebapp:v1 .'
            }
        }

        stage('Run Docker Container') {
            steps {
                sh '''
                docker rm -f mywebapp || true
                docker run -d -p 8080:80 --name mywebapp mywebapp:v1
                '''
            }
        }
    }
}
