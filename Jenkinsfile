
pipeline {
    agent any

    stages {
        stage('First stage') {
            steps {
                echo 'First stage'
            }
        }

        stage('Second stage') {
            steps {
                echo 'Second stage'
            }
        }

        stage('Third stage') {
            steps {
                echo 'Third stage'
            }
        }
    }

    post {
        always {
            emailext(
                body: 'Jenkins Pipeline execution completed. Please check the console output for details.',
                subject: 'Pipeline Status',
                to: 'gsumanth021@gmail.com'
            )
        }
    }
}

