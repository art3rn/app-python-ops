def runCommand(String command, boolean returnStatus = false) {
    return sh(script: command, returnStatus: returnStatus)
}

pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
    }

    environment {
        DOCKER_IMAGE = "dim-python:${env.BUILD_NUMBER}"
        DOCKER_HOST = 'unix:///Users/art3rn/.docker/run/docker.sock'
        PATH = "/usr/local/bin:/Applications/Docker.app/Contents/Resources/bin:${env.PATH}"
    }

    stages {
        stage('Checkout') {
            steps {
                git url: 'https://github.com/art3rn/app-python.git',
                    branch: 'main'
            }
        }

        stage('Budowanie obrazu') {
            steps {
                script {
                    docker.build(env.DOCKER_IMAGE)
                    echo "Zbudowany obraz: ${env.DOCKER_IMAGE}"
                }
            }
        }

        stage('Testy') {
            steps {
                script {
                    runCommand("docker run --rm ${env.DOCKER_IMAGE} python test_app.py")
                }
            }
        }
    }
}
