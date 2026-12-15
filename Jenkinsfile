pipeline {
    agent any
    stages {
        stage('checkout') {
            steps { checkout scm }
        }
        stage('build') {
            steps { bat 'javac App.java AppTest.java' }
        }
        stage('test') {
            steps { bat 'java -cp . AppTest' }
        }
        stage('run application') {
            steps { bat 'java -cp . App' }
        }
    }
    post {
        success { echo 'pipeline completed successfully' }
        failure { echo 'pipeline failed' }
    }
}
