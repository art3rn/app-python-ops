def runCommand(String command, boolean returnStatus = false) {
    return sh(script: command, returnStatus: returnStatus)
}

pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
    }

    parameters {
        choice(
            name: 'APP_MESSAGE',
            choices: ['Grupa-A', 'Grupa-B'],
            description: 'Komunikat aplikacji'
        )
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
                    runCommand("docker run --rm ${env.DOCKER_IMAGE} ls -a /app")
                }
            }
        }

        stage('Uzytkownik obrazu') {
            steps {
                script {
                    runCommand("docker run --rm ${env.DOCKER_IMAGE} id")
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

        stage('Wdrozenie') {
            steps {
                script {
                    runCommand('docker rm -f dim-python-demo', true)
                    runCommand("docker run -d --name dim-python-demo -p 127.0.0.1:5010:5000 --memory=128m --cpus=0.5 -e APP_MESSAGE=${params.APP_MESSAGE} ${env.DOCKER_IMAGE}")
                }
            }
        }

        stage('Sprawdzenie HTTP') {
            steps {
                retry(5) {
                    sleep time: 2, unit: 'SECONDS'

                    script {
                        runCommand('docker exec dim-python-demo python smoke_test.py')
                    }
                }
            }
        }

        stage('Zasoby kontenera') {
            steps {
                script {
                    runCommand('docker inspect --format="{{.HostConfig.Memory}} {{.HostConfig.NanoCpus}}" dim-python-demo')
                    runCommand('docker stats --no-stream dim-python-demo')
                }
            }
        }
    }

    post {
        always {
            script {
                runCommand('docker logs dim-python-demo > container.log 2>&1', true)
            }

            archiveArtifacts artifacts: 'container.log', allowEmptyArchive: true
        }
    }
}
