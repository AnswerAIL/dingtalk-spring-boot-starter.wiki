# 1. 交互使用钉钉和企业微信
## 配置文件配置
```yaml
spring:
  dinger:
    project-id: ${spring.application.name}
    # 默认使用企业微信
    default-dinger: wetalk
    dingers:
      # 使用钉钉机器人, 请根据自己机器人配置信息进行修改
      dingtalk:
        tokenId: 87dbeb7bc28894c3ycyl3d12457228ad309966275b5f427cd85f9025ebb520cf
        secret: AEQ74a9039ai01f2ljm017b90ycye9asg6335f97c658ff37ff371ec8120581c7f09
      # 使用企业微信机器人, 请根据自己机器人配置信息进行修改
      wetalk:
        token-id: 32865206-7082-46l5-8j39-2m7ycy6d868
```

## 使用Dinger
```java
@Component
public class AppInit implements InitializingBean {
    @Autowired
    private DingerSender dingerSender;
    @Override
    public void afterPropertiesSet() throws Exception {
        // 指定发送给默认Dinger(详见配置spring.dinger.default-dinger参数值)
        dingerSender.send(MessageSubType.TEXT, DingerRequest.request("Hello World, Hello Dinger"));
        // 指定发送给钉钉
        dingerSender.send(DingerType.DINGTALK, MessageSubType.MARKDOWN, DingerRequest.request("Hello World, Hello Dinger", "启动通知"));
    }
}
```


&nbsp;

# 2. 使用注解方式统一管理消息体
## 配置文件配置
### 钉钉机器人配置方式
```yaml
spring:
  dinger:
    project-id: ${spring.application.name}
    dingers:
      # 使用钉钉机器人, 请根据自己机器人配置信息进行修改
      dingtalk:
        tokenId: 87dbeb7bc28894c3ycyl3d12457228ad309966275b5f427cd85f9025ebb520cf
        secret: AEQ74a9039ai01f2ljm017b90ycye9asg6335f97c658ff37ff371ec8120581c7f09
```


### 企业微信机器人配置方式
```YAML
spring:
  dinger:
    project-id: ${spring.application.name}
    dingers:
      # 使用企业微信机器人, 请根据自己机器人配置信息进行修改
      wetalk:
        token-id: 32865206-7082-46l5-8j39-2m7ycy6d868
```


## 启动类引入DingerScan注解
```java
@SpringBootApplication
@DingerScan(basePackages = "com.jaemon.demo.dinger")
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }

}
```


## 定义Dinger层
```java
package com.jaemon.demo.dinger;

public interface UserDinger {

    @DingerText(value = "恭喜用户${userName}登录成功!")
    DingerResponse success(String userName);

    @DingerMarkdown(
            value = "#### 用户登录通知\n - 用户Id： ${userId}\n - 用户名： ${userName}",
            title = "用户登录反馈"
    )
    DingerResponse failed(long userId, String userName);

}
```


## 使用Dinger
```java
@Component
public class AppInit implements InitializingBean {
    @Autowired
    private UserDinger userDinger;
    @Override
    public void afterPropertiesSet() throws Exception {
        userDinger.success("Jaemon");
        userDinger.failed(1, "Jaemon");
    }
}
```