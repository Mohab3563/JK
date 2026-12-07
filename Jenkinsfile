pipeline {
    agent any

    stages {
        stage('Hello mohab') {
            steps {
                sh 'chmod +x run.sh && ./run.sh'

            }
        }
    }

    post {
        success {
            mail to: 'your-email@example.com',
                 subject: "SUCCESS: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                 body: "Build succeeded.\nURL: ${env.BUILD_URL}"
        }
        failure {
            mail to: 'your-email@example.com',
                 subject: "FAILED: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                 body: "Build failed.\nLogs: ${env.BUILD_URL}console"
        }
        aborted {
            mail to: 'your-email@example.com',
                 subject: "ABORTED: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                 body: "Build was aborted.\nLogs: ${env.BUILD_URL}console"
        }
        always {
            echo "Finished build #${env.BUILD_NUMBER} with status: ${currentBuild.currentResult}"
        }
    }
}
