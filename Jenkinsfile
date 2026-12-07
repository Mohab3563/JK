pipeline {
    agent any

    stages {
        stage('Run Script') {
            steps {
                // For Linux / macOS agents:
                sh 'chmod +x run.sh && ./run.sh'

            }
        }
    }
}
