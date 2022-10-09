- [A. 非Spring场景（例如Spark，或者更编程化的控制RPC通信）](#a--spring-----spark----------rpc---)
  * [1. 不使用protoc编译](#1----protoc--)
    + [1.1 添加maven依赖](#11---maven--)
    + [1.2 为服务端和消费端创建公共接口](#12---------------)
    + [1.3 服务端编写业务逻辑并启动](#13-------------)
    + [1.4 客户端创建并发起调用](#14-----------)
  * [2. 使用protoc编译](#2---protoc--)
    + [2.1 添加maven依赖](#21---maven--)
    + [2.2 客户端创建公共接口](#22----------)
    + [2.3 客户端创建并发起调用](#23-----------)
- [B. SpringBoot场景（类似Spring MVC）](#b-springboot-----spring-mvc-)
- [C. SpringCloud场景（完整的微服务应用）](#c-springcloud------------)

# A. 非Spring场景（例如Spark，或者更编程化的控制RPC通信）
## 1. 不使用protoc编译

Java POJO类定义调用API。用于Java语言间调用，以及跨语言proto文件可手动翻译为Java接口和POJO对象。

### 1.1 添加maven依赖
``` xml
<dependency>
    <groupId>com.baidu.cloud</groupId>
    <artifactId>starlight-all</artifactId>
    <version>${最新版本}</version>
</dependency>
```
### 1.2 为服务端和消费端创建公共接口

`跨语言场景按照proto文件定义翻译为Java接口与POJO定义`

`src/main/java/com/baidu/cloud/demo/api/UserService.java`

``` Java
public interface UserService {
    User getUser(Long userId);
}
```
### 1.3 服务端编写业务逻辑并启动

编写业务逻辑

`src/main/java/com/baidu/cloud/demo/provider/service/UserServiceImpl.java`

```Java
public class UserServiceImpl implements UserService {
    @Override
    public User getUser(Long userId) {
        User user = new User();
        user.setUserId(userId);
        user.setGender(Gender.MALE);
        user.setMap(Collections.singletonMap("key", new Address("Beijing")));
        return user;
    }
}
```

启动server

`src/main/java/com/baidu/cloud/demo/provider/DemoProviderApp.java`

```Java
public class DemoProviderApp {
    public static void main(String[] args) {
        // 初始化server
        TransportConfig transportConfig = new TransportConfig();
        StarlightServer starlightServer = new DefaultStarlightServer("localhost", 8005, transportConfig);
        starlightServer.init();

        // 暴露接口信息
        ServiceConfig serviceConfig = new ServiceConfig();
        starlightServer.export(UserService.class, new UserServiceImpl(), serviceConfig);

        // 开启服务
        starlightServer.serve();

        synchronized (DemoProviderApp.class) {
            try {
                DemoProviderApp.class.wait();
            } catch (Throwable e) {
            }
        }
    }
}
```

### 1.4 客户端创建并发起调用

`src/main/java/com/baidu/cloud/demo/consumer/DemoConsumerApp.java`

```Java
public class DemoConsumerApp {

    public static void main(String[] args) {
        // 创建Client
        TransportConfig config = new TransportConfig(); // 传输配置
        StarlightClient starlightClient = new SingleStarlightClient("localhost", 8005, config);
        starlightClient.init();

        // 服务配置
        ServiceConfig clientConfig = new ServiceConfig(); // 服务配置
        clientConfig.setProtocol("brpc");
        // clientConfig.setServiceId("demo.EchoService"); // 跨语言时指定服务端定义的serviceName

        // 生成代理
        JDKProxyFactory proxyFactory = new JDKProxyFactory();
        UserService userService = proxyFactory.getProxy(UserService.class, clientConfig, starlightClient);

        // 发起调用
        User user = userService.getUser(1L);
        System.out.println(user.toString());

        // 销毁client
        starlightClient.destroy();

        System.exit(0);
    }
}
```
## 2. 使用protoc编译

编译proto文件为调用API。特用于客户端跨语言调用时，proto文件复杂无法手动翻译为POJO类。

### 2.1 添加maven依赖

按照如下添加并配置protoc-jar-maven-plugin，执行maven compile将proto文件编译为Java类。

``` xml
<dependency>
    <groupId>com.baidu.cloud</groupId>
    <artifactId>starlight-all</artifactId>
    <version>${最新版本}</version>
</dependency>

    <build>
        <plugins>
            <!--编译proto文件为Java对象-->
            <plugin>
                <groupId>com.github.os72</groupId>
                <artifactId>protoc-jar-maven-plugin</artifactId>
                <version>3.6.0.1</version>
                <executions>
                    <execution>
                        <id>generate-sources</id>
                        <phase>generate-sources</phase>
                        <goals>
                            <goal>run</goal>
                        </goals>
                        <configuration>
                            <!--仅支持pb2.5-->
                            <protocVersion>2.5.0</protocVersion>
                            <addSources>none</addSources>
                            <includeStdTypes>true</includeStdTypes>
                            <!--proto文件编译生成的Java类存放位置-->
                            <outputDirectory>src/main/java</outputDirectory>
                            <inputDirectories>
                                <!--proto文件存放位置-->
                                <include>src/main/proto</include>
                            </inputDirectories>
                        </configuration>
                    </execution>
                    <execution>
                        <id>generate-test-sources</id>
                        <phase>generate-test-sources</phase>
                        <goals>
                            <goal>run</goal>
                        </goals>
                        <configuration>
                            <protocVersion>2.5.0</protocVersion>
                            <includeStdTypes>true</includeStdTypes>
                            <addSources>none</addSources>
                            <outputDirectory>src/test/java</outputDirectory>
                            <inputDirectories>
                                <include>src/test/proto</include>
                            </inputDirectories>
                        </configuration>
                    </execution>
                </executions>
            </plugin>

        </plugins>
    </build>
```
### 2.2 客户端创建公共接口

客户端依照proto文件手写Java接口作为与服务端交互的接口，methodName需与proto文件中一致，接口名不做要求，参数与返回值为上步生成的Java类。

```Java
public interface UserProtoService {
    // UserPb.UserProto为proto编译插件生成的类
    // Echo与proto文件定义的方法名一致
    UserPb.UserProto Echo(UserPb.UserProto user);
}
```

### 2.3 客户端创建并发起调用
```Java
public class BrpcProtoConsumer {

    public static void main(String[] args) {

        // 创建Client
        TransportConfig config = new TransportConfig(); // 传输配置
        StarlightClient starlightClient = new SingleStarlightClient("localhost", 8005, config);
        starlightClient.init();

        // 服务配置
        ServiceConfig clientConfig = new ServiceConfig(); // 服务配置
        clientConfig.setProtocol("brpc");
        clientConfig.setServiceId("demo.UserService"); // 跨语言时指定服务端定义的serviceName

        // 生成代理
        JDKProxyFactory proxyFactory = new JDKProxyFactory();
        UserProtoService userService = proxyFactory.getProxy(UserProtoService.class, clientConfig, starlightClient);
     
        // 发起调用
        UserPb.ExtInfoProto extInfoProto = UserPb.ExtInfoProto.newBuilder()
                .setKey("brpckey")
                .setValue("brpcvalue")
                .build();

        UserPb.UserProto user = UserPb.UserProto.newBuilder()
                .setUserId(12L)
                .setUserName("Brpc User")
                .addExtInfos(extInfoProto)
                .build();

        UserPb.UserProto result = userService.Echo(user);
        System.out.println("User result is " + result);
      
        clusterClient.destroy();
        System.exit(0);
    }
}
```
# B. SpringBoot场景（类似Spring MVC）

# C. SpringCloud场景（完整的微服务应用）