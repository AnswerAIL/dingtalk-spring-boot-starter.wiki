

```java
@SpringBootApplication
@DingerScan(basePackages = "com.jaemon.demo.dinger")
@EnableMultiDinger(
    	// 对钉钉的发送使用多机器人配置
        @MultiDinger(
            dinger = DingerType.DINGTALK, 
            handler = DingTalkMultiHandler.class
        )
)
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```


```java
public class DingTalkMultiHandler implements DingerConfigHandler {
    @Override
    public List<DingerConfig> dingerConfigs() {
        List<DingerConfig> dingerConfigs = new ArrayList<>();
        // 注意这里的dingerConfig根据实际情况配置
        dingerConfigs.add(
                DingerConfig.instance("tokenId1", "secret1")
        );
        dingerConfigs.add(
                DingerConfig.instance("tokenId2", "secret2")
        );
        dingerConfigs.add(
                DingerConfig.instance("tokenId3", "secret3")
        );
        return dingerConfigs;
    }

    @Override
    public Class<? extends AlgorithmHandler> algorithmHandler() {
        // 使用轮询算法
        return RoundRobinHandler.class;
    }
}
```

