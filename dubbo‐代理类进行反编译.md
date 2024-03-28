# 对dubbo的代理类进行返回编译,观察动态代理生产的类信息

```java
public void setPropertyValue(Object o, String n, Object v)
{ 

com.test.api.HelloService w; 

try{

w = ((com.test.api.HelloService)$1); 
 
}catch(Throwable e){
 throw new IllegalArgumentException(e); 
}


public Object getPropertyValue(Object o, String n){ 
com.test.api.HelloService w;
 try{ 
 w = ((com.test.api.HelloService)$1); 
 }catch(Throwable e){ throw new IllegalArgumentException(e); }
 
 
 
 public Object invokeMethod(Object o, String n, Class[] p, Object[] v) throws java.lang.reflect.InvocationTargetException{

 com.test.api.HelloService w; 
 
try{ 
	w = ((com.test.api.HelloService)$1); 
}catch(Throwable e){ throw new IllegalArgumentException(e); }

try{ 
	if( "sayHello".equals( $2 )  &&  $3.length == 1 ) 
	{ 

	return ($w)w.sayHello((java.lang.String)$4[0]); 
	} 
	
	} catch(Throwable e) {   
		throw new java.lang.reflect.InvocationTargetException(e);  
 } throw new org.apache.dubbo.common.bytecode.NoSuchMethodException("Not found method \""+$2+"\" in class com.test.api.HelloService."); 
}

```


wrapper字节码生成服务类的实现类反射方法 invokeMethod
```java
public Object invokeMethod(Object o, String n, Class[] p, Object[] v) throws java.lang.reflect.InvocationTargetException{ 
com.test.provider.HelloServiceImpl w; 
try{ 
	w = ((com.test.provider.HelloServiceImpl)$1); 
}catch(Throwable e){ throw new IllegalArgumentException(e); } 
try{ 
	if( "sayHello".equals( $2 )  &&  $3.length == 1 ) {
		return ($w)w.sayHello((java.lang.String)$4[0]); 
}
```

server中的invoker.invoke(invocation)中的invocation中的 invoker是
`class org.apache.dubbo.rpc.protocol.ProtocolFilterWrapper$1`


# dubbo协议及URL对象
DubboProtocol -  -  -  [DUBBO] disconnected from /10.14.166.56:60595,
url:dubbo://10.14.166.56:20880/com.test.api.HelloService?anyhost=true&application=provider&bean.name=com.test.api.HelloService&bind.ip=10.14.166.56&bind.port=20880&channel.readonly.sent=true&codec=dubbo&dubbo=2.0.2&generic=false&group=group1&heartbeat=60000&interface=com.test.api.HelloService&methods=sayHello&pid=19988&release=2.7.0&revision=1.0&side=provider&timestamp=1697708310336&version=1.0, 
dubbo version: 2.7.0, current host: 10.14.166.56

```java

    @Testvoid dubboWrapperTest() throws InvocationTargetException {
	HelloService helloService = new HelloServiceImpl();
	final Wrapper wrapper = Wrapper.getWrapper(helloService.getClass());
	Object testMethodRes = wrapper.invokeMethod(helloService, "test", new Class[]{},null);
	System.out.println("test method invoke res: " + testMethodRes);
	Object sayHelloRes = wrapper.invokeMethod(helloService,"sayHello",new Class[]{String.class, String.class}, new Object[]{"参数", "大忽悠"});
	System.out.println("sayHello method invoke res: " + sayHelloRes);}
```



