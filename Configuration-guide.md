
Core module dependency must be added to your project before using any other module of Test Automation Framework:

* Maven - add the dependency in `pom.xml`:
```xml
    <dependency>
        <groupId>com.nortal.test</groupId>
        <artifactId>test-automation-core</artifactId>
        <version>${test.framework.version}</version>
    </dependency>
```

* Gradle - add the dependency in `build.gradle`:
```kts
    implementation 'com.nortal.test:test-automation-core:0.1.29'
```

Add `application-override.yml` file. Set configuration based on modules added to your project.

Below are examples of `application-override.yml` configuration for each module.

The configuration file should be updated if new modules are added to your project.

### Logging configuration example:
```yaml
logging:
  level:
    ROOT: INFO
    cucumber: TRACE
    com.nortal.test: INFO
    org.springframework: INFO
```

### Core module configuration example:
```yaml
test-automation:
  report-name: core-testing
  cucumber:
    glue-append: com.nortal.test.core.glue
    filter:
      tags: "not @skip"
    execution:
      parallel:
        enabled: true
        executor-count: 10
        execution-group-tags: "execution-group-a,execution-group-a-b,execution-group-c"
        isolation-tag: "@isolated"
```

### Allure module configuration example:
```yaml
test-automation:
  report:
    allure:
      report-dir: build/allure-report
      result-dir: build/allure-results
      custom-logo: /logo/kotlin-horizontal.svg
      custom-collapsed-logo: /logo/kotlin-icon.svg
```

### AWS module configuration example:
```yaml
test-automation:
  aws:
    s3-bucket-name: "test-automation-demo1"
    region: "eu-central-1"
    access-key: "replace-it"
    secret-key: "replace-it"
```

### Containers module configuration example:
```yaml
test-automation:
  containers:
    testable-container:
      internal-http-port: 8080
      jar-debug-enabled: false
      debug-port: 9000
      jacoco:
        enabled: false
      reuse-between-runs: false
    contextContainers:
      database:
        enabled: true
```

### JDBC module configuration example:
```yaml
test-automation:
  integration:
    jdbc:
      driverClassName: "org.postgresql.Driver"
      url: "jdbc:postgresql://localhost:5432/testdb"
      username: "replace-it"
      password: "replace-it"
```

### ReportPortal module configuration example:
```yaml
test-automation:
  report:
    rp:
      api:
        key: replace-it
      endpoint: http://localhost:8080
      launch: TEST_AUTOMATION
      project: default_personal
      batch:
        size:
          logs: 100
```

### Selenide module configuration example:
```yaml
test-automation:
  selenide:
    browser: CHROME # Options: CHROME, EDGE, FIREFOX, OPERA, SAFARI
    browser-size: "1920x1080"
    driver-manager-enabled: true
    headless: false
    timeout: 40000
    page-load-timeout: 30000
    proxy-enabled: true
    proxy-host: 127.0.0.1
    file-download: proxy
```
