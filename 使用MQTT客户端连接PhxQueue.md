# 使用MQTT客户端连接PhxQueue

阅读本文前，请先确保已经完成了[PhxQueue部署MQTT支持](mqtt_broker.md)中所述的前置工作。

支持MQTT的分支：<https://github.com/Tencent/phxqueue/tree/mqtt>

## 选取客户端

根据业务所使用的语言选择标准MQTT客户端：

 开发语言    | 项目地址 
------------|---------
 Go         | https://github.com/eclipse/paho.mqtt.golang
 JavaScript | https://github.com/eclipse/paho.mqtt.javascript
 Python     | https://github.com/eclipse/paho.mqtt.python
 Java       | https://github.com/eclipse/paho.mqtt.java
 Rust       | https://github.com/eclipse/paho.mqtt.rust
 C#         | https://github.com/eclipse/paho.mqtt.m2mqtt
 C++        | https://github.com/eclipse/paho.mqtt.cpp
 C          | https://github.com/eclipse/paho.mqtt.c
 UI工具      | https://github.com/eclipse/paho.mqtt-spy

 下面以UI工具为例说明如何通过MQTT接入PhxQueue。

## 连接

下载[mqtt-spy](https://github.com/eclipse/paho.mqtt-spy/releases)到任一目录。运行两个mqtt-spy实例，一个用作发送方，一个用作接收方。

```sh
java -jar mqtt-spy-1.0.1-beta-b18-jar-with-dependencies.jar
```

运行后，软件显示主界面。

![mqtt-spy-1](img/mqtt-spy-1.png)

选择菜单`Connections` -> `Manage connections`。选中`mqtt-spy@localhost`项，点击
`Duplicate`按钮复制并重命名为`mqtt-spy-pub@localhost`，并且将`Client ID`修改为`mqtt-spy-pub`，点击`Open connection`按钮启动到PhxQueue的连接，用作发送方。以同样方法建立一个`mqtt-spy-sub@localhost`用作接收方。

![mqtt-spy-2](img/mqtt-spy-2.png)

## 订阅主题

切换到接收者`mqtt-spy-sub@localhost`窗口，点击中部的`New`按钮，输入`/test/1/`并点击`Subscribe`按钮以订阅这个主题。主题名必须为（'/' + phxqueue_topic_name + '/' + 'phxqueue_pub_id' + '/'），否则会订阅失败。

![mqtt-spy-3](img/mqtt-spy-3.png)

订阅成功后，主界面会出现`/test/1/`标签页，接收到所有属于`/test/1/`主题的消息都会显示在这个标签页下面。

![mqtt-spy-4](img/mqtt-spy-4.png)

## 发送消息

切换到发送者`mqtt-spy-pub@localhost`窗口，在`Topic`文本框输入`/test/1/`作为发送的主题，在`Data`文本框输入`test_data_1`作为发送的内容。然后点击`Publish`按钮将消息发送到PhxQueue。

![mqtt-spy-5](img/mqtt-spy-5.png)

## 接收消息

切换到接收者`mqtt-spy-sub@localhost`窗口，切换到`/test/1/`标签页，可以看到该主题接收到的PhxQueue消息和内容。

![mqtt-spy-6](img/mqtt-spy-6.png)

## 取消订阅

切换到接收者`mqtt-spy-sub@localhost`窗口，右击`/test/1/`标签页标题出现右键菜单，`Unsubscribe`可以取消订阅该主题。

## 断开连接

在窗口顶部的标签页右击，右键菜单`Disconnect`可以断开该客户端与PhxQueue的连接。
