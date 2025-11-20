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