pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Yash-7619/student_result_ci.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat '"C:\\Users\\yashs\\AppData\\Local\\Microsoft\\WindowsApps\\python.exe" -m pip install pytest'
            }
        }

        stage('Unit Testing') {
            steps {
                bat '"C:\\Users\\yashs\\AppData\\Local\\Microsoft\\WindowsApps\\python.exe" -m pytest -v'
            }
        }
    }

    post {
        success {
            echo 'All unit tests passed successfully!'
        }
        failure {
            echo 'Unit testing failed. Please fix the errors.'
        }
    }
}
