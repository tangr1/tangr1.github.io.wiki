## 可能的后端服务类型

* 一整套快速上线的解决方案和模板代码，如包含API、数据库、缓存等后端组件的一个打包实现，只需增加自己的业务逻辑
* 易重用、易扩展、侵入性低的通用功能服务解决方案和实现代码，如通用的RPC中间件、账户体系、服务治理体系等
* 技术重难点的专用解决方案和示例代码，如微信登录流程、阿里云安全Token如何使用等

## 通用架构要点

### 语言选型

* [Java](https://github.com/ctofunds/ctofunds/wiki/Java%E8%A6%81%E7%82%B9)
* Go
* Python/Ruby
* Node
* PHP

需结合以下因素考虑

- [x] 团队技术能力
- [x] 上线时间、部署迭代的需求
- [x] 业界的成熟度，和潜在依赖的库、框架、SDK的成熟度
- [x] 技术理念和企业价值观契合度

### 架构模式

* 分层
* 事件驱动
* 微内核（插件式）
* MVC
* REST
* SOA
* 单一型与微服务

在企业的不同阶段采用的架构模式不一定相同，例如在初创阶段为了快速上线，可以考虑较传统和简单的单一分层架构，统一语言和框架。具体考察的因素有：

- [x] 敏捷性，是否能对变化做出快速迭代
- [x] 易于开发程度
- [x] 易于部署程度
- [x] 易于测试程度
- [x] 性能和可伸缩性

### 外部API定义

考虑到

- [x] 和业界标准看齐
- [x] 支撑不同类型客户端：Web端、IOS端、移动端
- [x] 未来潜在的开放性需求

推荐选择流行的REST API规范，两个要点是：

1. 尽量遵循REST语义标准，目前国内较多的REST API比较随意，不利于URI的可读性和自描述性、API的扩展
1. 选择采用规范的、可编程的、可生成代码的工具来描述API，如Swagger

### 内部通信机制和API

* RPC：优点在于调用方式和本地类方法调用无区别，需要框架支持去解决远程服务发现，编解码和通信问题
    * [Alibaba Dubbo](http://dubbo.io)
    * [Facebook Thrift](http://thrift.apache.org)
    * [Twitter Finagle](https://twitter.github.io/finagle)
* Message Bus：性能最好，但开发难度较高
    * [RabbitMQ](http://www.rabbitmq.com)
    * [Kafka](http://kafka.apache.org)
    * [ActiveMQ](http://activemq.apache.org)
* 纯REST：自由度最大，也最具有开放型，某些RPC框架也支持REST
    * [Netflix OSS](http://netflix.github.io)

### 大规模

* 性能优化
* 高并发与可伸缩性
* 高可用性与故障转移
* 柔性可用与断路器

## 具体语言要点

* [Java](https://github.com/ctofunds/ctofunds/wiki/Java%E8%A6%81%E7%82%B9)
* Python
* Go
* Node
* Ruby

## 上云经验

### 云服务器

### SQL数据库

### NoSQL数据库

### 对象存储

[云存储（对象存储）性价比小谈](http://www.china-cloud.com/yunjishu/IAAS/cunchu/20151226_47711.html)

### 通知推送

| 推送服务 | 成熟度 | 是否有后端Java SDK  | 是否有Demo APP | 是否免费 |
| --- | --- | --- | --- | --- |
| [百度Push](http://push.baidu.com) | 2012年推出，成熟 | 是 | 是 | 是 |
| [腾讯信鸽](http://www.qcloud.com/product/XGPush.html) | 2014年推出，较成熟 | 否 | 否 | 是 |
| [阿里移动推送](http://www.aliyun.com/product/cps/?spm=5176.2097552.3.55.EsvTJb) | 2015年12月公测 | 否 | 否 | 是，但需要公测资格 |

### 验证码

* [腾讯云验证码服务](http://www.qcloud.com/wiki/%E9%AA%8C%E8%AF%81%E7%A0%81%E5%BF%AB%E9%80%9F%E6%8E%A5%E5%85%A5)