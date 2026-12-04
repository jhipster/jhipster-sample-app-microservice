# jhipsterSampleMicroservice

This application was generated using JHipster 10.0.0-beta.0, you can find documentation and help at [https://www.jhipster.tech/documentation-archive/v10.0.0-beta.0](https://www.jhipster.tech/documentation-archive/v10.0.0-beta.0).

This is a "microservice" application intended to be part of a microservice architecture, please refer to the [Doing microservices with JHipster][] page of the documentation for more information.

This application is configured for Service Discovery and Configuration with Consul. On launch, it will refuse to start if it is not able to connect to Consul at [http://localhost:8500](http://localhost:8500). For more information, read our documentation on [Consul][https://www.jhipster.tech/documentation-archive/v10.0.0-beta.0/consul/).

## Project Structure

Node is required for generation and recommended for development. `package.json` is always generated for a better development experience with prettier, commit hooks, scripts and so on.

In the project root, JHipster generates configuration files for tools like git, prettier, eslint, husky, and others that are well known and you can find references in the web.

`/src/*` structure follows default Java structure.

- `.yo-rc.json` - Yeoman configuration file
  JHipster configuration is stored in this file at `generator-jhipster` key. You may find `generator-jhipster-*` for specific blueprints configuration.
- `.yo-resolve` (optional) - Yeoman conflict resolver
  Allows to use a specific action when conflicts are found skipping prompts for files that matches a pattern. Each line should match `[pattern] [action]` with pattern been a [Minimatch](https://github.com/isaacs/minimatch#minimatch) pattern and action been one of skip (default if omitted) or force. Lines starting with `#` are considered comments and are ignored.
- `.jhipster/*.json` - JHipster entity configuration files
- `/src/main/docker/` - Docker configurations for the application and services that the application depends on

## Development

To start your application in the dev profile, run:

```bash
./mvnw
```

For further instructions on how to develop with JHipster, have a look at [Using JHipster in development][].

## Building for production

### Packaging as jar

To try the production build of the jhipsterSampleMicroservice application locally, run:

```bash
npm run try-it
```

It cleans the build, builds the production jar (`npm run java:jar:prod`) and runs it with the `prod` and `secret-samples` profiles: `java -jar target/*.jar --spring.profiles.include=secret-samples`.
The `secret-samples` profile, in `src/main/resources/config/application-secret-samples.yml`, holds sample passwords and secrets, for development and tests only.
To run the application in production, do not activate it: provide your own passwords and secrets to the `prod` profile instead, for example with environment variables.

To build the final jar and optimize the jhipsterSampleMicroservice application for production, run:

```bash
./mvnw -Pprod clean verify
```

To ensure everything worked, run:

```bash
java -jar target/*.jar --spring.profiles.include=secret-samples
```

Refer to [Using JHipster in production][] for more details.

### Packaging as war

To package your application as a war in order to deploy it to an application server, run:

```bash
./mvnw -Pprod,war clean verify
```

### JHipster Control Center

JHipster Control Center can help you manage and control your application(s). You can start a local control center server (accessible on http://localhost:7419) with:

```bash
docker compose -f src/main/docker/jhipster-control-center.yml up
```

## Testing

### Spring Boot tests

To launch your application's tests, run:

```bash
./mvnw verify
```

### Gatling

Performance tests are run by [Gatling](https://gatling.io/) and written in Scala. They're located in [src/test/java/gatling/simulations](src/test/java/gatling/simulations).

You can execute all Gatling tests with

```bash
./mvnw gatling:test
```

## Others

### Code quality using Sonar

Sonar is used to analyse code quality. You can start a local Sonar server (accessible on http://localhost:9001) with:

```bash
docker compose -f src/main/docker/sonar.yml up -d
```

Note: we have turned off forced authentication redirect for UI in [src/main/docker/sonar.yml](src/main/docker/sonar.yml) for out of the box experience while trying out SonarQube, for real use cases turn it back on.

You can run a Sonar analysis with using the [sonar-scanner](https://docs.sonarsource.com/sonarqube-server/latest/analyzing-source-code/scanners/sonarscanner/) or by using the maven plugin.

The scanner needs a token. Log in at http://localhost:9001 as `admin`/`admin`, create a global analysis token under **My Account > Security**, and export it:

```bash
export SONAR_TOKEN=<your-token>
```

Then, run a Sonar analysis:

```bash
./mvnw -Pprod clean verify sonar:sonar
```

If you need to re-run the Sonar phase, please be sure to specify at least the `initialize` phase since Sonar properties are loaded from the sonar-project.properties file.

```bash
./mvnw initialize sonar:sonar
```

For more information, refer to the [Code quality page][].

### Docker Compose support

JHipster generates a number of Docker Compose configuration files in the [src/main/docker/](src/main/docker/) folder to launch required third party services.

For example, to start required services in Docker containers, run:

```bash
docker compose -f src/main/docker/services.yml up -d
```

To stop and remove the containers, run:

```bash
docker compose -f src/main/docker/services.yml down
```

[Spring Docker Compose Integration](https://docs.spring.io/spring-boot/reference/features/dev-services.html) is enabled by default. It's possible to disable it in `application.yml`:

```yaml
spring:
  ...
  docker:
    compose:
      enabled: false
```

You can also fully dockerize your application and all the services that it depends on.
To achieve this, first build a Docker image of your app by running:

```bash
npm run java:docker
```

The image is built for the architecture of your Docker daemon, arm64 on Apple Silicon chips (M\*) for instance.

Then run:

```bash
docker compose -f src/main/docker/app.yml up -d
```

For more information refer to [Docker and Docker-Compose](https://www.jhipster.tech/documentation-archive/v10.0.0-beta.0/docker-compose/), this page also contains information on the Docker Compose sub-generator (`jhipster docker-compose`), which is able to generate Docker configurations for one or several JHipster applications.

## Continuous Integration (optional)

To configure CI for your project, run the ci-cd sub-generator (`jhipster ci-cd`), this will let you generate configuration files for a number of Continuous Integration systems. Consult the [Setting up Continuous Integration](https://www.jhipster.tech/documentation-archive/v10.0.0-beta.0/setting-up-ci/) page for more information.

## References

- [JHipster Homepage and latest documentation](https://www.jhipster.tech/)
- [JHipster 10.0.0-beta.0 archive](https://www.jhipster.tech/documentation-archive/v10.0.0-beta.0)
- [Doing microservices with JHipster](https://www.jhipster.tech/documentation-archive/v10.0.0-beta.0/microservices-architecture/)
- [Using JHipster in development](https://www.jhipster.tech/documentation-archive/v10.0.0-beta.0/development/)
- [Using Docker and Docker-Compose](https://www.jhipster.tech/documentation-archive/v10.0.0-beta.0/docker-compose)
- [Using JHipster in production](https://www.jhipster.tech/documentation-archive/v10.0.0-beta.0/production/)
- [Running tests page](https://www.jhipster.tech/documentation-archive/v10.0.0-beta.0/running-tests/)
- [Code quality page](https://www.jhipster.tech/documentation-archive/v10.0.0-beta.0/code-quality/)
- [Setting up Continuous Integration](https://www.jhipster.tech/documentation-archive/v10.0.0-beta.0/setting-up-ci/)
- [Node.js](https://nodejs.org/)
- [NPM](https://www.npmjs.com/)
- [Service Discovery and Configuration with Consul](https://www.jhipster.tech/documentation-archive/v10.0.0-beta.0/microservices-architecture/#consul)
- [Gatling](https://gatling.io/)
