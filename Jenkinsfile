
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                dir('querysence-back') {
                    sh 'mvn -B clean package -DskipTests'
                }
            }
        }

        stage('Test') {
            steps {
                dir('querysence-back') {
                    sh 'mvn -B test'
                }
            }
        }
    }

    post {
        success {
            archiveArtifacts artifacts: 'querysence-back/target/*.jar', fingerprint: true
        }
    }
}

