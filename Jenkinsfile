pipeline {
    agent any
    environment {
        PATH = "/opt/homebrew/bin:${env.PATH}"
    }

    stages {
        stage('Build Docker Image') {
            steps {
                echo '🔧 Building Docker image...'
                sh 'which docker'
                sh 'docker --version'
                sh 'docker build -t sairekhanadukuru/skill14:v1 .'
            }
        }

        stage('Push to Docker Hub') {
            when { expression { currentBuild.currentResult == 'SUCCESS' } }
            steps {
                echo '🚀 Pushing to Docker Hub...'
                sh 'docker push sairekhanadukuru/skill14:v1'
            }
        }

        stage('Deploy to Kubernetes') {
            when { expression { currentBuild.currentResult == 'SUCCESS' } }
            steps {
                echo '📦 Deploying to Kubernetes...'
                // your kubectl commands go here
            }
        }
    }

    post {
        failure {
            echo '❌ Deployment failed! Check Jenkins logs.'
        }
    }
}
