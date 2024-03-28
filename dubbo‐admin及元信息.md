使用dubbo-admin时，provider,consumer,admin尽量使用3.0+版本；注意升级后，netty要4.1+

消费者与提供者在同一台机器启动时，qos-port=22222，二者配置不可相同，qos-port=33333
admin后台要读取元数据，需要在provider.xml中配置：<dubbo:metadata-report address="zookeeper://127.0.0.1:2181" />

dubbo-admin-server中的properties中配置元数据上报地址：
```properties
dubbo.registry.address=zookeeper://127.0.0.1:2181
dubbo.metadata-report.address=zookeeper://127.0.0.1:2181
```

metadata元数据信息在zk中保存，启动时先初始化保存在本地LURcache中，同时在admin请求时也会缓存一会在内容中，通过AbstractCacheManager类中的CacheRefreshTask
定时机制10刷新内存refresh，CacheRefreshTask
同时在本地缓存一份文件file,
System.getProperty("user.home") + "/.dubbo/dubbo-metadata-{provider}-127.0.0.1-2181.cache"
元数据模型实体类：org.apache.dubbo.metadata.MetadataInfo

初始化amin流程：DynamicConfiguration -> spi代理生成ZookeepperDynamicConfiguration ->

zk注册中心的元数据为
```json
{
    "parameters":{
        "side":"provider",
        "release":"2.7.0",
        "methods":"sayHello",
        "dubbo":"2.0.2",
        "interface":"com.test.api.HelloService",
        "version":"1.0",
        "generic":"false",
        "revision":"1.0",
        "application":"provider",
        "bean.name":"com.test.api.HelloService",
        "group":"group1",
        "anyhost":"true"
    },
    "canonicalName":"com.test.api.HelloService",
    "codeSource":"file:/D:/workspace/java/javaTest/mydubbo/dubbo-2.7-demo/target/classes/",
    "methods":[
        {
            "name":"sayHello",
            "parameterTypes":[
                "java.lang.String"
            ],
            "returnType":"java.lang.String"
        }
    ],
    "types":[
        {
            "type":"java.lang.String",
            "properties":{
                "value":{
                    "type":"char[]"
                },
                "hash":{
                    "type":"int"
                }
            }
        },
        {
            "type":"int"
        },
        {
            "type":"char"
        }
    ]
}
```