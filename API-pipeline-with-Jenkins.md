```
pipeline {
    agent {
      label 'node01'
    }

    stages {
        stage('Pull code') {
            steps {
                git branch: 'main', url: 'https://github.com/up1/workshop-testing-with-js-stack.git'
            }
        }
        stage('Create database and initial data for test') {
            steps {
                sh 'docker compose up -d initial_db'
            }
        }
        stage('Start API server') {
            steps {
                sh 'docker compose up -d api'
            }
        }
        stage('API testing with postman') {
            steps {
                sh '''rm -rf postman-test-report/
                docker compose up api_test --abort-on-container-exit --build
                '''
            }
        }
    }
    
    post {
      always {
        junit stdioRetention: '', testResults: 'postman-test-report/*.xml'
      }
    }
}

```