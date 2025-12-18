pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Run Calculation') {
            steps {
                sh 'python3 calc.py'
            }
        }
    }
}

