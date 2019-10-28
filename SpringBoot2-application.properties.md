spring.datasource.driverClassName=com.mysql.cj.jdbc.Driver
spring.datasource.url=jdbc:mysql://localhost:3307/test?useUnicode=true&characterEncoding=UTF-8&serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL5InnoDBDialect


datasource.initial-size=10
datasource.min-idle=10
datasource.max-wait=10000
datasource.max-active=200
datasource.test-while-idle=true
datasource.test-on-borrow=true
datasource.validation-interval=3000
datasource.validation-query=select 1
datasource.remove-abandoned=true
datasource.remove-abandoned-timeout=60
datasource.log-abandoned=false