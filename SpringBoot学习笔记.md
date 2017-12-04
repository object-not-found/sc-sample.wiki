# SpringBoot
**配置多环境思路：** 
1. 在application.properties中配置通用内容，并使用spring.profiles.active指定默认配置，例如spring.profiles.active=dev，设置dev为默认环境。
2. 在application-{profile}.properties中配置各个环境的不同内容。
3. 运行时使用--spring.profiles.active指定要激活的环境，例如--spring.profiles.active-pre激活了预生产环境。

**springboot中属性加载顺序**
1. 在命令行中传入的参数
2. SPRING_APPLICATION_JSON中的属性，SPRING_APPLICATION_JSON是以JSON格式配置在系统环境变量中的内容。
3. java:comp/env中的JNDI属性。
4. Java的系统属性，可以通过System.getProperties()获得的内容。
5. 操作系统的环境变量。
6. 通过random.*配置的随机属性。
7. 位于当前应用jar包之外，针对不同{profile}环境的配置文件内容，例如application-{profile}.properties或是YAML定义的配置文件。
8. 位于当前应用jar包之内，针对不同{profile}环境的配置文件内容，例如application-{profile}.properties或是YAML定义的配置文件。
9. 位于当前应用jar包之外的application.properties和YAML配置内容。
10. 位于当前应用jar包之内的application.properties和YAML配置内容。
11. 在@Configuration注解修改的类中，通过@PropertySource注解定义的属性。
12. 应用默认属性，使用SpringApplication.setDefaultProperties定义的内容。

优先级按上面的顺序由高到低，数字越小优先级越高。如果springBoot在优先级更高的位置找到了配置，那么它就会无视优先级低的配置。

SpringApplication类默认会把以“--”开头的命令行参数转化成应用中可以使用的配置参数，如“--name=Alex”会设置配置参数“name”的值为“Alex”。如果不需要这个功能，可以通过“SpringApplication.setAddCommandLineProperties(false)”禁用解析命令行参数。

属性文件是最常见的管理配置属性的方式，SpringBoot提供的SpringApplication类会搜索并加载application.properties文件来获取配置属性值。SpringApplication类会在下面位置搜索该文件：
* 当前目录的“/config”子目录
* 当前目录
* classpath中的“/config”包
* classpath
上面的顺序也表示了该位置上包含的属性文件的优先级。优先级按照从高到低的顺序排列。可以通过“spring.config.name”配置属性来指定不同的属性文件名称。也可以通过“spring.config.location”来添加额外的属性文件的搜索路径。如果应用中包含多个profile，可以为每个profile定义各自的属性文件，按照“application-{profile}”来命名。

我们在项目启动的时候，有时候需要先启动一些初始化的类，以前比较常见的做法是写在static块中，SpringBoot提供了一个CommandLineRunner接口，实现这个接口的类总是会被优先启动，并优先执行CommandLineRunner接口中提供的run()方法。如果有多个CommandLineRunner接口的实现类，可以通过@Order来规定所有实现类的运行顺序，value值越小执行优先级越高。

**Tomcat**
Tomcat是SpringBoot的默认容器，下面是几个常用的配置：
```
#  tomcat最大线程数，默认200
server.tomcat.max-threads=800
#  tomcat的URI编码
server.tomcat.uri-encoding=UTF-8
#  存放Tomcat的日志、Dump等文件的临时文件夹，默认为系统的tmp文件夹
server.tomcat.basedir=H:/springboot-tomcat-tmp
#  打开Tomcat的Access日志，并可以设置日志格式的方法
server.tomcat.access-log-enabled=true
server.tomcat.access-log-pattern=
#  accesslog目录，默认在basedir/logs
server.tomcat.accesslog.directory=
#  日志文件目录
logging.path=H:/springboot-tomcat-tmp
#  日志文件名称，默认为spring.log
logging.file=myapp.log
```

**部署SpringBoot项目到JavaEE容器**
1. 修改启动类，继承SpringBootServletInitializer并重写configure方法：
```
public class SpringBootSampleApplication extends SpringBootServletInitializer{
   private static final Logger logger = LoggerFactory.getLogger(SpringBootSampleApplication.class);
   @Override
   protected SpringApplicationBuilder configure(SpringApplicationBuilder builder){
      return builder.sources(this.getClass());
   }
}
```
2. 修改pom文件中jar为war
```
<!-- <packaging>jar</packaging> -->
<packaging>war</packaging>
```
3. 修改pom文件，排除Tomcat插件
```
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-web</artifactId>
  <exclusions>
    <exclusion>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-starter-tomcat</artifactId>
    </exclusion>
  </exclusions>
</dependency>
```
4. 打包部署到服务器，使用命令mvn clean package打包后，同一般J2EE项目一样部署到web容器。

**使用profile区分环境**
SpringBoot可以在“配置文件”、“Java代码”、“日志配置”中来配置profile区分不同环境执行不同的结果。
1. 配置文件
   使用配置文件application.yml和application.properties有所区别
   以application.properties为例，通过文件名来区分环境application-{profile}.properties
   application.properties
   ```
   app.name=myApp
   spring.profiles.active=dev
   server.port=8080
   ```
   application-dev.properties
   ```
   server.port=8081
   ```
   application-pre.properties
   ```
   server.port=8082
   ```
   在启动程序的时候通过添加--spring.profiles.active={profile}来指定具体使用的配置。
   例如我们执行java -jar demo.jar --spring.profiles.active=dev，那么上面3个文件中的内容将被如何应用呢？
   SpringBoot会先加载默认的配置文件，然后使用具体指定的profile中的配置去覆盖默认配置。
   app.name只存在于默认文件application.properties中，因为指定环境中不存在相同的配置，所以不会被覆盖。
   server.port默认为8080，但是我们指定了环境后，将会被覆盖。如果指定的是pre环境，server.port值为8082。
   spring.profiles.active默认指定dev环境，如果我们在运行时指定--spring.profiles.active=pre，那么将应用pre环境，最终server.port的值为8082。
2. Java类中的@Profile注解
   下面2个不同的类实现了同一个接口，@Profile注解指定了具体环境。
   ```
   //接口定义
   public interface SendMessage{
      public void send();
   }

   //Dev环境实现类
   @Component
   @Profile("dev")
   public class DevSendMessage implements SendMessage{
      @Override
      public void send(){
         System.out.println("====Dev Send()====");
      }
   }

   //pre环境实现类
   @Component
   @Profile("pre")
   public class PreSendMessage implements SendMessage{
      @Override
      public void send(){
         System.out.println("====Pre Send()====");
      }
   }

   //启动类
   @SpringBootApplication
   public class ProfileDemoApplication{
      @Value("app.name")
      private String name;
      @Autowired
      private SendMessage sendMessage;
     
      @PostConstruct
      public void init(){
         //会根据profile指定的环境实例化对应的类
         sendMessage.send();
      }
   }
   ```
3. logback-spring.xml也支持有节点来支持区分
   ```
   <?xml version="1.0" encoding="UTF-8"?>
   <configuration>
     <include resource="org/springframework/boot/logging/logback/base.xml" />
     <logger name="org.springframework.web" level="INFO" />

     <springProfile name="default">
       <logger name="org.springboot.sample" level="TRACE" />
     </springProfile>

     <springProfile name="dev">
       <logger name="org.springboot.sample" level="DEBUG" />
     </springProfile>

     <springProfile name="pre">
       <logger name="org.springboot.sample" level="INFO" />
     </springProfile>
   </configuration>
   ```
   文件名不要用logback.xml，请使用logback-spring.xml。

**端点监控**
在SpringBoot中加入端点监控模块spring-boot-starter-actuator只需要加入依赖即可，
```
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```
actuator模块中实现了一些原生端点，根据端点的作用，可以将原生端点分为三大类:
* 应用配置类：获取应用程序中加载的应用配置、环境变量、自动化配置报告等与SpringBoot应用密切相关的配置类信息。
  SpringBoot为了改善传统Spring应用繁杂的配置内容，采用了包扫描和自动化配置的机制来加载原本集中于XML文件中的各项内容，这样使得整个应用的实例创建和依赖关系等信息都被离散到了各个配置类的注解上从而使分析整个应用中资源和实例的各种关系变得非常困难。这类端点可以帮助我们获取一系列关于Spring应用配置内容的详细报告比如自动化配置的报告，Bean创建的报告，环境属性的报告等。
  /autoconfig：该端点用来获取应用的自动化配置报告，其中包括所有自动化配置的候选项。同时还列出了每个候选项是否满足自动化配置的各个先决条件。所以，该端点可以帮助我们方便地找到一些自动化配置为什么没有生效的具体原因。该报告内容将自动化配置内容分为以下两个部分。

* 度量指标类：获取应用程序运行过程中用于监控的度量指标，比如内存信息、线程池信息、HTTP请求统计等。
* 操作控制类：提供了对应用的关闭等操作类功能。
