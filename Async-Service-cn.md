## 导航
[[English|Async-Service]]

[[Home|Home]]

## 简介
在框架中注册的服务的方法的调用基本是基于同步调用的，也就是说调用代码和被调用的服务代码都是运行在同一个线程上，因此在被调用者代码没有返回前，调用者的代码必须等待。
在很多情况下我们希望调用者可以基于异步的方式来调用服务代码，比如调用一个非常耗时的服务，或者从远程服务器上获取数据等。

## 使用
首先定义一个普通的服务：
```java
@Service
public class RealService {

    public String getTitle(String name) {
        return "Test";
    }
}
```
这个服务非常简单，就是接受一个字符串，然后返回另一个字符串。
然后我们可以通过IAsyncService来将同步调用转换成异步调用：
```java
@Service
public class AsyncServiceCall {

    @Inject
    protected RealService _svc;

    @Inject
    protected IAsyncService _asyncSvc;

    public void callService() {
        this._asyncSvc.call(
                () -> this._svc.getTitle("abc"),
                (callId, result) -> {
                    assert "1".equals(callId);
                    assert "Test".equals(result);
                });
    }
}
```
首先注入了我们正真的服务RealService，之后我们又注入了一个IAsyncService的实例，在使用的时候我们使用IAsyncService的call方法来调用RealService，call方法有多个重载版本，我们这里使用了其中的一个版本，call方法会返回一个字符串，它就是call id，用来标识每个call，通过call id就可以在回调函数中知道结果是对应的哪个call.
call方法的第一个参数是一个Runnable接口，用于调用服务，我们这里就用它调用RealService的getTitle方法，第二个参数类型是ICallSucceed接口，当服务调用（RealService.getTitle）成功后会调用该接口来通知调用者，该函数接口有两个参数，一个是call id，另一个是调用的结果。
IAsyncService的call方法支持一个可选参数options，当前只支持一个参数TimeOut，用来指定该call的超时时间，如果没有指定则没有超时限制。该选项的类型是IntervalTime。

## 配置
| 配置路径                     | 配置类型       | 描述                              | 是否必须 | 默认值（行为） |
|:----------------------------|:-------------|:----------------------------------|-------:|-------------:|
| service.async.time-of-check | IntervalTime | 指定异步服务调用的time out检查时间间隔 | 否      | 10s          |
