# Releases 7.x

# 7.12.0 (TBD)

## Dependencies

* bootstrap: 5.3.8 -> 5.3.9
* select2 : 4.1.0 -> 4.2.0

# 7.11.0 (2026-12-07)

## Dependencies

* google-java-format: 1.36.1 -> 2.0.0

# 7.10.1 (2026-12-04)

## Enhancement

* `User` security: use `null` for empty `passwordhash`.
* Add jacoco coverage for sonar and gitlab
* Maven: surefire `argLine` is now configured as `@{argLine}` with an empty `argLine` property by default, so that the jacoco
  java-agent (`prepare-agent`) is always passed to the test JVM. **Projects that override surefire `<argLine>` in plugin
  `<configuration>` (e.g. for `--add-opens`) must move this value to an `<argLine>` property instead**; otherwise the jacoco
  agent is dropped.
* migration java.util.Optional in Renderer class
* The igloo.<lib>.version properties are available to any child project
* `IDatePattern` is now serializable
* `AbstractTask` not serializable anymore
* Migration to `java.util.Optional` of `FieldPath` (igloo-commons) and `IHistoryValueService.matches`
* Maven: `wagon-ssh-external` and `maven-toolchains-plugin` versions are managed
* npm: `package-lock.json` is versioned and dependencies are installed with `npm ci` (plugins-npm). **Projects using
  plugins-npm must commit their `package-lock.json`**.
* igloojs: JavaScript tests migrated from Karma to Vitest, run by `mvn test`
* igloo-vue-datepicker: the datepicker is rendered inside its Wicket host instead of mounting a Vue app on each Ajax refresh
  (see the module `README.md`)
  * `getVModel`, `getVModelVarName`, `getVueOnChangeVarName`, `vif` and `velse` are removed: use `getJsModelValue` /
    `getJsSetModelValue`
  * only the `fr` and `en-US` date-fns locales are bundled, others must be registered with `vueInit.registerLocale`
  * new `slots` option and `putUnsupportedProps` for the VueDatePicker props without option

## Bugfix
* Special characters are allowed again in properties files. Unicode characters are still decoded correctly, so nothing needs to be done.
* igloo-component-bootstrap: JS strings in inline scripts are escaped safely (backslash, line breaks, `</script>`...)
* igloo-vue-datepicker: the input is parsed with the field format; empty and incomplete ranges are handled consistently

## Dependencies

* npm dependencies of the JS modules updated, unused ones removed
* spring: 7.0.9 -> 7.0.11
* spring-boot / spring-boot-maven-plugin: 4.1.1 -> 4.1.3
* spring-security: 7.1.1 -> 7.1.3
* wicket: 10.11.0 -> 10.12.0
* hibernate: 7.4.12.Final -> 7.4.15.Final
* jackson: 3.2.3 -> 3.2.4
* guava: 33.7.2-jre -> 33.8.0-jre
* postgresql: 42.7.14 -> 42.7.15
* micrometer: 1.17.1 -> 1.17.3
* commons-codec: 1.22.1 -> 1.23.0
* aspectjweaver: 1.9.25.1 -> 1.9.26
* asm: 9.9.1 -> 9.11.1


# 7.9.1 (2026-11-12)

## Enhancement

* Update `MediaType`.
* Manage `commonmark` version in `dependencies-html`.

## Bugfix

* Console - Task: fix default sort.

# 7.8.1 (2026-10-23)

## Bugfix

* classgraph 4.8.197 -> 4.8.199 : fix classpath detection on Tomcat


# 7.8.0 (2026-10-12)

## Enhancement

* BasicApp: force session invalidate (logout) on sign in page.
* Lucene 9 -> 10 migration: `hibernate-search-backend-lucene` is replaced by `hibernate-search-backend-lucene-next`.`hibernate-search-backend-lucene` is now banned by the enforcer: remove any direct declaration from project poms.
  * A full reindex is required after deployment and **the Lucene index directory must be deleted before startup**
  * `BooleanClause` is now a record: replace `getQuery()`/`getOccur()` with `query()`/`occur()`; same for
    `TotalHits` (`value()`/`relation()` instead of fields).
* caffeine 3.2.4 -> 3.3.0: 

## Dependencies

* lucene-\*: 9.12.3 -> 10.4.0 (via `hibernate-search-backend-lucene-next` 8.4.0.Final)

* jackson/-core/-databind / ...: 3.2.0 -> 3.2.3
* guava: 33.7.1jre -> 33.7.2jre
* ph-css: 8.2.1 -> 8.2.2
* querydsl-jpa: 7.5 -> 7.7
* wicket-webjars: 4.0.14 -> 4.0.15
* junit-jupiter-api: 6.1.2 -> 6.1.3
* junit-platform-suite-engine: 6.1.2 -> 6.1.3
* lucene/-analyzers-common/-core/-queries/-queryparser: 9.12.3 -> 10.4.0
* wicketstuff-select2: 10.10.0 -> 10.11.0
* flyway-core: 13.0.0 -> 13.10.0
* freemarker: 2.3.34 -> 2.3.35
* hibernate/-core/-ehcache/-validator: 7.4.5.Final -> 7.4.12.Final
* jsoup: 1.23.1 -> 1.23.2
* mockito/-core/-junit-jupiter: 5.23.0 -> 5.24.0
* postgresql: 42.7.13 -> 42.7.14
* jcl-over-slf4j / jul-to-slf4j / slf4j-api: 2.0.18 -> 2.0.20
* byte-buddy: 1.18.11 -> 1.18.14
* commons-collections4: 4.5.0 -> 4.6.0
* commons-validator: 1.10.1 -> 1.11.0
* caffeine / jcache: 3.2.4 -> 3.3.0
* commons-codec: 1.22.0 -> 1.22.1
* commons-lang3: 3.20.0 -> 3.21.0
* logbook-core: 4.1.0 -> 4.2.0
* httpclient5: 5.6.2 -> 5.6.4
* springdoc-openapi-starter-webmvc-ui: 3.0.3 -> 3.1.1
* sass-embedded-host: 4.4.0 -> 4.6.0
* nimbus-jose-jwt: 10.9.1 -> 10.10
* classgraph: 4.8.186 -> 4.8.197
* mockserver-netty: 7.5.0 -> 8.0.0
* pdfcompare: 1.2.9 -> 1.2.11
* vue: 3.5.40 -> 3.5.43
* hibernate-validator: 9.1.3.Final -> 9.1.4.Final
* snakeyaml: 2.6 -> 2.7
* maven-compiler-plugin: 3.15.0 -> 3.16.0
* maven-failsafe-plugin: 3.5.6 -> 3.6.0
* maven-surefire-plugin: 3.5.6 -> 3.6.0
* maven-deploy-plugin: 3.1.4 -> 3.2.0
* maven-install-plugin: 3.1.4 -> 3.2.0
* dependency-check-maven: 12.2.2 -> 13.0.0
* versions-maven-plugin: 2.21.0 -> 2.22.0
* exec-maven-plugin: 3.6.3 -> 3.6.4
* spotless-maven-plugin: 3.9.0 -> 3.10.4
* google-java-format: 1.28.0 -> 1.37.0
* jaxb2-maven-plugin: 4.1.0 -> 4.2.0

# 7.7.0 (2026-10-06)

## Breaking changes

* jjwt removed in favor of jose jwt
* java 25 migration
* remove  dependancies `mockserver-junit-jupiter` and `mockserver-client-java-no-dependencies` (please use `mockserver-netty-no-dependencies` only)

## Enhancement

* Fix typo in i18n ressources.
* Remove useless throws.
* Removal of @Autowired from constructors

## Dependencies

* spring-\*: 7.0.8 -> 7.0.9 (fix multiples CVE)
* spring-security-\*: 7.1.0 -> 7.1.1 (fix multiples CVE)
* spring-boot/spring-boot/-autoconfigure/-autoconfigure-processor: 4.1.0 -> 4.1.1 (fix multiples CVE)
* guava: 33.6.0jre -> 33.7.1jre (fix upperbound)

# 7.6.0 (2026-09-04)

## Enhancement

* Fix Sonar rule S2077 - reformat query sql dynamique
* migration Jackson 3

# 7.5.0 (2026-09-01)

## Dependencies
* Wicket: 10.10.0 -> 10.11.0 (fix mulitples CVE)
* wicketstuff-select2: 10.8.0 -> 10.10.0
* select2: 4.0.13 -> 4.1.0

# 7.4.0 (2026-07-30)

## Dependencies

* jackson/-core/-databind / ...: 2.21.2 -> 2.22.1
* jackson-annotations: 2.21 -> 2.22
* guava: 33.5.0jre -> 33.6.0jre
* ph-css: 8.1.1 -> 8.2.1
* querydsl-jpa: 7.1 -> 7.5
* HikariCP: 7.0.2 -> 7.1.0
* commons-io: 2.21.0 -> 2.22.0
* junit-jupiter-api: 6.0.3 -> 6.1.1
* junit-platform-suite-engine: 6.0.3 -> 6.1.1
* log4j-core / log4j-slf4j-impl: 2.15.4 -> 2.26.1
* hibernate/-core/-ehcache/-validator: 7.3.0.Final -> 7.4.5.Final
* hibernate-search-orm: 8.3.0.Final -> 8.4.0.Final
* jsoup: 1.22.1 -> 1.23.1
* postgresql: 42.7.10 -> 42.7.13
* jcl-over-slf4j / jul-to-slf4j / slf4j-api: 2.0.17 -> 2.0.18
* spring-\*: 6.2.15 -> 7.0.8
* spring-security-\*: 7.0.4 -> 7.1.0
* value: 2.12.1 -> 2.12.2
* micrometer-core: 1.16.4 -> 1.17.0
* error_prone_annotations: 2.49.0 -> 2.50.0
* spring-boot/spring-boot/-autoconfigure/-autoconfigure-processor: 4.0.5 -> 4.1.0
* byte-buddy: 1.18.8 -> 1.18.11
* caffeine / jcache: 3.2.3 -> 3.2.4
* commons-codec: 1.21.0 -> 1.22.0
* logbook-core: 4.0.4 -> 4.1.0
* httpclient5: 5.6 -> 5.6.2
* nimbus-jose-jwt: 10.9 -> 10.9.1
* classgraph: 4.8.184 -> 4.8.186
* mockserver-netty: 5.15.0 -> 7.5.0
* pdfcompare: 1.2.8 -> 1.2.9
* vue: 3.5.32 -> 3.5.40
* hibernate-validator: 9.1.2.Final -> 9.1.3.Final
* maven-failsafe-plugin: 3.5.5 -> 3.5.6
* maven-surefire-plugin: 3.5.5 -> 3.5.6
* maven-dependency-plugin: 3.10.0 -> 3.11.0
* maven-toolchains-plugin: 3.2.0 -> 3.3.0
* maven-jar-plugin: 3.5.0 -> 3.5.1
* jacoco-maven-plugin: 0.8.14 -> 0.8.15
* dependency-check-maven: 12.2.0 -> 12.2.2
* maven-enforcer-plugin: 3.6.2 -> 3.6.3
* flatten-maven-plugin: 1.7.3 -> 1.8.0
* frontend-maven-plugin: 2.0.0 -> 2.0.2
* spotless-maven-plugin: 3.4.0 -> 3.9.0
* spring-boot-maven-plugin: 4.0.5 -> 4.1.0
* vue-datepicker: 12.1.0 -> 14.0.0

# 7.3.0 (2026-07-27)

## Bugfix

* fix typescript version + update rollup + clean ts-config vue-datapicker
* AbstractCoreSession#refreshAuthentication must be FactorGrantedAuthority-aware

## Dependencies

* update wicket 10.10.0 to fix WICKET-7186

# 7.2.1 (2026-05-21)

## Dependencies

* Hibernate 7.3.5.Final (fix multiple bugs like https://hibernate.atlassian.net/browse/HHH-20265)
* Hibernate search 8.3.1.Final

# 7.2.0 (2026-05-21)

## Enhancement

* BasicApp : Layout advanced - ajustement navbar container width

## Dependencies

* fix logbook version
* wicket 10.9.1 (fix multiples cve)
* spring boot 4.0.6 (fix multiples cve)
* postgresql 42.7.11 (fix multiples cve)
* httpclient5 5.6.1 (fix multiples cve)

## Enhancement

* BasicApp: fix navbar responsive width on layout advanced

# 7.1.0 (2026-04-23)

## Enhancement

* BasicApp: refactor Spring configuration
* BasicApp: flyway modes
* BasicApp: add full history diff on User
* BasicApp: user has password service method
* BasicApp: Export Excel - update workbook style
* BasicApp: announcement markdown
* BasicApp: remove wicket tester unit tests
* BasicApp: Java 25
* Console: revamp HS indexing page
* HistoryLog: add event type merge group

## Bugfix

* BasicApp / Spring Boot: add missing spring boot webmvc dependency

## Dependencies
* jackson/-core/-databind / ...: 2.21.0 -> 2.21.2
* h2: 2.3.232 -> 2.4.240
* junit-jupiter-api: 6.0.2 -> 6.0.3
* junit-platform-suite-engine: 6.0.2 -> 6.0.3
* log4j-core / log4j-slf4j-impl: 2.25.3 -> 2.15.4
* assertj-core / assertj-guava: 3.27.6 -> 3.27.7
* flyway-core: 11.20.2 -> 11.20.3
* hibernate/-core/-ehcache/-validator: 7.2.4.Final -> 7.3.0.Final
* hibernate-search-orm: 8.2.1.Final -> 8.3.0.Final
* jboss-logging: 3.6.1.Final -> 3.6.3.Final
* jsoup: 1.21.2 -> 1.22.1
* mockito/-core/-junit-jupiter: 5.21.0 -> 5.23.0
* passay: 1.6.6 -> 2.0.0
* postgresql: 42.7.9 -> 42.7.10
* wiquery-core: 10.0.0 -> 10.1.0
* error_prone_annotations: 2.46.0 -> 2.49.0
* spring-boot/spring-boot/-autoconfigure/-autoconfigure-processor: 4.0.3 -> 4.0.5
* byte-buddy: 1.18.4 -> 1.18.8
* commons-fileupload: 2.0.0-M4 -> 2.0.0-M5
* commons-fileupload2-jakarta-servlet5: 2.0.0-M4 -> 2.0.0-M5
* commons-codec: 1.20.0 -> 1.21.0
* rhino: 1.9.0 -> 1.9.1
* logbook-core: 4.0.3 -> 4.0.5
* resilience4j-all: 2.3.0 -> 2.4.0
* springdoc-openapi-starter-webmvc-ui: 3.0.1 -> 3.0.2
* testcontainers: 2.0.3 -> 2.0.4
* nimbus-jose-jwt: 10.7 -> 10.9
* jakarta.xml.bind-api: 4.0.4 -> 4.0.5
* pdfcompare: 1.2.7 -> 1.2.8
* vue: 3.5.27 -> 3.5.32
* maven-compiler-plugin: 3.14.1 -> 3.15.0
* maven-failsafe-plugin: 3.5.4 -> 3.5.5
* maven-surefire-plugin: 3.5.4 -> 3.5.5
* maven-dependency-plugin: 3.9.0 -> 3.10.0
* maven-resources-plugin: 3.4.0 -> 3.5.0
* maven-processor-plugin: 5.1 -> 5.2
* dependency-check-maven: 12.1.9 -> 12.2.0
* versions-maven-plugin: 2.20.1 -> 2.21.0
* buildnumber-maven-plugin: 3.2.0 -> 3.3.0
* spotless-maven-plugin: 3.1.0 -> 3.4.0
* spring-boot-maven-plugin: 4.0.3 -> 4.0.5
* jaxb2-maven-plugin: 4.0.0 -> 4.1.0

# 7.0.0 (2026-03-09)

## Breaking changes

* Spring 7 / hibernate 7
* Use spring env in properties files
* TestContainer & Docker : Update postgres 15 / 17 -> 18

## New with Igloo 7.x

* Spring boot 4.x
* Spring 7.x
* Spring Security 7.x
* Hibernate 7.x
* Hibernate Search 8.x
* Tomcat 11.x (Servlet 6.1)
* JUnit 6
