Welcome to the spring-boot-mybatis wiki!
spring-boot-mybatis主要完成了一下工作：
1、完成了spring boot整合mybatis
2、完成了spring boot web应用的非war包打包部署,包括静态资源css、js和jsp等的配置
3、整合了spring boot profile
4、添加了启动脚本，可以直接运行（注意需要修改application-@profileActive@.properties中的server.address）
5、整合了HikariCP-java6数据库连接池
6、包含一个echarts插件的一个使用实例，地址为(${your server address}/user/welcome)
7、独立启动web应用，内嵌tomcat