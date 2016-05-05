### 构建

* [Maven](http://maven.apache.org)
* [Gradle](http://gradle.org)
    * [Gradle与Maven的比较](http://gradle.org/maven_vs_gradle)
* [Bazel](http://bazel.io)
    * [Gradle与Bazel的比较](http://gradle.org/gradle-team-perspective-on-bazel)

推荐使用Gradle，其次Maven，不建议使用Ant等过时的工具。Bazel作为Google在2015年开源的新构建工具，支持多种语言，主要目的用于取代Make，在Java上的功能不如Gradle

### 配置

* [Config](https://github.com/typesafehub/config)
* [Spring Boot Configuration](https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-external-config.html)
* [Owner](https://github.com/lviggiano/owner)

前两者都是很全面的解决方案，包括支持环境变量、配置合并、类型安全等特性。最后一个专注于处理Java Properties.

### 依赖注入

* [Spring](http://spring.io)
* [Google Guice](https://github.com/google/guice)
* [Dagger](http://square.github.io/dagger/)

Guice相对于Spring更加轻量和专注于依赖注入；如果使用其他Spring的产品，最好也直接使用Spring的依赖注入；Dagger对安卓的支持比较好

### REST框架

* [Jersey](https://jersey.java.net)
* [Spring MVC](http://spring.io)

Java的REST框架非常繁多，从流行度和成熟度来说主要是上述两种。Jersey对JAX-RS标准的兼容更加友好，Spring MVC则是和其他Spring项目配合的很好

### 网络层编程

#### 服务端

* [Netty](http://netty.io)

#### 客户端

* [Async Http Client](https://github.com/AsyncHttpClient/async-http-client)
* [Feign](https://github.com/Netflix/feign)
* [Spring REST Template](https://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/web/client/RestTemplate.html)

### 高性能处理框架

* [Akka](http://akka.io)
* [Reactor](http://projectreactor.io)
* [Disrupter](http://lmax-exchange.github.io/disruptor)
* [Orbit](http://orbit.bioware.com)
* [Vertx](http://vertx.io)

### 集群管理

* [Aurora](http://aurora.apache.org)

### 断路器

* [Hystrix](https://github.com/Netflix/Hystrix)

### 领域模型

* [Martin Fowler's DDD articles](http://www.martinfowler.com/tags/domain%20driven%20design.html)

### 微服务

* [Martin Fowler's MCA articles](http://www.martinfowler.com/tags/microservices.html)
* [Spring Boot](http://projects.spring.io/spring-boot)
* [Wildfly Swarm](http://wildfly-swarm.io)
* [Micro Server](https://github.com/aol/micro-server)
* [Dropwizard](http://dropwizard.io)

### 服务发现

* [Zookeeper](https://zookeeper.apache.org)
* [Eureka](https://github.com/Netflix/eureka)
* [Etcd](https://github.com/coreos/etcd)
* [Consul](https://github.com/hashicorp/consul)

### 账户体系

一个通用的账户体系可以包括以下几点：

- [x] 手机、邮箱等帐号注册
- [x] 认证（登录）
- [x] 鉴权和访问控制
- [x] 账户认证信息和额外信息的持久化存储
- [x] 第三方登录如微信、微博的支持
- [x] SSO
- [x] 用户Session管理

* [Spring Security](http://projects.spring.io/spring-security)是比较完善的框架，解决了绝大多数问题。但入门困难，需要良好的封装。认证体系的标准，可统一使用oAuth2.0
* [Apache Shiro](http://shiro.apache.org)

### ORM框架

* [Hibernate](http://hibernate.org/orm) 全ORM
* [MyBatis](http://www.mybatis.org/mybatis-3) 半ORM

### 数据迁移工具

* [Flyway](http://flywaydb.org)
* [Mybatis Migrations](https://github.com/mybatis/migrations)

### 数据库连接池

* [HikariCP](https://github.com/brettwooldridge/HikariCP)
* [Druid](http://druid.io)

其他数据库连接池如c3p0、bonecp等在各种性能评测和新特性方面都不如上述两个

### NoSQL存储

* [Spring Data Project](http://projects.spring.io/spring-data)

### DO和DTO的转换

* [ModelMapper](https://github.com/jhalterman/modelmapper)
* [Dozer](https://github.com/DozerMapper/dozer)
* [Orika](https://github.com/orika-mapper)

### JSON序列化

* [Gson](https://github.com/google/gson)
* [Jackson](http://wiki.fasterxml.com/JacksonHome)
* [LoganSquare](https://github.com/bluelinelabs/LoganSquare)

LoganSquare集成了Gson和Jackson的优点，性能最好。Jackson功能最全。

### 代码分析

### 测试

### CI