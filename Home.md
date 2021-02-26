<div align=center><img src="https://gitee.com/jaemon/docs/raw/master/dinger.png"/></div>

&nbsp;

# Welcome to the Dinger(叮鸽) wiki!


&nbsp;


## 环境要求 
 - SpringBoot版本： ![SpringBoot](https://img.shields.io/badge/springboot-1.x%20&%202.x-green?logo=appveyor)
 - JDK版本： ![JDK](https://img.shields.io/badge/JDK-1.8+-green?logo=appveyor)


&nbsp;

## 引入依赖
### 1. Maven方式
```
<dependency>
    <groupId>com.github.answerail</groupId>
    <artifactId>dinger-spring-boot-starter</artifactId>
    <version>${dinger.version}</version>
</dependency>
```

### 2. Gradle方式
```groovy
compile group: 'com.github.answerail', name: 'dinger-spring-boot-starter', version: '${dinger.version}'
```

[dinger.version版本号取值](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/wiki/Dinger-1.1-Upgrade-Log)

&nbsp;


## 变更日志
 - [版本变更日志-Github](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/wiki/Dinger-1.1-Upgrade-Log)
 - [版本变更日志-Gitee](https://gitee.com/jaemon/dingtalk-spring-boot-starter/wikis/Dinger-1.1-Upgrade-Log)

&nbsp;

### Dinger & DingTalk
 - 本项目包含Dinger和DingTalk两种中间件。
 - WIKI文档文件名以 `**Dinger-X.X**`(如: Dinger-1.1-Upgrade-Log) 开头的均为Dinger组件相关文档，除此之外为DingTalk组件文档。
 - Dinger支持钉钉和企业微信两种群机器人，DingTalk只支持钉钉机器人功能，推荐使用Dinger。

&nbsp;

## DingTalk使用文档
 - [DingTalk-Documents](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/wiki/DingTalk-Documents)

> 说明： `DingTalk作为Dinger的前身，只对钉钉群机器人消息发送功能进行支持`。