# 框架设计
## 客户端
使用RoboGuice的框架，使用Dependency Injection作为客户端的框架基础。
DI可以减少代码的耦合度，模块化开发我们的程序。
每个具体的业务可以分为**_接口_**和**_服务_**两部分。
接口只暴露要提供的服务种类，具体的业务由服务实现。
因此，代码结构形如：
![代码包结构](https://raw.github.com/mingzhou/LogisticsPlatform/master/Wiki/packages.png)
接口名字统一以Ixxx开头，对应的服务放在internal下面。

### 实例
### 接口
## 服务器
## 服务实现