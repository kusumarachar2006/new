```groovy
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
                bat 'javac App.java'
            }
        }

        stage('Test') {
            steps {
                echo 'Executing automated tests'
                bat 'java App test'
            }
        }

        stage('Run Application') {
            steps {
                bat 'java App'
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
```
