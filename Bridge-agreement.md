## Js调用Native方法：`invokeNative(jsonParameter)` 来实现调用原生方法或组件。
**jsonParameter需要Base64编码**
```
        jsonParameter = {
            "code":10001, 
            "data":"",
            "callback":"methodName",
            "extra":"扩展字段"
        }
```

>参数说明：


        code：标明要执行的方法    (必填)
        
        data：H5传给原生的参数	
        
        callback：H5提供给原生的回调方法，有就一定会回调。
        
        extra：扩展字段
        
---

## Native调用H5方法：`callbackH5(callbackJsonParameter)`
**callbackJsonParameter需要Base64编码**

```
    callbackJsonParameter = {
            "code":10001, 
            "data":"",
            "extra":"扩展字段"
        }
```
>参数说明：

        code：标明回调的方法。	(必填)
        
        data：原生传给H5的数据	
        
        extra：扩展字段

---

## 云会议-发起宝利通会议  `code:10001`
- 请求示例：
```
    jsonParameter ={
                "code":10001,
                "data":<protocolHostStartUrl>//宝利通的启动Url
                "callback":<callbackName>
            }
            
    invokeNative(jsonParameter)
```
- 回调示例：

```
    callbackJsonParameter ={
                "code":10001,
                "data":<true/false>//调用宝利通是否成功
                "callback":<callbackName>
            }
            
    callbackName(callbackJsonParameter)
```
---
## 云会议-发起全时会议  `code:10002`

- 请求示例：
```
    jsonParameter ={
            "code":10002,
            "data":{
                "conferenceId":<conferenceId：会议Id,与服务端返回的字段同名>,
                "pcode":<pcode1\pcode2：主持人发起会议传入pcode1,参会者发起会议传入pcode2;pcode1和pcode2与服务端返回字段同名>,
                },
            "callback":<callbackName>
    };
    
    invokeNative(jsonParameter)
```
- 回调示例：
```
    callbackJsonParameter ={
        "code":10002,
        "data":{
            "success":<boolean:发起全时会议是否成功>,
            "errCode":<int:发起全时会议失败返回的错误码；发起成功不返回该字段>,
            "errorMsg":<string: 错误信息，可以用于提示用户；发起成功不返回该字段>
            },
    };
    
    callbackName(callbackJsonParameter)
```

## 扫描二维码  `code:10003`

- 请求示例：
```
    jsonParameter ={
        "code":10003,
        "callback":<callbackName>
    };
    
    invokeNative(jsonParameter)
```
- 回调示例：
```
    callbackJsonParameter ={
        "code":10003,
        "data":<二维码数据字符串>,
    };
    
    callbackName(callbackJsonParameter)
```

## 跳转到登录页  `code:10004`

- 请求示例：
```
    jsonParameter ={
        "code":10004,
        "callback":<callbackName>
    };
    
    invokeNative(jsonParameter)
```
- 回调示例：
```
    callbackJsonParameter ={
        "code":10003,
        "data":<true\false:跳转到登录页是否成功>,
    };
    
    callbackName(callbackJsonParameter)
```

## 跳转到登录页  `code:10004`

- 请求示例：
```
    jsonParameter ={
        "code":10004,
        "callback":<callbackName>
    };
    
    invokeNative(jsonParameter)
```
- 回调示例：
```
    callbackJsonParameter ={
        "code":10003,
        "data":<true\false:跳转到登录页是否成功>,
    };
    
    callbackName(callbackJsonParameter)
```


## 新打开一个原生WebView页面  `code:10005`

- 请求示例：
```
    jsonParameter ={
        "code":10005,
        "date":{
            "url":<要打开的Url>,
            "hasTopBar":<true\false:是否需要原生头部>,
            "backText":<text:返回按钮文本hasTopBar为true才有效>,
            "topTitleText":<text:标题文本:hasTopBar为true才有效>
        }
        "callback":<callbackName>
    };
    
    invokeNative(jsonParameter)
```
- 回调示例：
```
    callbackJsonParameter ={
        "code":10005,
        "data":<true\false:操作是否成功>,
    };
    
    callbackName(callbackJsonParameter)
```

## 动态隐藏&显示原生TopBar  `code:10006`

- 请求示例：
```
    jsonParameter ={
        "code":10006,
        "date":<true\false:是否显示原生TopBar>
        "callback":<callbackName>
    };
    
    invokeNative(jsonParameter)
```
- 回调示例：
```
    callbackJsonParameter ={
        "code":10006,
        "data":<true\false:操作是否成功>,
    };
    
    callbackName(callbackJsonParameter)
```

## 动态设置原生TopBar的标题文本  `code:10007`

- 请求示例：
```
    jsonParameter ={
        "code":10007,
        "date":<text:原生TopBar标题文本>
        "callback":<callbackName>
    };
    
    invokeNative(jsonParameter)
```
- 回调示例：
```
    callbackJsonParameter ={
        "code":10007,
        "data":<true\false:操作是否成功>,
    };
    
    callbackName(callbackJsonParameter)
```

## 动态设置原生TopBar的返回按钮文本  `code:10008`

- 请求示例：
```
    jsonParameter ={
        "code":10008,
        "date":<text:原生TopBar返回按钮文本>
        "callback":<callbackName>
    };
    
    invokeNative(jsonParameter)
```
- 回调示例：
```
    callbackJsonParameter ={
        "code":10008,
        "data":<true\false:操作是否成功>,
    };
    
    callbackName(callbackJsonParameter)
```

## 拨打电话  `code:10009`

- 请求示例：
```
    jsonParameter ={
        "code":10009,
        "data":<string:电话号码>
        "callback":<callbackName>
    };
    
    invokeNative(jsonParameter)
```
- 回调示例：
```
    callbackJsonParameter ={
        "code":10009,
        "data":<true\false:操作是否成功>,
    };
    
    callbackName(callbackJsonParameter)
```

## 下载文件 `code:10010` 暂时只支持下载图片

- 请求示例：
```
    jsonParameter ={
        "code":10010,
        "data":<string:需要下载的文件的URL地址>
        "callback":<callbackName>
    };
    
    invokeNative(jsonParameter)
```
- 回调示例：
```
    callbackJsonParameter ={
        "code":10010,
        "data":<boolean:操作是否成功>,
    };
    
    callbackName(callbackJsonParameter)
```

## 获取 APP 当前网络状态 `code:10011` 

- 参数说明：
```
    status = 0 当前网络状态为断网
    status = 1 当前网络状态为Wifi
    status = 2 当前网络状态为移动网络
```
- 请求示例：
```
    jsonParameter ={
        "code":10011,
        "callback":<callbackName>
    };
    
    invokeNative(jsonParameter)
```
- 回调示例：
```
    callbackJsonParameter ={
        "code":10011,
        "data":{
            "status":0
        }
    };
    
    callbackName(callbackJsonParameter)
```
