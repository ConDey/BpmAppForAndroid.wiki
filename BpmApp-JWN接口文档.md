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

### 2.设置标题栏(如果有标题栏的话)

#### 2.1 显示/隐藏标题栏
    
    bpmbridget.call("setToolbarVisible",{visiable: "yes"});

    // yes:显示  
    // no:隐藏

#### 2.2 修改标题栏背景颜色

    bpmbridget.call("setToolbarBgColor",{bgColor: "#3892FF"});

    // bgColor:颜色必须为十六进制颜色码

#### 2.3 修改标题栏背景图片

    bpmbridget.call("setToolbarBgImage",{bgImgUrl: "https://58.215.198.210:9997/bpmapp/bpm_toolbar_bg.png"});

    // bgImgUrl:图片路径必须为图片在服务器上的绝对路径，如例子所示。

#### 2.4 修改标题的UI

    bpmbridget.call("setToolbarTextView",{title: "XXXX", fontSize: "19", fontColor: "#3892FF"});

    // title:要显示的标题内容
    // fontSize:标题的字体大小  
    // fontColor:标题的字体颜色(十六进制颜色码)

### 3.新建带JSWebView的原生页面

    bpmbridget.call("newNativeViewWithJs",{url: "https://58.215.198.210:9997/bpmapp/newjswebview.html", title: "hello"});

    // url:html页面在服务器上的绝对路径
    // title:设置的页面标题



    


    


