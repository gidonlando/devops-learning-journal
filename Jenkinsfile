
pipeline {
    agent any

    options {
        timestamps()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Environment') {
            steps {
                sh '''
                    echo "Running on: $(hostname)"
                    echo "Working directory: $(pwd)"
                    python3 --version
                '''
            }
        }

        stage('Unit Tests') {
            steps {
                sh '''
                    python3 -m unittest discover \
                        -s ci-lab \
                        -p 'test_*.py' \
                        -v
                '''
            }
        }
    }

    post {
        success {
            echo 'All tests passed'
        }

        failure {
            echo 'Pipeline failed'
        }

        always {
            echo 'Pipeline execution completed'
        }
    }
}
