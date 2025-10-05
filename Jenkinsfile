pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Fetching source code from GitHub...'
                git branch: 'main', url: 'https://github.com/whysolazyru/8.2DevSecOps.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Installing project dependencies...'
                sh 'npm install --no-fund --no-audit || true'
            }
        }

        stage('Run Tests') {
            steps {
                echo 'Running automated tests...'
                sh 'npm test || true'
            }
        }

        stage('Security Scan (npm audit)') {
            steps {
                echo 'Performing vulnerability scan using npm audit...'
                sh 'npm audit --json || true'
            }
        }
    }

    post {
        always {
            emailext(
                subject: "Build #${env.BUILD_NUMBER} - ${currentBuild.currentResult}",
                body: """Hello,

The Jenkins build has finished with the result: ${currentBuild.currentResult}.

Console output: ${env.BUILD_URL}

Regards,
Jenkins
""",
                to: 'rupanshimanchanda2605@hmail.com'
            )
        }
    }
}
