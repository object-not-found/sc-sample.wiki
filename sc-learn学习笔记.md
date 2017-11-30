**配置多环境思路：** 
1.    在application.properties中配置通用内容，并使用spring.profiles.active指定默认配置，例如spring.profiles.active=dev，设置dev为默认环境。
2.   在application-{profile}.properties中配置各个环境的不同内容。
3.   运行时使用--spring.profiles.active指定要激活的环境，例如--spring.profiles.active-pre激活了预生产环境。

**springboot中属性加载顺序**
