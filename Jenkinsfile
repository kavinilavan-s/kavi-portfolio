pipeline {
    agent any
    stages {
        stage('Clone') {
            steps {
                git 'https://github.com/kavinilavan-s/kavi-portfolio.git'
            }
        }
        stage('Build') {
            steps {
                sh 'pip install -r requirements.txt'
            }
        }
        stage('Run') {
            steps {
                sh 'python3 app.py &'
            }
        }
    }
}
