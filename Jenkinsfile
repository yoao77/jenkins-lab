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
                sh 'echo "Build automático rodando"'
                sh 'mkdir -p build'
                sh 'echo "versao 1.0" > build/app.txt'
            }
        }

        stage('Test') {
            steps {
                sh 'echo "Testes automáticos"'
                sh 'cat build/app.txt'
            }
        }

    }

    post {
        success {
            archiveArtifacts artifacts: 'build/**'
        }
    }
}
