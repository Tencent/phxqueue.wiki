## 简介

PhxQueue的配置分为两类：队列配置和服务器配置。队列配置控制队列的整体参数，需要在所有服务器上部署且保证内容一致，默认实现的队列配置采用json格式。服务器配置只在相应的模块机器上部署，控制当前服务器的特殊参数。

## 队列配置

### 队列Global配置

配置文件为`etc/globalconfig.conf`

### 队列Topic配置

配置文件为`etc/topicconfig.conf`

### 队列Store配置

配置文件为`etc/storeconfig.conf`

## 队列Consumer配置

配置文件为`etc/consumerconfig.conf`

### 队列Scheduler配置

配置文件为`etc/schedulerconfig.conf`

### 队列Lock配置

配置文件为`etc/lockconfig.conf`

## 服务器配置

### 服务器公共配置

配置节              | 说明
--------------------------------------
`[Server]`         | 服务器基本设置
`[Log]`            | 日志设置
`[ServerTimeout]`  | 服务器超时设置

### Store服务器配置

配置文件为`etc/store_server.0.conf`，配置中的数字替换为相应服务器节点的编号。

### Consumer服务器配置

配置文件为`etc/consumer_server.0.conf`，配置中的数字替换为相应服务器节点的编号。

### Scheduler服务器配置

配置文件为`etc/scheduler_server.0.conf`，配置中的数字替换为相应服务器节点的编号。

### Lock服务器配置

配置文件为`etc/lock_server.0.conf`，配置中的数字替换为相应服务器节点的编号。
