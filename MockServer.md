# MockServer
当系统对接了很多外部第三方系统，那么系统的测试环境候就需要mock掉这些外部调用，所以出现了MockServer以及类似的系统。

## MockServer 详细介绍
### 一些地址:
* git地址：https://github.com/jamesdbloom/mockserver
* 使用文档详细地址：http://www.mock-server.com/

### 个人感受：
* 选择理由：目前有类似功能的软件有不少，例如wiremock、Moco 都比较轻量级，从介绍看使用起来也比较简单。选择MockServer的原因：因为目前系统有一个功能是调用第三方的rest接口后需要第三方回调我们的一个接口。对于回调这种功能wiremock、Moco都无法实现，而MockServer提供了回调接口来让外部编程实现回调逻辑，因此选择了MockServer。 不过顺便吐槽一下，MockServer 使用起来确实有点别扭，有些重量级，要编写的代码太多，不过也能实现很多复杂的逻辑。
* MockServer的使用过程（实在想不出来该怎么说）:原本以为，只要启动了MockServer端，在服务器端进行些配置就可以达到Mock rest调用的效果,结果发现我TooYoung了；Mock Server Client才是真正整个mock过程的关键点。在mock调用之前，要先创建Expectations（调用返回期望），而创建这个期望要通过Mock Server Client 来编程实现（这个就是恶心的地方之一，不像wiremock、Moco 配置下就行，还要写代码），几种客户端的实现方式，文档中有，这里不再赘述。通过编写好客户端代码，运行后（即把期望结果发送给MockServer）,然后通过rest 请求MockServer就会得到你想要的结果。
### 注意：
1. MockServer启动的时候，使用的Mock 端口千万不要被其他进程占用，否则你会怎么试验都不成功（主要是MockServer启动不报错）；
2. 通过MockServer client发给MockServer的Expectations 是内存话的，并不会持久存储，所以MockServer重启后Expectations 就失效了（真不知道为什么这么设计，强烈吐槽下）
3. callback的使用，如果你使用的是jar启动的MockServer，那么callback命令大概长这样：其中你的callback类要在your-callback.jar中，否则ClassNotFountException
```
java -Dfile.encoding=UTF-8 -cp mockserver-netty-3.10.1-jar-with-pendencies.jar:your-callback.jar org.mockserver.cli.Main -serverPort 1081 -proxyPort 1090
```
### 疑惑：
1. MockServer怎么支持HTTPS还不清楚
2. MockServer怎么支持多端口还不清楚
3. 怎么让MockServer针对相同的调用返回不同的结果还不清楚
4. MockServer Proxy的作用到底是什么，还不清楚

* 以上是这两天研究的结果，有因为英文水平不好，所以看使用文档比较费力，文档还没有看完，如果有什么不对，请及时指正。


## 类似产品
（因为除MockServer外的其他产品本人未曾使用，所以不便评价，以下摘自http://qa.blog.163.com/blog/static/190147002201561114759204/）
* wiremock 轻量级mock 框架
* Betamax：得配合Junit使用，注解的风格，无standalone版本无爱，页面太花哨看了一会就关了
* REST-driver：主要用来测试restful 客户端和服务，所以分为client-driver，server-driver，主要用于单测，其中server-driver封装了restful的请求和响应，拿来做接口测试的请求发送工具也很适合
* Moco：一个可以轻松搭建测试服务器的框架/工具/程序库，支持socket，国人写的，语法和命令都很简洁