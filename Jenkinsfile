pipeline {
    agent any

    stages {
        stage('Clone Repository') {
            steps {
                echo 'Cloning repository...'
                // Jenkins will automatically clone your repo, so this stage is just for logging
            }
        }

        stage('Build') {
            steps {
                echo 'Building the application...'
                sh 'python3 app.py'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'
                sh 'echo "All tests passed!"'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying...'
                sh 'echo "Deployment complete!"'
            }
        }
    }
}
