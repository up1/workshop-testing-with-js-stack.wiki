```pipeline {
    agent {
      label 'node01'
    }

    stages {
        stage('Pull code') {
            steps {
                git branch: 'main', url: 'https://github.com/up1/workshop-testing-with-js-stack.git'
            }
        }
        
        stage('Start UI server') {
            steps {
                sh 'docker compose up -d ui'
            }
        }
        
        stage('UI testing with playwright') {
            steps {
                sh '''rm -rf playwright-report/
                docker compose up ui_test --abort-on-container-exit --build
                '''
            }
        }
    }
    
    post {
      always {
        junit stdioRetention: '', testResults: 'playwright-report/*.xml'
      }
    }
}

```