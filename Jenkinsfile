pipeline {
    agent any

    environment {
        // Force python output to be unbuffered for better Jenkins logging
        PYTHONUNBUFFERED = '1'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Setup Environment') {
            steps {
                script {
                    // Using a virtual environment is best practice in Jenkins
                    sh '''
                        python3 -m venv venv
                        . venv/bin/activate
                        python -m pip install --upgrade pip
                        if [ -f requirements.txt ]; then pip install -r requirements.txt; fi
                        pip install ruff pytest coverage
                    '''
                }
            }
        }

        stage('Lint with Ruff') {
            steps {
                script {
                    catchError(buildResult: 'SUCCESS', stageResult: 'FAILURE') {
                        sh '''
                            . venv/bin/activate
                            ruff --format=github --target-version=py310 .
                        '''
                    }
                }
            }
        }

        stage('Test with Pytest') {
            steps {
                sh '''
                    . venv/bin/activate
                    coverage run -m pytest -v -s
                '''
            }
        }

        stage('Generate Coverage Report') {
            steps {
                sh '''
                    . venv/bin/activate
                    coverage report -m
                '''
            }
        }
    }

    post {
        always {
            // Cleanup workspace or archive results if necessary
            cleanWs()
        }
    }
}
