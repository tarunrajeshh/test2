pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Build') {
            steps { bat 'node --check app.js' }
        }
        stage('Test') {
            steps { bat 'node app.js' }
        }
        stage('Run Application') {
            steps { bat 'node app.js' }
        }
    }
}
