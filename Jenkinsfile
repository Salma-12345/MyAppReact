pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Code récupéré depuis GitHub'
            }
        }

        stage('Build Server Image') {
            steps {
                script { run('docker build -t mern-server ./Server') }
            }
        }

        stage('Build Client Image') {
            steps {
                script { run('docker build -t mern-client ./Client') }
            }
        }

        stage('Docker Compose Build') {
            steps {
                script { run('docker compose build') }
            }
        }

        stage('Verify') {
            steps {
                script { run('docker images') }
            }
        }
    }
}
