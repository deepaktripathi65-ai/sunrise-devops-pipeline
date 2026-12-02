pipeline {
    agent any

    options {
        skipDefaultCheckout()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'docker build -t sunrise-web:v1 .'
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker rm -f sunrise-container || true'
                sh 'docker run -d --name sunrise-container -p 8082:80 sunrise-web:v1'
            }
        }

        stage('Test') {
            steps {
                sh 'curl --retry 5 --retry-connrefused --retry-delay 2 -f http://localhost:8082'
            }
        }
    }
}
