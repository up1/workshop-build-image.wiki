## Upload SBOM file to [Dependency Track Server API](https://docs.dependencytrack.org/usage/cicd/)

### 3.1 Step to get API Keys
* Home -> Administrator -> Access management -> Teams -> Automation

### 3.2 Send data to API
```
$curl -X "POST" "http://server-ip:8081/api/v1/bom" \
     -H 'Content-Type: multipart/form-data' \
     -H "X-Api-Key: xxx" \
     -F "autoCreate=false" \
     -F "projectName=demo" \
     -F "bom=@bom.json"
```