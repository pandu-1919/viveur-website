pipeline {
    agent any

    stages {
        stage('Prepare') {
            steps {
                echo 'Setting up workspace...'
                sh 'ls -l'
            }
        }

        stage('Run Website') {
            steps {
                echo 'Starting local web server on port 8080...'
                sh '''
                python3 -m http.server 8080 &
                sleep 5
                echo "Website running on http://localhost:8080"
                '''
            }
        }
    }

    post {
        always {
            echo 'Pipeline execution complete.'
        }
    }
}
