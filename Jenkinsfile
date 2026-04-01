pipeline {
    agent any
    stages {
        stage('Clone') {
            steps {
                git branch: 'main', url: 'https://github.com/kavinilavan-s/kavi-portfolio.git'
            }
        }
        stage('Install') {
            steps {
                sh 'python3 -m venv venv && . venv/bin/activate && pip install -r requirements.txt'
            }
        }
        stage('Test') {
            steps {
                sh '. venv/bin/activate && python3 -c "import flask; print(flask.__version__)"'
            }
        }
        stage('Deploy') {
            steps {
                sh 'pkill -f "python3 app.py" || true && . venv/bin/activate && nohup python3 app.py > /var/log/flask-app.log 2>&1 &'
            }
        }
    }
}
