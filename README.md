pipeline {
    agent any

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'main',
                url: ''https://github.com/shankarsimbu460-crypto/my-java-webapp1.git'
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
![Uploading image.png…]()
