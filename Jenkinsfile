pipeline {
    agent any

    environment {
        TOMCAT_HOME = '"C:\\Program Files\\Apache Software Foundation\\Tomcat 10.1"'
        FRONTEND_DIR = 'auth-frontend'
        BACKEND_DIR = 'student-system'
        FRONTEND_DEPLOY = "${TOMCAT_HOME}\\webapps\\reactstudent"
        BACKEND_DEPLOY = "${TOMCAT_HOME}\\webapps\\studentreport"
    }

    stages {

        // ===== FRONTEND BUILD =====
        stage('Build Frontend') {
            steps {
                echo "===== Building Frontend ====="
                dir("${FRONTEND_DIR}") {
                    bat 'npm install'
                    bat 'npm run build'
                }
            }
        }

        // ===== FRONTEND DEPLOY =====
        stage('Deploy Frontend to Tomcat') {
            steps {
                echo "===== Deploying Frontend ====="
                bat """
                if exist ${FRONTEND_DEPLOY} (
                    rmdir /S /Q ${FRONTEND_DEPLOY}
                )
                mkdir ${FRONTEND_DEPLOY}
                if exist ${FRONTEND_DIR}\\\\dist\\* (
                    xcopy /E /I /Y ${FRONTEND_DIR}\\\\dist\\* ${FRONTEND_DEPLOY}
                ) else (
                    echo 'Error: Frontend dist folder not found!'
                    exit /B 1
                )
                """
            }
        }

        // ===== BACKEND BUILD =====
        stage('Build Backend') {
            steps {
                echo "===== Building Backend ====="
                dir("${BACKEND_DIR}") {
                    bat 'mvn clean package'
                }
            }
        }

        // ===== BACKEND DEPLOY =====
        stage('Deploy Backend to Tomcat') {
            steps {
                echo "===== Deploying Backend ====="
                bat """
                if exist ${BACKEND_DEPLOY}.war (
                    del /Q ${BACKEND_DEPLOY}.war
                )
                if exist ${BACKEND_DEPLOY} (
                    rmdir /S /Q ${BACKEND_DEPLOY}
                )
                if exist ${BACKEND_DIR}\\\\target\\*.war (
                    copy ${BACKEND_DIR}\\\\target\\*.war ${TOMCAT_HOME}\\\\webapps\\
                ) else (
                    echo 'Error: Backend WAR file not found!'
                    exit /B 1
                )
                """
            }
        }
    }

    post {
        success {
            echo "✅ Deployment Successful!"
        }
        failure {
            echo "❌ Pipeline Failed. Check logs."
        }
    }
}
