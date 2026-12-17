
pipeline {
    agent any

    tools {
        maven 'Maven'
    }

    stages {
        stage('Build and Test') {
            steps {
                bat 'mvn clean verify'
            }
        }

        stage('Docker Build') {
            steps {
                bat 'docker build -t second-ia:latest .'
            }
        }
    }
}
