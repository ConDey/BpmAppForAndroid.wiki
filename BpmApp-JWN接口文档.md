# 开始使用BpmApp JWN

首先，在使用JWN接口之前，你必须获取JWN接口对象，新版本的JWN已经自动为网页获取了JS对象。

    var bpmbridget; // 我们可以直接使用bpmbridget来调用接口
比如关闭当前的页面：

    bpmbridget.call("close");

## 关于数据传输的协议
JWN接口采用标准的JSON格式作为输入/输出协议。

### 输入标准格式
比如设置标题栏显示/隐藏的Json输入如下所示：

    {visible: true/fasle}

### 输出标准格式
输出的标准格式通常带有下面两个参数：success和errorMsg,当success为false时，我们通常代码系统上的失败，errorMsg则输出错误详细信息。

    {success: true, errorMsg: ""}

# BpmApp JWN接口列表

### 1.关闭当前窗体

    bpmbridget.call("close");

### 2.设置标题栏

#### 2.1 显示/隐藏标题栏
    
    bpmbridget.call("setTitlebarVisible", 
                    {visible: true/fasle}, // true代表显示 false代表隐藏
                    function(result){ alert(result); }  // 这里返回处理结果
                   ); 

#### 2.2 修改标题栏背景颜色

     bpmbridget.call("setTitlebarBgColor",
                     {bgColor: "#3892FF"}, // bgColor:颜色必须为十六进制颜色码
                     function(result){ alert(result); }
                    );

#### 2.3 修改标题栏背景图片

    bpmbridget.call("setTitlebarBgImage",{bgImgUrl: "https://<IP地址/域名>/bpmapp/bpm_toolbar_bg.png"});

    // bgImgUrl:图片路径必须为图片在服务器上的绝对路径，如例子所示。

#### 2.4 修改标题的UI

    bpmbridget.call("setTitlebarTextView",{title: "XXXX", fontSize: "19", fontColor: "#3892FF"});

    // title:要显示的标题内容
    // fontSize:标题的字体大小  
    // fontColor:标题的字体颜色(十六进制颜色码)

#### 2.5 设置标题栏右边按钮
    
     bpmbridget.call("setTitlebarRightBtn", {"url": "https://<IP地址/域名>/bpmapp/bpm_toolbar_bg.png", "callback": "rightBtnCallback"});

    // url:图片的url地址
    // callback:js中回调方法的函数名称
    
    例：// 回调函数
        function rightBtnCallback(result) {
            alert("view is clicked!");
        }

    result为json格式 {success: "true", errorMsg: ""}


### 3.窗口

#### 3.1 新建窗口

    bpmbridget.call("openWindow",{url: "https://<IP地址/域名>/bpmapp/newjswebview.html", title: "hello"});

    // url:html页面在服务器上的绝对路径
    // title:设置的页面标题

#### 3.2 新建窗口并结束当前窗口

    bpmbridget.call("skipWindow",{url: "https://<IP地址/域名>/bpmapp/newjswebview.html", title: "hello"});

    // url:html页面在服务器上的绝对路径
    // title:设置的页面标题

### 4.文件的上传与下载

#### 4.1 文件上传

    bpmbridget.call("uploadFile",{filePath: "xxxx"});

    // filePath:文件在手机中的存储地址。例：(以安卓手机为例) /storage/emulated/0/1.pdf

#### 4.2 文件下载

    bpmbridget.call("downloadFile",{attachmentId: "402836585d4e8b78015d545xxxx2000b", attachmentName: "3.png"});

    // attachmentId:文件在服务器端的ID
    // attachmentName:自定义文件在本地保存的文件名

### 5.当前用户信息

#### 5.1 当前登录用户

    bpmbridget.call("getUser",{callback: "getUserCallback"});
     
    // callback:js中回调方法的函数名称
    
    例：// 回调函数
        function getUserCallback(result) {
            alert(result);
        }

    result为json格式 {success: "true", 
                     errorMsg: "", 
                     datas: "{
                          "departmentName": "软件研发部",
                          "email": "123@qq.com",
                          "fullName": "管理员",
                          "mobile": "180****3967",
                          "password": "1****1",
                          "position": "",
                          "username": "admin",   
                              }"}

#### 5.1 获取Token

    bpmbridget.call("getToken", {callback: "getTokenCallback"});
     
    // callback:js中回调方法的函数名称
    
    例：// 回调函数
        function getTokenCallback(result) {
            alert(result)
        }

    result为json格式 {success: "true", errorMsg: "", token: "697***e2"}
    


    


