pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building the project...'
                script {
                    if (fileExists('index.html')) {
                        echo 'Success: index.html found!'
                    } else {
                        error 'Build failed: index.html does not exist.'
                    }
                }
            }
        }

        stage('Test') {
            steps {
                echo 'Testing the project...'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying the project...'
            }
        }
    }
}
