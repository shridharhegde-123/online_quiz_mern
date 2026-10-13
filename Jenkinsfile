
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/shridharhegde-123/online_quiz_mern.git'
            }
        }

        stage('Backend Install') {
            steps {
                bat 'cd Backend && npm install'
            }
        }

        stage('Frontend Install') {
            steps {
                bat 'cd Frontend && npm install'
            }
        }

        stage('Frontend Build') {
            steps {
                bat 'cd Frontend && set "CI=false" && npm run build'
            }
        }
    }

    post {
        success {
            echo 'MERN project build completed successfully!'
        }

        failure {
            echo 'MERN project build failed.'
        }
    }
}
