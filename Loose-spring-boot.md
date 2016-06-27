## Add to gradle build file "build.gradle", spring boot version can be updated :

```groovy
    buildscript{
        repositories{ mavenCentral() }
        dependencies{ classpath ("org.springframework.boot:spring-boot-gradle-plugin:1.3.5.RELEASE")}
    }

    apply plugin: 'spring-boot'

    dependencies {
        compile 'org.springframework.boot:spring-boot-starter-web:1.3.5.RELEASE'
        // If you want to use Jersey
        compile 'org.springframework.boot:spring-boot-starter-jersey:1.3.5.RELEASE'
    }
```

## Minimal Main class configuration :

```java
    @SpringBootApplication
    public class Application{
        public static void main(String args[]) throws Exception {
            SpringApplication.run(Application.class, args);
        }
    }
```

`@SpringBootApplication` replaces `@Configuration`, `@EnableAutoConfiguration` and `@ComponentScan`
`@SpringBootApplication` seems to scan all subpackages.
In order to scan an external package, or sibling package add an annotation `@ComponentScan("the.package")`.

## In order to configure Jersey, a class is required :

```java
    @Configuration
    public class JerseyConfig extends ResourceConfig {

        public JerseyConfig() {
		            register(ClASS_RO_REGISTER.class);
            register(ANOTHER_ClASS_TO_REGISTRER.class);		
	        }
    }
```

## Configuring Swagger with spring boot

```java
//TODO @mbasri
```