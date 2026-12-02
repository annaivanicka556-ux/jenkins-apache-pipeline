pipeline {
    agent any
    options { timeout(time: 15, unit: 'MINUTES') }
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Install Apache') {
            steps {
                sh 'sudo apt-get update'
                sh 'sudo apt-get install -y apache2'
            }
        }
        stage('Start Apache') {
            steps { sh 'sudo systemctl enable --now apache2' }
        }
        stage('Test') {
            steps {
                sh 'curl -s -o /dev/null -w "%{http_code}\\n" http://localhost'
            }
        }
        stage('Generate errors') {
            steps {
                sh 'curl -s -o /dev/null http://localhost/fake-page || true'
            }
        }
        stage('Check logs') {
            steps {
                sh 'sudo grep -E "\\" [45][0-9]{2} " /var/log/apache2/access.log || echo "no errors"'
            }
        }
    }
    post {
        success { echo 'Pipeline finished successfully' }
        failure { echo 'Pipeline failed' }
    }
}
