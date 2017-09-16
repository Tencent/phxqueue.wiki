## 简介

PhxQueue的配置分为两类：队列配置和服务器配置。队列配置控制队列的整体参数，需要在所有服务器上部署且保证内容一致，默认实现的队列配置采用json格式。服务器配置只在相应的模块机器上部署，控制当前服务器的特殊参数。

## 队列配置

### 队列Global配置

配置文件为`etc/globalconfig.conf`。

配置项`topic_infos`为Topic对象的数组。Topic对象有以下配置项：

配置项                   | 说明
------------------------|-------------------------------
`topic_id`              | Topic的全局唯一id（不要求连续）
`topic_name`            | Topic的名称
`topic_config_path`     | 队列Topic配置的路径
`store_config_path`     | 队列Store配置的路径
`consumer_config_path`  | 队列Consumer配置的路径
`scheduler_config_path` | 队列Scheduler配置的路径
`lock_config_path`      | 队列Lock配置的路径

### 队列Topic配置

配置文件为`etc/topicconfig.conf`。

### 队列Store配置

配置文件为`etc/storeconfig.conf`。

## 队列Consumer配置

配置文件为`etc/consumerconfig.conf`。

### 队列Scheduler配置

配置文件为`etc/schedulerconfig.conf`。

### 队列Lock配置

配置文件为`etc/lockconfig.conf`

## 服务器配置

### 服务器公共配置

配置节              | 说明
-------------------|------------------
`[Server]`         | 服务器基本设置
`[Log]`            | 日志设置
`[ServerTimeout]`  | 服务器超时设置

### Store服务器配置

配置文件为`etc/store_server.0.conf`，配置中的数字替换为相应服务器节点的编号。

Store模块独有设置在`[Store]`节中。

### Consumer服务器配置

配置文件为`etc/consumer_server.0.conf`，配置中的数字替换为相应服务器节点的编号。

Consumer模块独有设置在`[Consumer]`节中。

### Scheduler服务器配置

配置文件为`etc/scheduler_server.0.conf`，配置中的数字替换为相应服务器节点的编号。

Scheduler模块独有设置在`[Scheduler]`节中。

### Lock服务器配置

配置文件为`etc/lock_server.0.conf`，配置中的数字替换为相应服务器节点的编号。

Lock模块独有设置在`[Lock]`节中。
