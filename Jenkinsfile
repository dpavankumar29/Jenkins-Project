pipeline {
    agent any

    stages {

        stage('Build Maven') {
            steps {
                bat 'mvn clean package'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t pavankumar1605/jenkins-app:v1 .'
            }
        }

        stage('Push Docker Image') {
            steps {
                bat 'docker push pavankumar1605/jenkins-app:v1'
            }
        }
    }
}