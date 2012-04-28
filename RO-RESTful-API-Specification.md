RO/OO RESTful API Specification
============================

前言
----

>在我看来所有的都是，资源(Resource)和操作(operation, behavior)的对外呈现。
从我们开发初始，厌倦了一行行的机器指令，于是出现汇编助记符，
厌倦了为了实现同一功能反复输入相同代码块，于是出现了函数，为了更简单的使用，接着出现了模块。
厌倦了类似的数据序列不停的反复，于是发展出Struc结构类型，
然后为了聚合函数和数据，发展出Class. 再以后，客户和服务分离(CS, CBS, CBMS)，界面和操作分离(MVC)，而这一切的根本之根本都是为了复用。
从项目内的复用，到跨项目的复用，从语言内的复用到跨语言的复用。
为了更好的复用功能。跨项目，跨语言，跨系统，跨框架：
函数，模块，类，名称空间
RPC, 服务，SOA 服务, RESTful API 服务
以RESTful API的形式(Style)有选择的为第三方提供（暴露）功能接口。

[REST(Representational State Transfer)][REST] is a style of software architecture for distributed systems such as the World Wide Web. 

REST 实际上只是一种软件架构风格，各个架构师个人风格不同，决定了其具体实现的规范也有所不同，不过，凡是 REST 风格的API设计都必须满足如下
的约束：


### [REST Constraints][REST#Constraints]
------------------------------------

摘自[Wikipedia](http://en.wikipedia.org):

The REST architectural style describes the following six constraints applied to the architecture, while leaving the implementation of the individual components free to design:

* [Client–server](http://en.wikipedia.org/wiki/Client%E2%80%93server)

    > A uniform interface separates clients from servers. This separation of concerns means that, for example, clients are not concerned with data storage, which remains internal to each server, so that the portability of client code is improved. Servers are not concerned with the user interface or user state, so that servers can be simpler and more scalable. Servers and clients may also be replaced and developed independently, as long as the interface between them is not altered.

* [Stateless](http://en.wikipedia.org/wiki/Stateless_server)

    > The client–server communication is further constrained by no client context being stored on the server between requests. Each request from any client contains all of the information necessary to service the request, and any session state is held in the client. The server can be stateful; this constraint merely requires that server-side state be addressable by URL as a resource. This not only makes servers more visible for monitoring, but also makes them more reliable in the face of partial network failures as well as further enhancing their scalability.

* [Cacheable](http://en.wikipedia.org/wiki/Web_cache)

    > As on the World Wide Web, clients can cache responses. Responses must therefore, implicitly or explicitly, define themselves as cacheable, or not, to prevent clients reusing stale or inappropriate data in response to further requests. Well-managed caching partially or completely eliminates some client–server interactions, further improving scalability and performance.

* [Layered system](http://en.wikipedia.org/wiki/Layered_system)

    > A client cannot ordinarily tell whether it is connected directly to the end server, or to an intermediary along the way. Intermediary servers may improve system scalability by enabling load-balancing and by providing shared caches. They may also enforce security policies.

* [Code on demand (optional)](http://en.wikipedia.org/wiki/Client-side_scripting)

    > Servers are able temporarily to extend or customize the functionality of a client by the transfer of executable code. Examples of this may include compiled components such as Java applets and client-side scripts such as JavaScript.

* [Uniform interface](http://en.wikipedia.org/wiki/Representational_state_transfer#Guiding_principles_of_a_REST_interface)

    > The uniform interface between clients and servers, discussed below, simplifies and decouples the architecture, which enables each part to evolve independently. The four guiding principles of this interface are detailed below.

    * Identification of resources

        > Individual resources are identified in requests, for example using URIs in web-based REST systems. The resources themselves are conceptually separate from the representations that are returned to the client. For example, the server does not send its database, but rather, perhaps, some HTML, XML or JSON that represents some database records expressed, for instance, in Finnish and encoded in UTF-8, depending on the details of the request and the server implementation.

    * Manipulation of resources through these representations

        > When a client holds a representation of a resource, including any metadata attached, it has enough information to modify or delete the resource on the server, provided it has permission to do so.

    * Self-descriptive messages

        > Each message includes enough information to describe how to process the message. For example, which parser to invoke may be specified by an [Internet media type][IMediaType] (previously known as a [MIME] type). Responses also explicitly indicate their cacheability

    * [Hypermedia as the engine of application state](http://en.wikipedia.org/wiki/HATEOAS)

        > Clients make state transitions only through actions that are dynamically identified within hypermedia by the server (e.g. by hyperlinks within hypertext). Except for simple fixed entry points to the application, a client does not assume that any particular actions will be available for any particular resources beyond those described in representations previously received from the server.

The only optional constraint of REST architecture is code on demand. If a service violates any other constraint, it cannot strictly be considered RESTful.
Complying with these constraints, and thus conforming to the REST architectural style, will enable any kind of distributed hypermedia system to have desirable emergent properties, such as performance, scalability, simplicity, modifiability, visibility, portability and reliability.


REST的优缺点，请自行参阅参考资料。

下面是我的RO/OO RESTful API 规范。

Overview
--------

Resource(Object) Oriented RESTful API 规范是基于[HTTP][HTTP11]/[SPOY][SPDY] 协议之上的一种RESTful风格形式的API调用规范。
本 RO/OO RESTful API 将围绕资源(Resource)以及资源上的操作(Operation)进行组织。

数据字符集编码建议统一采用[UTF-8][UTF8]字符集。

### Goals

本规范的主要目标是在如下方面定义 RO RESTful API 协议：

* 描述API调用和返回结果
* 使用[HTTP 1.1][HTTP11]以及可选的新增[HTTP PATCH方法][HTTP_PATCH]协议传输请求和响应数据
* 使用[JSON]作为消息数据的主要格式
* 增强对[Web高速缓存][Web_cache]（如：CDN 等）的兼容性，最大限度利用HTTP的现有资源
* 尽量符合 [W3C 存取控制标准（The W3C Access Control）][W3C_AC]：跨域安全检测请求规范
* 协议的错误状态代码定义
* 定义API服务描述的简单规范

### Non-Goals

以下的方面将在其它专有规范中阐述，不在本规范约定范围之内，包括：

* 安全策略
  * [OAuth开放认证][OAuth]
* 服务的相互关联策略
* 可靠性策略
* 会话管理
* 状态管理

### 阅读对象

* 需要开发RO RESTful API 服务端SDK的资深开发人员
* 需要开发客户端调用RO RESTful API SDK的资深开发人员

### 阅读背景

首先您该对如下内容有所了解（必须）

* [HTTP 1.1 协议标准规范][HTTP11]
* [JSON 协议标准规范][JSON]
* 【服务端开发】[Web 高速缓存][Web_cache]

如果你希望支持RSS,Atom等其它数据格式（可选）：

* [Atom 协议标准规范][Atom]
* [RSS 协议标准规范][RSS]

### Terminology

* 客户(Client)

    >API的调用方

* 服务器(Server)

    >实现 API服务的一个服务器软件，内部可以宿主一个或多组API服务或者是API服务的代理网关或传输者。

* 服务(Service)

    >提供一个或多个 API的提供者。

* 资源(Resource)

    >提供给用户使用的遵循全球统一资源标识规范的项，如数据(Data API)资源，远程方法(Service API)，服务(Service)资源等。

* Resource API

    >已命名的在服务中的一个数据资源，一般我们可以对数据资源进行CRUD(Create, Read, Update, Delete)操作。
    我们用一个英文名词来命名Resource API，如，相片我们命名为Photo。

* Operation API

    >已命名的在服务中的一个API远程操作调用，我们用一个英文动词来命名Operation API，通常一个操作附属于某个资源。
    如，登录API我们命名为Login。本文中术语Proceudre，Method，Operation API都是同一个意思。


* 过程(Procedure)

    >参见 Operation API.

* 方法(Method)

    >参见 Operation API.

* 调用(Call)

    > 在服务商的一次过程调用将导致在客户和服务器之间发生一次连续的请求-响应处理.

* 请求(Request)

    >客户端请求消息发送API的调用参数。

* 响应(Response)

    >服务器响应消息返回调用结果，无论成果或失败的结果。

* 错误(Error)

    >失败调用的应答。

* 通知(Notification)

    >一种单向(发完就不管)的调用，没有任何结果（结果为null），如果有错误会返回错误。

* 短连

    >当客户需要调用服务的时候，方与服务相连，调用完毕后立即断开连接。每次连接只执行一个API。
    连接时间较短。短连又可分为强制短连和非强制短连。强制短连为服务器强制，在完成任务后服务器
    主动断开与客户的连接。非强制短连为客户端在完成任务后自觉的断开与服务器的连接，文中短连如
    无特殊说明均为非强制短连。

* 长连

    >客户登录上服务后，一直与服务连接，直到客户注销。每次连接执行若干API，空闲也不会断开，直
    到客户自己注销，连接时间较长。

* 会话(Session)

    >在一段时间内客户服务器双方保持状态，完成一系列动作/消息的过程。

* 独立服务

    >可以独立运行的服务。

* 子服务

    >服务器上可以由若干服务组成，这些服务为该服务器上的子服务。

* 主服务(Main Service)

    >又称为默认服务(Default Service)，服务器上可以由若干服务组成，其中的默认服务为主服务。主服务
    在服务器中的名称为“default”，在该服务器上调用主服务可以省略前缀“default.”。同一服务器上有且
    只能有一个主服务。

* 依赖子服务

    >必须依赖于某个独立服务，不能单独运行，不能作为默认服务。

#### HTTP 协议里的术语

* HTTP 方法(HTTP Method)

    >客户端发出HTTP请求的方式，用来表示希望服务器如何处理请求的方式，有的地方又称为HTTP 动词（HTTP verb）
    或HTTP 动作(HTTP action)。本文涉及的HTTP 方法有 HEAD, GET，PUT，POST，DELETE, [PATCH][HTTP_PATCH].

* 路径(Path)

    >路径是URL中主机名(host name)后面的部分，如： "http://my.com/index.htm"，路径则是“/index.htm”.

* 请求报头(Request headers)

    >它们是一组关键字-值对（key-value pairs），起到metadata的作用，标识请求方要告诉服务器的一系列信息，
    HTTP标准请求报头大概有8个，应用程序也可以定义自己的报头。

* 实体正文(entity-body)

    >也称作文档(document)或表示(Representation)，一般来说，HTTP HEAD请求的实体正文(entity-body)为空，
    完成请求的信息全部在路径和请求报头中。

* HTTP响应 (HTTP response)

    >HTTP 响应可分为三个部分：响应代码；响应报头，和实体正文。

* HTTP 响应代码(HTTP response code)

    >是用来告诉客户端应该如何处理响应的数字代码，以及 HTTP 请求是成功还是失败。如：“HTTP/1.1 200 OK”

* 响应报头(Response headers)

    >大致与请求报头一样，不过这是服务器告诉客户端的关于实体正文的一系列信息。

Resouce
-------



[REST]:http://en.wikipedia.org/wiki/Representational_state_transfer
[MIME]:http://en.wikipedia.org/wiki/MIME
[IMediaType]:http://en.wikipedia.org/wiki/Internet_media_type
[HyperREST]:http://roy.gbiv.com/untangled/2008/rest-apis-must-be-hypertext-driven
[UTF8]:http://en.wikipedia.org/wiki/UTF-8
[Web_cache]:http://en.wikipedia.org/wiki/Web_cache
[JSON]:http://www.json.org/
[W3C_AC]:http://www.w3.org/TR/access-control/
[OAuth]:http://oauth.net/
[HTTP11]:http://www.w3.org/Protocols/rfc2616/rfc2616.html
[HTTP_PATCH]:http://tools.ietf.org/html/rfc5789
[Atom]:http://bitworking.org/projects/atom/draft-ietf-atompub-protocol-04.html
[RSS]:http://en.wikipedia.org/wiki/RSS_(file_format)
[SPDY]:http://en.wikipedia.org/wiki/SPDY
