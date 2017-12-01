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


