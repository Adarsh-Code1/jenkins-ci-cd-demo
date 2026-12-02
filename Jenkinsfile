
pipeline {
    agent any

    tools {
        sonarQubeScanner 'SonarScanner'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Source code checkout completed'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Python application'
                sh 'python3 app.py'
            }
        }

        stage('Test') {
            steps {
                echo 'Running Python unit tests'
                sh 'python3 -m unittest -v'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                echo 'Starting SonarQube code analysis'

                withSonarQubeEnv('SonarQube-Local') {
                    sh '''
                        sonar-scanner \
                          -Dsonar.projectKey=jenkins-ci-cd-demo \
                          -Dsonar.projectName="Jenkins CI CD Demo" \
                          -Dsonar.sources=. \
                          -Dsonar.sourceEncoding=UTF-8
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Pipeline completed successfully!'
        }

        failure {
            echo 'FAILURE: Pipeline execution failed!'
        }

        always {
            echo 'Pipeline execution has finished.'
        }
    }
}
