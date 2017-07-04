# 开始使用BpmApp JWN

首先，在使用JWN接口之前，你必须获取JWN接口对象，获取方法如下所示：

    var bpmbridget = getJsBridge();
以后我们就通过bpmbridget对象来调用JWN接口。

## 关于数据传输的协议
数据传输我们采用json的方式进行交互，比如设置标题传入的参数是

    {title: "XXXX"}
XXXX代表标题的参数。


# BpmApp JWN接口列表

### 1.关闭当前窗口

    bpmbridget.call("close");

### 2.设置标题(如果有标题栏的话)
    
    bpmbridget.call("setTitle",{title: "XXXX"});
    


