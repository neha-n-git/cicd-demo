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
                sh 'python3 -m venv venv && . venv/bin/activate && pip install -r requirements.txt'
            }
        }
        stage('Test') {
            steps {
                sh '. venv/bin/activate && pytest'
            }
        }
        stage('Docker Build') {
            steps {
                sh 'docker build -t cicd-demo:${BUILD_NUMBER} .'
            }
        }
        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f cicd-demo-jenkins || true
                    docker run -d --name cicd-demo-jenkins -p 5001:5000 cicd-demo:${BUILD_NUMBER}
                    sleep 5
                    docker exec cicd-demo-jenkins python -c "import urllib.request; print(urllib.request.urlopen('http://localhost:5000/health').read())"
                '''
            }
        }
    }

    post {
        success { echo 'Pipeline completed successfully.' }
        failure { echo 'Pipeline failed. Check the stage logs.' }
    }
}