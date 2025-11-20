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