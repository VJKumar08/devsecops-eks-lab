pipeline {
    agent any
    stages {
        stage('Checkout & Verify') {
            steps {
                sh 'docker --version && git log -1 --oneline'
            }
        }
    }
}
