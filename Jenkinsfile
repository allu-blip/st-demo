
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "student-demo-app"
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build & Test') {
            steps {
                echo "Verifying Python syntax..."
                bat '"C:\\Users\\indra\\AppData\\Local\\Programs\\Python\\Python314\\python.exe" -m py_compile app.py'
            }
        }

        stage('3. Build & Tag Docker Image') {
    steps {
        echo 'Building Docker image...'
        bat '"C:\\Users\\indra\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" build -t localhost:5000/student-demo-app:%BUILD_NUMBER% -t localhost:5000/student-demo-app:latest .'
    }
}

stage('4. Push Image to Registry') {
    steps {
        echo 'Pushing Docker image...'
        bat '"C:\\Users\\indra\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" push localhost:5000/student-demo-app:%BUILD_NUMBER%'
        bat '"C:\\Users\\indra\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" push localhost:5000/student-demo-app:latest'
    }
}
    }

    post {
        success {
            echo "Pipeline succeeded!"
            echo "Image: ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
            echo "Image pushed successfully to local registry."
        }

        failure {
            echo "Pipeline failed. Check the console output."
        }
    }
}
