## springboot 2.x
| 版本号                                                       | 发布日期   | 变更说明                                                     | 提交ID                                   |
| ------------------------------------------------------------ | ---------- | ------------------------------------------------------------ | ---------------------------------------- |
| **DingTalk 1.x**                                             | -          | [V1.X使用文档](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/wiki/Docs-for-DingTalk-1.x) |                                          |
| - 1.0.1                                                      | 2020-07-23 | 初始化版本<br /> + 支持通知消息体自定义<br />+ 支持异常回调  | 22e5a2e39dd8a0683c179c538f68785ed7b2ee5c |
| - 1.0.2                                                      | 2020-07-24 | + 支持markdown消息体                                         | 8fa4ad795b25f1bd9b1323f7d7be1b48fefbdb8d |
| - 1.0.3                                                      | 2020-07-25 | + 支持验签<br /> + 支持异步消息发送<br /> + 支持异步结果回调 | 6e2f19d37a3b82ae8d6c6bc6ff31282da64f1b73 |
| - 1.0.4                                                      | 2020-08-01 | + 新增支持以下消息类型<br /> (1). 独立跳转ActionCard类型<br />(2). 整体跳转ActionCard类型<br />(3). FeedCard类型<br /> + 支持服务状态监控消息通知<br /> + 支持自定义服务状态通知消息体<br /> + 支持DingTalk全局开关配置<br /> + 支持个性化统一配置 | 12b32866be79024e6fceecf4f9d837df4e5f58ca |
| - [1.0.5](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/releases/tag/1.0.5-RELEASE) | 2020-08-08 | + 支持tokenId加密<br /> + 支持配置属性校验<br />             | 010f5d9685526666b0cc4f9215d729c28aa50743 |
| **DingTalk 2.x**                                             | -          | [V2.X使用文档](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/wiki/Docs-for-DingTalk-2.x) |                                          |
| - 2.0.0                                                      | 2020-09-06 | + 支持 XXXDinger.xml xml方式消息配置<br /> + 支持@DingerText&@DingerMarkdown注解方式消息配置 | af16cdac8e3e44c6759163779031c7f4b01ecaf6 |
| - 2.0.1                                                      | 2020-09-13 | + 新增 @DingerConfiguration 注解支持Dinger层级别钉钉机器人信息配置<br /> + 新增 @AsyncExecute 注解支持Dinger层级别设置异步发送 | 5d66392f72b8dfe07af0d229d2556c933cb4ef03 |
| - 2.0.2                                                      | 2020-09-20 | + 新增dinger xml文件编写约束<br /> M 修复部分存在缺陷        | 20ad2825e2a65927c345a2088a3a9d4a65b96083 |
| - 2.0.3                                                      | 2020-10-14 | M fixed [Issues #2](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/issues/2) | 39e6ec566af0373dd53981c135549ca4ffa533f5 |
| - 2.0.4                                                      | 2020-10-18 | M fixed [Issues #3](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/issues/3) && 部分存在缺陷 | a174ed6f9b8ed0efddf79b1a868b299bbd3821dc |
| - 2.0.5                                                      | 2020-11-11 | + 支持动态配置机器人信息(`DingerHelper.assignDinger`)        | 59609cba2fa8e42dad4f9f01a1b4618c8ad5e3c9 |
| - [2.0.6](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/tree/dingtalk-2.x) | 2021-01-26 | M fixed [Issues #10](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/issues/10) 修复xml配置下打包时读取文件异常 | b6fe5032550197cf016e702036af2e3d9972506c |
| **DingTalk 3.x**                                             | -          | [V3.X使用文档](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/wiki/Docs-for-DingTalk-3.x) |                                          |
| - 3.0.0                                                      | 2020-11-22 | + 支持多机器人配置切换                                       | 9cad79690f5dfb25902ed03f4d976c68750b5f05 |
| - 3.1.0                                                      | 2020-12-12 | M 完善多机器人配置功能<br /> M 使用springboot内置序列化工具jackson | b3d3b8d6dbdf923e6fd465a405de3f9ba8dbd45a |
| - 3.1.1                                                      | 2020-12-20 | + 支持devtools, fixed gitee [Issues #I29N15](https://gitee.com/jaemon/dingtalk-spring-boot-starter/issues/I29N15) | 5d5b691ec090df9f4955cba99ec9eec5ec94cb5e |
| - [3.1.2](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/tree/dingtalk-3.x) | 2021-01-26 | M fixed [Issues #10](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/issues/10) 修复xml配置下打包时读取文件异常 | 256265729406f50f640a553a09e9795228b8f465 |

&nbsp;

## springboot 1.x
| 版本号                                                       | 发布日期   | 变更说明                                                     | 提交ID                                   |
| ------------------------------------------------------------ | ---------- | ------------------------------------------------------------ | ---------------------------------------- |
| - 3.0.0-SP1                                                  | 2020-12-12 | + 适配springboot1.x版本(springboot1.x 建议`1.3.1.RELEASE`及以上) | 8b076bdc77fbc4765eef0578992e24537dae9685 |
| - [3.0.1-SP1](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/tree/dingtalk-3.x-sp1) | 2021-01-26 | M fixed [Issues #10](https://github.com/AnswerAIL/dingtalk-spring-boot-starter/issues/10) 修复xml配置下打包时读取文件异常 | a2ade8b27bfab971a06e1f5687227690e75c3055 |