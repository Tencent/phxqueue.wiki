阅读本文前，请先确保已经完成了[PhxQueue部署MQTT支持](PhxQueue部署MQTT支持)中所述的前置工作。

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

![mqtt-spy-1](https://user-images.githubusercontent.com/37318615/46927945-b9f8c800-d06a-11e8-8b79-bf372f0a24ed.png)

选择菜单`Connections` -> `Manage connections`。选中`mqtt-spy@localhost`项，点击
`Duplicate`按钮复制并重命名为`mqtt-spy-pub@localhost`，并且将`Client ID`修改为`mqtt-spy-pub`，点击`Open connection`按钮启动到PhxQueue的连接，用作发送方。以同样方法建立一个`mqtt-spy-sub@localhost`用作接收方。

![mqtt-spy-2](https://user-images.githubusercontent.com/37318615/46927981-df85d180-d06a-11e8-8f7d-69e556d4956e.png)

## 订阅主题

切换到接收者`mqtt-spy-sub@localhost`窗口，点击中部的`New`按钮，输入`/test/1/`并点击`Subscribe`按钮以订阅这个主题。主题名必须为（'/' + phxqueue_topic_name + '/' + 'phxqueue_pub_id' + '/'），否则会订阅失败。

![mqtt-spy-3](https://user-images.githubusercontent.com/37318615/46927992-ec0a2a00-d06a-11e8-941e-8f56f1ba58e6.png)

订阅成功后，主界面会出现`/test/1/`标签页，接收到所有属于`/test/1/`主题的消息都会显示在这个标签页下面。

![mqtt-spy-4](https://user-images.githubusercontent.com/37318615/46928003-f88e8280-d06a-11e8-86ba-1741067cefb8.png)

## 发送消息

切换到发送者`mqtt-spy-pub@localhost`窗口，在`Topic`文本框输入`/test/1/`作为发送的主题，在`Data`文本框输入`test_data_1`作为发送的内容。然后点击`Publish`按钮将消息发送到PhxQueue。

![mqtt-spy-5](https://user-images.githubusercontent.com/37318615/46928047-296eb780-d06b-11e8-977a-9190214c38e8.png)

## 接收消息

切换到接收者`mqtt-spy-sub@localhost`窗口，切换到`/test/1/`标签页，可以看到该主题接收到的PhxQueue消息和内容。

![mqtt-spy-6](https://user-images.githubusercontent.com/37318615/46928063-38556a00-d06b-11e8-8b82-6751c08c3701.png)

## 取消订阅

切换到接收者`mqtt-spy-sub@localhost`窗口，右击`/test/1/`标签页标题出现右键菜单，`Unsubscribe`可以取消订阅该主题。

## 断开连接

在窗口顶部的标签页右击，右键菜单`Disconnect`可以断开该客户端与PhxQueue的连接。
