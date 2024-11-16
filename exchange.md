management.endpoints.web.security.enabled=true
management.endpoints.web.base-path=/actuator
management.endpoints.web.security.user.name=admin
management.endpoints.web.security.user.password=password
management.endpoints.web.security.authentication-provider=digest

dependencies {
    compile("org.springframework.boot:spring-boot-starter-actuator")
}

management.endpoints.web.exposure.include=*