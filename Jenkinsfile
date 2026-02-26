pipeline {
    agent any

    stages {
        stage('Install Dependencies') {
            steps {
                bat 'npm install'
            }
        }

        stage('Run WebdriverIO Tests') {
            steps {
                bat 'npx wdio'
            }
        }
    }

    post {
        always {
            junit 'reports/*.xml'
        }
    }
}