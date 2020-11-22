# DingTalk 2.x升级到DingTalk 3.x 

如果您现在的项目中已经使用了DingTalk 2.x功能组件，但是想在已有版本的基础上使用3.x的多机器人配置功能，请根据以下步骤进行升级。

&nbsp;

**升级具体步骤**
 1. 依赖jar包版本更新为`3.0.0-RELEASE`
 2. 在Spring Boot启动类上增加注解`@EnableMultiDinger(GlobalDingerConfigHandler.class)`
 3. 定义全局多机器人处理器类`GlobalDingerConfigHandler`，具体代码如下：
***

```java
public class GlobalDingerConfigHandler implements DingerConfigHandler {
    @Override
    public List<DingerConfig> dingerConfigs() {
        // 机器人配置信息集合        
        ArrayList<DingerConfig> dingerConfigs = Lists.newArrayList();
        dingerConfigs.add(new DingerConfig("tokenId1", "secret1"));
        dingerConfigs.add(new DingerConfig("tokenId2", "secret2"));
        // ... 
        return dingerConfigs;
    }

    @Override
    public Class<? extends AlgorithmHandler> algorithmHandler() {
        // 系统提供四种算法实现, 也可自定义
        return DingerHandler.class;
        // 自定义算法
//        return CustomAlgorithmHandler.class
    }
}
```

**系统为AlgorithmHandler提供四种算法实现**

- **DefaultHandler**： 返回默认使用的机器人账号
- **DingerHandler**： [钉钉机器人发送消息频率限制算法-每个机器人每分钟最多发送20条](https://ding-doc.dingtalk.com/doc#/serverapi3/pghqkk)
  - 每分钟发送次数可通过启动参数进行更改`-Dmulti.dinger.minute.limit.count=10`
  - eg：` java -Dmulti.dinger.minute.limit.count=10 -jar service.jar`
- **RandomHandler**： 随机选择算法
- **RoundRobinHandler**： 轮询算法
- **自定义算法**

```java
public class CustomAlgorithmHandler implements AlgorithmHandler {
    @Override
    public DingerConfig handler(List<DingerConfig> dingerConfigs, DingerConfig defaultDingerConfig) {
        // 多机器人使用逻辑代码...
        return dingerConfigs.get(1);
    }
}
```