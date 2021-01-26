## springboot 2.x
| 版本号        | 发布日期       | 变更说明                                   |
| ------------- | ---------- | ------------------------------------------ |
| **DingTalk 1.x** | - | [V1.X使用文档](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/wiki/Docs-for-DingTalk-1.x) |
| - [1.0.1](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/releases/tag/1.0.1-RELEASE) | 2020-07-23 | 初始化版本<br /> + 支持通知消息体自定义<br />+ 支持异常回调 |
| - [1.0.2](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/releases/tag/1.0.2-RELEASE) | 2020-07-24 | + 支持markdown消息体 |
| - [1.0.3](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/releases/tag/1.0.3-RELEASE) | 2020-07-25 | + 支持验签<br /> + 支持异步消息发送<br /> + 支持异步结果回调 |
| - [1.0.4](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/releases/tag/1.0.4-RELEASE) | 2020-08-01 | + 新增支持以下消息类型<br /> (1). 独立跳转ActionCard类型<br />(2). 整体跳转ActionCard类型<br />(3). FeedCard类型<br /> + 支持服务状态监控消息通知<br /> + 支持自定义服务状态通知消息体<br /> + 支持DingTalk全局开关配置<br /> + 支持个性化统一配置 |
| - [1.0.5](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/releases/tag/1.0.5-RELEASE) | 2020-08-08 | + 支持tokenId加密<br /> + 支持配置属性校验<br /> |
| **DingTalk 2.x** | - | [V2.X使用文档](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/wiki/Docs-for-DingTalk-2.x) |
| - [2.0.0](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/releases/tag/2.0.0-RELEASE) | 2020-09-06 | + 支持 XXXDinger.xml xml方式消息配置<br /> + 支持@DingerText&@DingerMarkdown注解方式消息配置 |
| - [2.0.1](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/releases/tag/2.0.1-RELEASE) | 2020-09-13 | + 新增 @DingerConfiguration 注解支持Dinger层级别钉钉机器人信息配置<br /> + 新增 @AsyncExecute 注解支持Dinger层级别设置异步发送 |
| - [2.0.2](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/releases/tag/2.0.2-RELEASE) | 2020-09-20 | + 新增dinger xml文件编写约束<br /> M 修复部分存在缺陷  |
| - [2.0.3](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/releases/tag/2.0.3-RELEASE) | 2020-10-14 | M fixed [Issues #2](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/issues/2)  |
| - [2.0.4](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/releases/tag/2.0.4-RELEASE) | 2020-10-18 | M fixed [Issues #3](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/issues/3) && 部分存在缺陷  |
| - [2.0.5](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/releases/tag/2.0.5-RELEASE) | 2020-11-11 | + 支持动态配置机器人信息(`DingerHelper.assignDinger`)  |
| - [2.0.6](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/tree/dingtalk-2.x) | 2021-01-26 | M fixed [Issues #10](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/issues/10) 修复xml配置下打包时读取文件异常  |
| **DingTalk 3.x** | - | [V3.X使用文档](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/wiki/Docs-for-DingTalk-3.x) |
| - [3.0.0](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/releases/tag/3.0.0-RELEASE) | 2020-11-22 | + 支持多机器人配置切换  |
| - [3.1.0](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/releases/tag/3.1.0-RELEASE) | 2020-12-12 | M 完善多机器人配置功能<br /> M 使用springboot内置序列化工具jackson |
| - [3.1.1](https://github.com/AnswerAIL/dingtalk-spring-boot-starter) | 2020-12-20 | + 支持devtools, fixed gitee [Issues #I29N15](https://gitee.com/jaemon/dingtalk-spring-boot-starter/issues/I29N15) |
| - [3.1.2](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/tree/dingtalk-3.x) | 2021-01-26 | M fixed [Issues #10](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/issues/10) 修复xml配置下打包时读取文件异常 |

&nbsp;

## springboot 1.x
| 版本号        | 发布日期       | 变更说明                                   |
| ------------- | ---------- | ------------------------------------------ |
| - [3.0.0-SP1](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/releases/tag/3.0.0-SP1) | 2020-12-12 | + 适配springboot1.x版本(springboot1.x 建议`1.3.1.RELEASE`及以上)  |
| - [3.0.1-SP1](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/tree/dingtalk-3.x-sp1) | 2021-01-26 | M fixed [Issues #10](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/issues/10) 修复xml配置下打包时读取文件异常  |