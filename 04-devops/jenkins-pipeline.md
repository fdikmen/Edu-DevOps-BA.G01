# Jenkins Pipeline Configuration

Copy the following content into your `Jenkinsfile` to clone, build, and test the Go web application:

```groovy
pipeline {
    agent any

    environment {
        // Add Go installation / GOPATH settings here if needed on the server
        PATH = "/usr/local/go/bin:\${env.PATH}"
    }

    stages {
        stage('Clone') {
            steps {
                git branch: 'master', url: 'https://github.com'
            }
        }

        stage('Build') {
            steps {
                sh 'go build -o app main.go'
            }
        }

        stage('Test') {
            steps {
                sh 'go test ./... -v'
            }
        }
    }

    post {
        always {
            // Optional: clean up the compiled binary
            sh 'rm -f app || true'
        }
    }
}
```
