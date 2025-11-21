## Step 1

```
pipeline {
    agent any

    stages {
        stage('Detect changes') {
            steps {
                git branch: 'main', url: 'https://github.com/up1/workshop-build-image.git'
            }
        }
    }
}

```

## Step 2
```
pipeline {
    agent any

    stages {
        stage('Detect changes') {
            steps {
                git branch: 'main', url: 'https://github.com/up1/workshop-build-image.git'
            }
        }
        stage('Build Docker Image') {
            steps {
                sh '''docker image build -t somkiat/react:1 demo01
                      docker image build -t somkiat/go:1 demo02'''
            }
        }
    }
}
```

## Step 3
```
pipeline {
    agent {
        label 'docker01'
    }


    stages {
        stage('Detect changes') {
            steps {
                git branch: 'main', url: 'https://github.com/up1/workshop-build-image.git'
            }
        }
        stage('Build Docker Image') {
            steps {
                sh '''docker image build -t somkiat/react:1 demo01
                      docker image build -t somkiat/go:1 demo02'''
            }
        }
    }
}

```

## Step 4
```
pipeline {
    agent {
        label 'docker01'
    }


    stages {
        stage('Detect changes') {
            steps {
                git branch: 'main', url: 'https://github.com/up1/workshop-build-image.git'
            }
        }
        stage('Build Docker Image') {
            parallel {
                stage('Image for ReactJS') {
                    steps {
                        sh 'docker image build -t somkiat/react:1 demo01'
                    }
                }
                stage('Image for GoLang') {
                    steps {
                        sh 'docker image build -t somkiat/go:1 demo02'
                    }
                }
            }
        }
    }
}
```

## Step 5
```
pipeline {
    agent {
        label 'docker01'
    }


    stages {
        stage('Detect changes') {
            steps {
                git branch: 'main', url: 'https://github.com/up1/workshop-build-image.git'
            }
        }
        stage('Build Docker Image') {
            parallel {
                stage('Image for ReactJS') {
                    steps {
                        sh 'docker image build -t somkiat/react:1 demo01'
                    }
                }
                stage('Image for GoLang') {
                    steps {
                        sh 'docker image build -t somkiat/go:100 demo02'
                    }
                }
            }
        }
        stage('Push go image to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'somkiat_docker_hub', usernameVariable: 'DOCKER_HUB_USERNAME', passwordVariable: 'DOCKER_HUB_PASSWORD')]) {
                    sh '''
                        echo $DOCKER_HUB_PASSWORD | docker login -u $DOCKER_HUB_USERNAME --password-stdin
                        docker image push somkiat/go:100
                    '''
                }
            }
        }
    }
}

```

## Step 6
```
pipeline {
    agent {
        label 'docker01'
    }


    stages {
        stage('Detect changes') {
            steps {
                git branch: 'main', url: 'https://github.com/up1/workshop-build-image.git'
            }
        }
        stage('Run unit test for Golang') {
            steps {
                sh '''
                    cd demo02
                    docker image build -t test:1 -f Dockerfile-test . --no-cache
                '''
            }
        }
        stage('Build Docker Image') {
            parallel {
                stage('Image for ReactJS') {
                    steps {
                        sh 'docker image build -t somkiat/react:1 demo01'
                    }
                }
                stage('Image for GoLang') {
                    steps {
                        sh 'docker image build -t somkiat/go:100 demo02'
                    }
                }
            }
        }
        stage('Push go image to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'somkiat_docker_hub', usernameVariable: 'DOCKER_HUB_USERNAME', passwordVariable: 'DOCKER_HUB_PASSWORD')]) {
                    sh '''
                        echo $DOCKER_HUB_PASSWORD | docker login -u $DOCKER_HUB_USERNAME --password-stdin
                        docker image push somkiat/go:100
                    '''
                }
            }
        }
    }
}

```

## Step 7 :: UI testing with Playwright
```
pipeline {
    agent {
        label 'docker01'
    }


    stages {
        stage('Detect changes') {
            steps {
                git branch: 'main', url: 'https://github.com/up1/workshop-build-image.git'
            }
        }
        stage('Start ReactJS') {
            steps {
                sh '''
                    docker compose down
                    docker compose up -d reactjs --build
                '''
            }
        }
        stage('Run UI Test') {
            steps {
                sh '''
                    docker compose up ui_test --abort-on-container-exit --build
                '''
            }
        }
    }
    post {
        always {
            sh 'docker compose down'
            junit 'ui_test/*.xml'
        }
    }
}
```