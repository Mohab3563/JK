pipeline {
    agent any

    environment {
        SMTP_SERVER = 'smtp.gmail.com'
        SMTP_PORT   = '587'
        EMAIL_FROM  = 'mohab3563@gmail.com'
        EMAIL_TO    = 'mohab3563@gmail.com'
        EMAIL_PASS  = 'PASTE_YOUR_16_CHAR_APP_PASSWORD_HERE' // <--- PASTE YOUR 16-CHAR GMAIL APP PASSWORD HERE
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
            sh """
            python3 -c "
import os, smtplib
from email.message import EmailMessage

msg = EmailMessage()
msg['Subject'] = 'SUCCESS: ${env.JOB_NAME} #${env.BUILD_NUMBER}'
msg['From'] = os.environ['EMAIL_FROM']
msg['To'] = os.environ['EMAIL_TO']
msg.set_content('Build succeeded: ${env.BUILD_URL}')

with smtplib.SMTP(os.environ['SMTP_SERVER'], int(os.environ['SMTP_PORT'])) as s:
    s.starttls()
    s.login(os.environ['EMAIL_FROM'], os.environ['EMAIL_PASS'])
    s.send_message(msg)
"
            """
        }
        failure {
            sh """
            python3 -c "
import os, smtplib
from email.message import EmailMessage

msg = EmailMessage()
msg['Subject'] = 'FAILED: ${env.JOB_NAME} #${env.BUILD_NUMBER}'
msg['From'] = os.environ['EMAIL_FROM']
msg['To'] = os.environ['EMAIL_TO']
msg.set_content('Build failed. Logs: ${env.BUILD_URL}console')

with smtplib.SMTP(os.environ['SMTP_SERVER'], int(os.environ['SMTP_PORT'])) as s:
    s.starttls()
    s.login(os.environ['EMAIL_FROM'], os.environ['EMAIL_PASS'])
    s.send_message(msg)
"
            """
        }
        aborted {
            sh """
            python3 -c "
import os, smtplib
from email.message import EmailMessage

msg = EmailMessage()
msg['Subject'] = 'ABORTED: ${env.JOB_NAME} #${env.BUILD_NUMBER}'
msg['From'] = os.environ['EMAIL_FROM']
msg['To'] = os.environ['EMAIL_TO']
msg.set_content('Build aborted. Logs: ${env.BUILD_URL}console')

with smtplib.SMTP(os.environ['SMTP_SERVER'], int(os.environ['SMTP_PORT'])) as s:
    s.starttls()
    s.login(os.environ['EMAIL_FROM'], os.environ['EMAIL_PASS'])
    s.send_message(msg)
"
            """
        }
        always {
            echo "Finished build #${env.BUILD_NUMBER} with status: ${currentBuild.currentResult}"
        }
    }
}
