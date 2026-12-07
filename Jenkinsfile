pipeline {
    agent any

    environment {
        SMTP_URL   = 'smtps://smtp.gmail.com:465'
        EMAIL_FROM = 'mohab3563@gmail.com'
        EMAIL_TO   = 'mohab3563@gmail.com'
        // Option A (Recommended): use a Jenkins Secret text credential ID
        EMAIL_PASS = credentials('qzaq jaxy jeiv nugx')
        // Option B (Local test only): replace credentials(...) above with 'your16charapppassword'
    }

    stages {
        stage('Run Script') {
            steps {
                sh 'chmod +x run.sh && ./run.sh'
            }
        }
    }

    post {
        success {
            echo "SUCCESS: ${env.JOB_NAME} #${env.BUILD_NUMBER} - ${env.BUILD_URL}"
            sh '''
            curl -sS --url "$SMTP_URL" --ssl-reqd \
              --mail-from "$EMAIL_FROM" \
              --mail-rcpt "$EMAIL_TO" \
              --user "$EMAIL_FROM:$EMAIL_PASS" \
              -T - <<EOF
From: $EMAIL_FROM
To: $EMAIL_TO
Subject: SUCCESS: ${JOB_NAME} #${BUILD_NUMBER}

Build succeeded: ${BUILD_URL}
EOF
            '''
        }
        failure {
            echo "FAILED: ${env.JOB_NAME} #${env.BUILD_NUMBER} - ${env.BUILD_URL}console"
            sh '''
            curl -sS --url "$SMTP_URL" --ssl-reqd \
              --mail-from "$EMAIL_FROM" \
              --mail-rcpt "$EMAIL_TO" \
              --user "$EMAIL_FROM:$EMAIL_PASS" \
              -T - <<EOF
From: $EMAIL_FROM
To: $EMAIL_TO
Subject: FAILED: ${JOB_NAME} #${BUILD_NUMBER}

Build failed. Logs: ${BUILD_URL}console
EOF
            '''
        }
        aborted {
            echo "ABORTED: ${env.JOB_NAME} #${env.BUILD_NUMBER} - ${env.BUILD_URL}console"
            sh '''
            curl -sS --url "$SMTP_URL" --ssl-reqd \
              --mail-from "$EMAIL_FROM" \
              --mail-rcpt "$EMAIL_TO" \
              --user "$EMAIL_FROM:$EMAIL_PASS" \
              -T - <<EOF
From: $EMAIL_FROM
To: $EMAIL_TO
Subject: ABORTED: ${JOB_NAME} #${BUILD_NUMBER}

Build aborted. Logs: ${BUILD_URL}console
EOF
            '''
        }
        always {
            echo "Finished build #${env.BUILD_NUMBER} with status: ${currentBuild.currentResult}"
        }
    }
}
