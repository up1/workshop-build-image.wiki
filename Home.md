# Pipeline workshop with Jenkins

## 1. Scan code with [SonarQube](https://docs.sonarsource.com/sonarqube-server/server-installation/introduction)

Install SonarQube server with Docker
```
# Linux OS
$sysctl -w vm.max_map_count=524288
$sysctl -w fs.file-max=131072
$ulimit -n 131072
$ulimit -u 8192

# Create container
$docker container run -d -p 9000:9000 sonarqube:community
```

Access to UI = http://localhost:9000

Try to scan code
```
$docker compose up sonarscanner_reactjs --abort-on-container-exit

$docker compose up sonarscanner_go --abort-on-container-exit
```
### Run in Jenkins pipeline 

Run with nohub
```
sh 'nohup ./sonarscanner_reactjs.sh > /dev/null 2>&1 &'

sh 'nohup ./sonarscanner_go.sh > /dev/null 2>&1 &'
```

Or build job with no-wait
```
build job: 'MyAsyncJob', wait: false
```

## 2. Generate SBOM file and upload to [Dependency track server](https://dependencytrack.org/)

Install Dependency track
```
$curl -LO https://dependencytrack.org/docker-compose.yml
$docker-compose up -d
```

Access to UI = http://localhost:8080

### 2.1 Generate SBOM file for Golang project
* https://github.com/CycloneDX/cyclonedx-gomod

```
$docker compose up sbom_generator_go --abort-on-container-exit
```
Output in file `./demo02/sbom-go.json`

### 2.2 Generate SBOM file for ReactJS project
* https://github.com/CycloneDX/cyclonedx-node-npm

```
$docker compose up sbom_generator_reactjs --abort-on-container-exit
```
Output in file `./demo01/sbom-reactjs.json`

## 3. Upload SBOM file to [Dependency Track Server API](https://docs.dependencytrack.org/usage/cicd/)

### 3.1 Step to get API Keys
* Home -> Administrator -> Access management -> Teams -> Automation

### 3.2 Send data to server
```
$curl -X "POST" "http://146.190.99.74:8081/api/v1/bom" \
     -H 'Content-Type: multipart/form-data' \
     -H "X-Api-Key: xxx" \
     -F "autoCreate=true" \
     -F "projectName=demo_reactjs" \
     -F "bom=@./demo01/sbom-reactjs.json"
```

## 4. API testing with Postman and [newman](https://www.npmjs.com/package/newman)

```
# Start Go project
$docker compose up -d go

# Testing
$docker compose up api_test --abort-on-container-exit --build

# Delete all containers
$docker compose down
```

## 5. UI testing with [Playwright](https://playwright.dev/docs/docker)
* 2-3 GB !!

```
# Start ReactJS project
$docker compose up -d reactjs

# Testing
$docker compose up ui_test --abort-on-container-exit --build

# Delete all containers
$docker compose down
```

## 6. Scan image with [Trivy](https://trivy.dev/)

```
$docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy image --severity CRITICAL,HIGH my-app:latest


$docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy image --exit-code 0 --no-progress --report summary --severity CRITICAL,HIGH my-app:latest
```






