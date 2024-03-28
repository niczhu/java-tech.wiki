# 实体：
invoker: 领域实体；所有流程都向其靠拢，可执行体；Invoker是由 JavassistProxyFactory 创建
         通过 Javassist 生成 Class 对象，最后再通过反射创建 Wrapper 实例；
         ClassGenerator为刚刚生成的代码构建Class类，并通过反射创建对象，字节码动态植入
invocation: 会话级别模型，包括请求内容，参数等，包含invoker，
URL: 请求协议、接口等信息；注册URL，consumerUrl ,providerUrl等；
exporter: 
wrapper: wrapper为Dubbo SPI扩展类的包装对象，其实际作用起到了代理的作用;wrapper类的存在是为了减少反射的调用


直连方式： address="N/A"
serviceKey： 服务标识，
Exporter.key: exporter对象的属性key==> group1/com.test.api.HelloService:1.0

direcotry
router
loadbalance
cluster#join

registryConfig
ProtocolConfig
providerConfig
consumerConfig
ApplicationConfig

refrenceConfig
serviceConfig

# 缓存：
urls
registryList
WRAPPER_MAP
exporterMap
exporters

# 爆露：
ServiceBean#onEvent
ServiceBean#doExport
解析protocolConfig,providerConfig,
Wrapper.getWrapper(this.interfaceClass)
服务接口名字，反射+字节码，生成服务类的wrapper包装,
构建URL ，dubbo://10.14.166.56:20880/com.test.api.HelloService?anyhost=true&application=provider&bean.name=com.test.api.HelloService&bind.ip=10.14.166.56&bind.port=20880&dubbo=2.0.2&generic=false&group=group1&interface=com.test.api.HelloService&methods=sayHello&pid=6316&release=2.7.0&revision=1.0&side=provider&timestamp=1697607746433&version=1.0
local export = > ServiceBean#exportLocal
remote export =>  
wrapper ,字节码生成服务类接口的实现类及其反射方法invokerMethod()

```java
wrapper字节码生成服务类的反射方法 invokeMethod
public Object invokeMethod(Object o, String n, Class[] p, Object[] v) throws java.lang.reflect.InvocationTargetException{ 
com.test.provider.HelloServiceImpl w; 
try{
 w = ((com.test.provider.HelloServiceImpl)$1); 
}catch(Throwable e){ throw new IllegalArgumentException(e); }
```

# 生成invoker ,`JavassistProxyFactory#getInvoker`
```java
JavassistProxyFactory#getInvoker
public <T> Invoker<T> getInvoker(T proxy, Class<T> type, URL url) {
        final Wrapper wrapper = Wrapper.getWrapper(proxy.getClass().getName().indexOf(36) < 0 ? proxy.getClass() : type);
        return new AbstractProxyInvoker<T>(proxy, type, url) {
            protected Object doInvoke(T proxy, String methodName, Class<?>[] parameterTypes, Object[] arguments) throws Throwable {
                return wrapper.invokeMethod(proxy, methodName, parameterTypes, arguments);
            }
        };
    }
```
ProtocolFilterWrapper#export
protocol.export
开始注册服务
registryUrl=zookeeper://127.0.0.1:2181/org.apache.dubbo.registry.RegistryService?application=provider&dubbo=2.0.2&interface=org.apache.dubbo.registry.RegistryService&pid=6316&release=2.7.0&timestamp=1697607452608
生成registryInvoker==> org.apache.dubbo.rpc.protocol.ProtocolFilterWrapper$1
dubboExporter的key=group1/com.test.api.HelloService:1.0:20880
openServer  => ExchangeServer

registry.key=zookeeper://127.0.0.1:2181/org.apache.dubbo.registry.RegistryService

consumer消费失败时会重试，重试负载策略：
- stick粘性选择策略

# invoker详解：
AbstractProxyInvoker 本地执行类的Invoker，实际通过Java反射的方式执行原始对象的方法。为proxyFactory.getInvoker生成的被wrapper包装过的Invoker-------InvokerWrapper。
AbstractInvoker: 远程通信类的Invoker，实际通过通信协议发起远程调用请求，并接收响应。
AbstraceClusterInvoker 多个远程通信类的Invoker聚合成的集群Invoker，加入了集群容错和负载均衡策略。cluster集群下的Invoker实现，采用模板方法设计模式，abstract定义方法框架，具体方法实现由子类实现。
https://www.cnblogs.com/LBJboy/articles/17211334.html


# 泛化调用
GenericImplFilter 是消费端的处理，
GenericFilter 是服务端的处理

admin泛化原理：https://cn.dubbo.apache.org/zh-cn/blog/2019/08/26/service-test/

# 参考
https://zhuanlan.zhihu.com/p/353354481

https://www.xjx100.cn/news/281821.html?action=onClick

# 如何查看代理类？
dubbo使用wrapper包装类开封装生成的字节码类并动态代理生成代理类,proxy0
如何看到dubbo生成的动态代理类? Arthas: 
curl -O https://arthas.aliyun.com/arthas-boot.jar
挂起dubbo线程
启动Arthas： java -jar arthas-boot.jar；
启动dubbo进程
模糊搜索所有dubbo生成的代理类： sc *Wrap0  或  sc *.proxy*
查看对应代理类的完整代码: jad xxx.HelloServiceImplDubboWrap0
https://www.cnblogs.com/zhujiqian/p/16114954.html
https://www.codenong.com/cs106839615/


同一个应用对于同一个接口既是provider又是consumer时，默认优先走本地injvm，不走rpc负载；





