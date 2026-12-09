SonarQube is available on [Docker Hub](https://hub.docker.com/_/sonarqube), making it easy to test CABL in this environment. Here is a Docker Compose file that we use internally.

```yaml
version: '3'
volumes:
  postgres-db:
  sonarqube-data:
  sonarqube-logs:
  sonarqube-extensions:

services:
  postgres:
    image: postgres:18.3-alpine
    restart: always
    volumes:
    - postgres-db:/var/lib/postgresql
    environment:
    - POSTGRES_PASSWORD=sonarqube
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U sonar"]
      interval: 5s
      timeout: 3s
      retries: 5
  sonarqube:
    image: sonarqube:26.11.0.134175-community
    restart: always
    volumes:
    - sonarqube-data:/opt/sonarqube/data
    - sonarqube-extensions:/opt/sonarqube/extensions
    - sonarqube-logs:/opt/sonarqube/logs
    environment:
    - SONAR_JDBC_USERNAME=sonar
    - SONAR_JDBC_PASSWORD=sonarqube
    - SONAR_JDBC_URL=jdbc:postgresql://postgres/sonar
    - SONAR_AUTH_JWTBASE64HS256SECRET=xxxxx # Use echo -n "type_what_you_want" | openssl dgst -sha256 -hmac "key" -binary | base64
    depends_on:
    - postgres
    ports:
    - xxxx:9000 # Expose port
    ulimits:
      nofile:
        soft: 65536
        hard: 65536
```

## Install CABL

Once SonarQube is up and running, copy the JAR files from the [latest release](https://github.com/progress/sonar-openedge/releases) to the `downloads` directory of your `sonarqube-extensions` Docker volume, and restart the instance. You'll then be able to install your license using the [standard process](https://github.com/progress/sonar-openedge/wiki/Getting-started#getting-an-evaluation-license-for-the-commercial-rules)