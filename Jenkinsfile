
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Checking Java application'
                sh 'javac App.java'
            }
        }

        stage('Test') {
            steps {
                echo 'Executing automated tests'
                sh 'java App test'
            }
        }

        stage('Run Application') {
            steps {
                echo 'Running Java application'
                sh 'java App'
            }
        }
    }

    post {
        success {
            echo 'CI Pipeline completed successfully'
        }

        failure {
            echo 'CI pipeline failed'
        }
    }
}
