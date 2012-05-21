Author: Riceball LEE
Version: 0.9

RO/OO RESTful API Specification
===============================

前言
----

>在我看来所有的都是资源(Resource)和操作(operation, behavior)的对外呈现。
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
---------------------------------------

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

## Terminology

* 客户(Client)

    >API的调用方

* 服务器(Server)

    >实现 API服务的一个服务器软件，内部可以宿主一个或多组API服务或者是API服务的代理网关或传输者。

* 服务(Service)

    >提供一个或多个 API的提供者。

* API

    >提供给客户调用的遵循全球统一资源标识规范的项，如数据(Resource API)，远程方法(Operation API)等。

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

### HTTP 协议里的术语

* HTTP 方法(HTTP Method)

    >客户端发出HTTP请求的方式，用来表示希望服务器如何处理请求的方式，有的地方又称为HTTP 动词（HTTP verb）
    或HTTP 动作(HTTP action)。本文涉及的HTTP 方法有 HEAD, GET，PUT，POST，DELETE, [PATCH][HTTP_PATCH].

* 路径(Path)

    >路径是URL中主机名(host name)后面的部分，如： "http://my.com/index.htm"，路径则是“/index.htm”.

* 请求报头(Request headers)

    >它们是一组关键字-值对（key-value pairs），起到metadata的作用，标识请求方要告诉服务器的一系列信息，
    HTTP标准请求报头大概有8个，应用程序也可以定义自己的报头。

* 实体正文(entity-body)

    >也称作文档(document)或表示(Representation)，一般来说，HTTP HEAD/GET请求(Request)的实体正文(entity-body)为空，
    完成请求的信息全部在路径和请求报头中。

* HTTP响应 (HTTP response)

    >HTTP 响应可分为三个部分：响应代码；响应报头，和实体正文。

* HTTP 响应代码(HTTP response code)

    >是用来告诉客户端应该如何处理响应的数字代码，以及 HTTP 请求是成功还是失败。如：“HTTP/1.1 200 OK”

* 响应报头(Response headers)

    >大致与请求报头一样，不过这是服务器告诉客户端的关于实体正文的一系列信息。

## 类型系统

本 API 类型系统为[JSON][JSON] 类型系统，用于指明API调用中的值。JSON包括四种基本类型：数值(number)，字符串(string)，布尔型(boolean)，和空(null)；两种结构类型：对象(object)和数组(array)。 

* 值(Value)

    >可以是字符串（string）、数值(number)、布尔值、 空值(null)、对象（object）或者
    数组（array）。这些结构可以嵌套。 

* 字符串（string）

    > 是由双引号包围的任意数量Unicode字符的集合，使用反斜线转义。一个字符（character）
    即一个单独的字符串（character string）。 字符串（string）与C或者Java的字符串非常相似。 

* 数值（number)

    > 包括整数或小数，是由数字字符等构成。也与C或者Java的数值非常相似，不过未曾使用的八进制
    与十六进制格式。如：1323, -34.45, +1.24E9

* 布尔类型（boolean）

    > 由 true, false 真假两个标识构成。 

* 空（null）

    > 就是 null. 表示该值为空，什么都没有。 

* 数组(Array)

    > 是值（value）的有序列表。一个数组以"[”（左中括号）开始，“]”（右中括号）结束。值之间使
    用“,”（逗号）分隔。 

* 对象(Object)

    > 对象是一个无序的“'''名称/值'''对”集合。一个对象以“{”（左括号）开始，“}”（右括号）结束。
    每个“名称”后跟一个“:”（冒号）；“'''名称/值'''对”之间使用“,”（逗号）分隔。


## Http 报头(Header) 

本章描述的是RO RESTful API规范对Http 报头(Header)的需求和扩展。

RO RESTful API 使用了如下的Http 报头(Header) 字段，并对报头(Header)
字段做了扩展，以满足本规范的需要。对于我们扩展的非标准的HTTP 
报头(Header)字段前面用“【扩展】”标识。如果字段仅当在某些方式才为必须，
那么字段说明的最后我们会有“(仅当为XXX的时候)”类似的言语特此说明。 

### 请求方报头(Request Header)

本章描述请求方(Request)需要设置的Http Header 字段。
请求方必须设置如下的Http Header 字段： 

* User-Agent 字段**必须设置**

    >该用户代理字段用于标示调用方。

* Content-Type 字段**必须设置**

    >内容类型字段用以描述请求方自己的数据格式，数据字符集。mmo r默认字符集总是UTF-8.
    如："Content-Type: application/json; charset=utf-8" . 

* Content-Length

    >请求方发送的数据大小。必须参照[HTTP 信息长度规范][HTTP-Length]
    正确设置(仅当请求为HTTP POST的时候). 

* Accept-Charset

    >请求方要求(接受)返回的内容的字符集编码，建议统一默认为UTF8。

* Accept 字段**必须设置**

    >请求方要求(接受)返回的内容格式以及API版本设置，建议对于Operation API 统一返回数据格式为"application/json"，
    对于Resouce API则可以根据具体情况支持不同的数据格式，如："application/json", "application/atom","application/rss"等等，
    默认支持[JSON][JSON]格式，而某个Resouce API具体还支持哪些格式，需要查阅相应的 API 手册。 version参数为我们的**扩展参数**
    仅当在不使用URI Versioning规划的时候有效，表示希望调用的API版本号，如果没有指定则为当前版本。如：
    Accept: application/xml;version=1.1

* 【扩展】Protocol-Version 字段**必须设置**

    >用来告诉服务器客户端使用的是哪一个协议规范版本。 

* 【扩展】API_Key 字段

    >对于需要限制访问权限的API需要客户提供一个授权API_Key（仅当访问受限API服务的时候必须）,对于公开开放的无权限要求的则不需要。 

* Date 字段 **必须设置**

    >用于指明客户端访问时间，对于需要限制访问权限的API需要客户提供该信息,API服务端允许客户端请求时间误差为10分钟。（仅当访问受限API服务的时候必须）,对于公开开放的无权限要求的则不需要。该访问时间的日期格式为[HTTP-Date][HTTP-Date]：所有的[HTTP-Date][HTTP-Date]时间都是格林威治(GMT)标准时间， 可以使用三种时间格式：rfc1123-date, rfc850-date 和 asctime-date.

    如："Fri, 22 May 2008 18:20:12 GMT",表示格林威治(GMT)时间为2008年5月22号礼拜5，18点20分12秒。 


* Content-MD5 字段 可选

    >Content-MD5头字段在HTTP协议标准中该字段用于计算EntityBody的MD5值，
    HTTP Get方法请求方的Body为空，只有URI，这里将其改为计算URL参数的MD5检验和。是对请求信息的MD5校验和，
    对于HTTP Get方式的URL参数生成方式如下：根据参数名称将你的所有请求参数按照字母先后顺序排序，然后去掉"=&"后
    进行MD5散列求值。
    如将param1=1,param2=2,param3=3 排序，参数名和参数值链接后。例如计算此字符串param11param22param33的md5()值，
    将此值以[RFC 1864 Content-MD5 Header Field](http://www.ietf.org/rfc/rfc1864.txt)文中约定的Base64的字符串格
    式输出，对于POST方式只需要简单的对发送的正文(Body)进行散列即可。如 
    Content-MD5: Q2hlY2sgSW50ZWdyaXR5IQ== 

* 【扩展】 Session 字段 可选

    >会话Id字段，用于失去连接后，告诉服务器上次的会话Id，如果服务器依然保持有客户端上一次断线前的会话，
    那么该会话就会继续，否者服务器将返回一个完全不同的会话Id。有的方案也会用Cookie来保持该数据。

### 响应方报头(Response Header)

本节描述响应方(Response)需要设置的Http Header 字段。服务器作为响应方必须要设置的 Http Header 字段如下： 

* Content-Type 字段**必须设置**

    >返回内容格式类型、字符集和版本号(如果需要)，内容格式一般总是[JSON][JSON]，具体返回什么格式，
    需要视请求方发送的Accept Header 字段的内容类型来定；类型数据字符集默认总是返回UTF-8。
    版本号仅当调用方使用非URI Versioning方式发起非当前版本请求的时候返回。 

* Cache-Control 字段 **必须设置**

    >缓存控制，告诉客户该应答是否可被缓存，以及缓存时间（max-age单位为秒），如：
    Cache-Control: no-store


* ETag 字段 大多数情况下**必须设置**

    >HTTP 协议规格说明定义ETag为“被请求变量的实体值”，或者说是与某个Web资源关联的记号（token）。
    服务器单独负责判断记号是什么及其含义，并在HTTP响应头中将其传送到客户端，以下是服务器端返回的格式：

    ETag: "50b1c1d4f775c61:df3"

    客户端的查询更新格式是这样的:
    If-None-Match: W/"50b1c1d4f775c61:df3" 　　如果ETag没改变，则返回状态304（Not Changed.）状态码，内容为空。（参见: HTTP 协议14.19节）
    
    用来指定返回资源版本的唯一标识（仅当请求为可缓存 API的时候） 

* Last-Modified 字段 （仅当请求为Resouce API的时候**必须设置**）

    >用来指示此资源在服务期端最后被修改的时间，其时间格式为[HTTP-Date]格式, 所有的时间都是格林威治(GMT)标准时间，
    如："Last-Modified: Fri, 22 May 2008 18:20:12 GMT" 

* Content-Length 

    >必须参照[HTTP规范][HTTP-Length]正确设置.

* 其它 HTTP协议规定的必须返回的 Http Header 字段.

* 【扩展】Protocol-Version 字段必须设置，

    >用来告诉客户端，服务器使用的是哪一个协议规范版本。

可选的设置字段如下： 

* 【扩展】 Session 字段

    >当前会话Id字段，如果服务器支持会话，才会设置。用于客户端失去连接后，服务器在一定时间内依然能保持客户端的会话信息。

## Versioning

调用指定版本的API, 这里的版本有两类，一是协议的版本，协议版本很少变动,只存在于HTTP报头；二是API的版本，这个存在于HTTP报头或者URI中。

### 协议版本

当协议规范本身发生变化后该版本号才有所变化。

在请求方报头中设置Protocol-Version字段,用来告诉服务器客户端使用的是哪一个协议规范版本。

### API 版本

API的版本分为当前版本和历史版本，调用老的历史版本的API必须加上版本号，可以在http报头或者URI中添加.

在HTTP 报头中的 Accept 字段上设置版本号：

    Accept: application/json;version=1.1

或者在URI上设置版本号:

    http://api.example.com/v1.1/customer

调用当前版本:

    http://api.example.com/customer

In adition, API clients that still try to point to the old API should be informed to use the latest previous API version, if the API version they're using is obsolete or not supported anymore. So accessing any of the obsolete URIs should return any of the 30x HTTP status codes that indicate redirection that are used in conjunction with Location HTTP header that redirects to the appropriate version of resource URI which remain to be this one:

* [301 Moved permanently](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.3.2) indicating that the resource with a requested URI is moved permanently to another URI (which should be a resource instance permalink that does not contain API version info). This status code can be used to indicate an obsolete/unsupported API version, informing API client that a versioned resource URI been replaced by a resource permalink.
* [302 Found](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.3.3) indicating that the requested resource temporarily is located at another location, while requested URI may still supported. This status code may be useful when the version-less URIs are temporarily unavailable and that a request should be repeated using the redirection address (e.g. pointing to the URI with APi version embedded) and we want to tell clients to keep using it (i.e. the permalinks).
* other scenarios can be found in [Redirection 3xx chapter of HTTP 1.1 specification](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.3)


## URI

为每一个暴露的资源和操作命名一个在全局名称空间内唯一的URI，对API使用统一的URI命名规范,（naming scheme）

>Uniform Resource Identifier (URI): URI命名规范是已被标准化的，在全球范围完美运行，并且能被绝大多数人所
理解的国际标准规范, URI包括了URL和URN两个规范。URI Generic Syntax: http://www.ietf.org/rfc/rfc3986.txt 。

URI 实际上包括两个标准:
* 全球统一资源定位符(URL): [Uniform Resource Locators (URL)][URL]
* 全球统一资源名称(URN): [全球统一资源名称(URN) “Uniform Resource Name”][URN]，URN 通过名称而不是位置对资源进行标识。下面是从RFC 1737摘录的部分内容，来说明URNs 的功能需求。

  * 全球普适性：URN是一个全球性的名字，而不是地区性的，其在世界任何地方都有同样的含意。
  * 全球唯一性：同一个URN永远不会指定给两个不同的资源。
  * 永久性：URN的生命周期是永久的。
  * 可伸缩性：URNs能被分配给网上现有的的任何资源，而且数百年仍会有效。
  * 对继承的支持性：设计的方案必须对现有的命名系统提供支持，能继承现有的命名系统。
  * 独立性：只有命名发布机构才有权决定在什么条件下发布一个名字。
  * 解决方案：由于URNs有相应的URLs,因此必须有一种可行的机制将URN翻译成URL.

URN相关国际标准：

* 统一资源名的功能需要: http://www.rfc-editor.org/rfc/rfc1737.txt
* URN语法：http://www.rfc-editor.org/rfc/rfc2611.txt
* URN命名空间的定义机制: http://www.rfc-editor.org/rfc/rfc2141.txt
* A Uniform Resource Name (URN) for Services: http://www.rfc-editor.org/rfc/rfc5031.txt

### URI 命名约定

在API中的服务、资源、操作、参数的标识名称只能是由如下的字符组成： 

* 大写字符 A to Z (U+0041 to U+005A, ASCII 65 to 90) 
* 小写字符 a to z (U+0061 to U+007A, ASCII 97 to 122) 
* 十进制数字 0 to 9 (U+0030 to U+0039, ASCII 48 to 57) 
* 下划线 "\_" (U+002D, ASCII 95)
* 名称不得以特殊字符("-/\_\*=+.,"等)打头并且不得以"-"结尾.
* 如下的名称为系统保留: "help", "meta"

* Resource API：已命名的在服务中的一个数据资源，我们用名词来命名Data API，如，相片我们命名为Photo。
* Operation API：每一个Operation API都是远程服务上的一个函数或方法，我们总是用动词或动宾结构来命名Operation API，如，登录API我们命名为Login。 

#### 命名原则

* 名称全局唯一
* 只为值得被暴露的资源命名。 
* 数据资源(Data API)命名从大类到小类，从聚合到个体 
* 数据资源(Data API)和服务(Service)资源总是名词结构 
* 远程方法(Service API)资源总是动词结构 
* 决定 API 是数据资源(Resouce API)还是远程方法(Operation API)这是一个问题，是getXXX，还是XXX 呢.
* 决定 API 资源(Data API and Sevice API)是否可被缓存，以及缓存的时限。缓存将使得API充分利用互联网上各种缓存机制(CDN)来降低本身服务的负荷。
  对于需要缓存的内容，建议作为资源命名。
* 决定Operation 方法的位置是另一个问题，比如login操作，是 "/site/login"呢，还是 "/user/login"呢?这个主要看动作的发起方决定。

### URL 参数扩展


#### HTTP 方法 调用参数

##### GET方法 URL 调用参数

在使用HTTP Get 方式的时候，请求的调用参数格式是URL参数格式，
请求的调用参数全部在URL参数中安装URL标准约定进行编码. 

* **id** 参数供异步调用使用，服务器必须原样返回该值。(异步调用时候必须) 
* **callback** URL参数为仅当跨域调用的时候使用的回调函数，以后可能会被废弃([W3C Access Control][W3C Access Control]跨域安全检测请求规范完全执行后废弃)。
* **key** URL参数: API_Key 仅当跨域调用需要，以后可能会被废弃。其含义请参阅HTTP Header字段中的对API_Key相关描述。 
* **date** URL参数: 仅当跨域调用需要，以后可能会被废弃。**注意**：这里的日期格式采用[ISO8601日期时间格式](http://www.iso.org/iso/date_and_time_format), 
  如："20081022T234350Z",表示格林威治时间2008年10月22号23点43分50秒。 
* 调用参数列表: 调用参数可以选择按位置或名称进行引用，但是禁止混合引用。
  * 按位置引用: 位置总是以0开始。
  * 按名称引用

注意： 

* 参数必须是数组或闭包 
* 注意旧web浏览器和代理可能有[URI长度限制](http://classicasp.aspfaq.com/forms/what-is-the-limit-on-querystring/get/url-parameters.html) 
* 字符串参数需要按照URL参数标准进行编码

##### 按位置引用

我们普通的函数调用参数总是按位置引用的，总是按照声明的参数顺序，将参数值传递的 

<pre>
api function add(a,b) {
    return a+b
}
</pre>

而在HTTP Get方式中，则是用数字来表示位置，0表示第一个参数，1表示第二个参数，依此类推。如： 

<pre>http://api.example.com/add?0=3&1=2
</pre> 

##### 按名称引用

我们也可以使用参数的名称来传递参数值。如： 
<pre>http://api.example.com/add?a=3&b=2
</pre> 


##### 调用参数列表一致性约定

;参数的一致性
:仅当传递的参数和类型与API定义的参数和类型完全一致的时候，称为参数的完全一致：

* 定义的所有的参数全部被提供，没有null值存在 
* 没有传递任何额外的参数 
* 每一个传递的参数值类型与定义的参数值类型完全匹配

;参数的模糊性约定
:服务器应该能适应不完全匹配参数的调用，这被称为参数的模糊性约定：

* 当传递的参数值数目少于定义的参数的时候，没有的参数被当作null值处理 
* 当传递的参数值数目多于定义的参数的时候，多余的参数将被忽略，或者服务器为该API原样传递多余的参数（如：当参数为可变参数列表的时候） 
* 当参数类型与定义的参数类型不一致的时候，需要合理的对参数类型进行转换，应该尽量避免转换后导致的数据或精度丢失。

### URL参数转义说明

当置参数于URL上的时候，为了满足URL参数的转义的要求，我们需要对参数的内容进行转义： 

* 所有的非US-ASCII字符必须使用“%”跟两位十六进制数字的形式进行转义。 
* 如下的US-ASCII字符是不安全的，也必须使用“%”跟两位十六进制数字的形式进行转义: 
  * URL的不安全字符: "<" , ">" , “"”, "%", "#" , "{", "}", "|", "\", "^", "~", "[", "]", "\`"
  * URL的保留字符：";", "/", "?", ":", "@", "=" and "\&amp;"

字符转义对照表： 

<table cellspacing="0" width="50%">

<tbody><tr>
<th> 字符
</th><th> 转义
</th></tr>
<tr>
<td> &lt;
</td><td> &nbsp;%3C
</td></tr>
<tr>
<td> &gt;
</td><td> &nbsp;%3E
</td></tr>
<tr>
<td> "
</td><td> &nbsp;%22
</td></tr>
<tr>
<td> &nbsp;%
</td><td> &nbsp;%25
</td></tr>
<tr>
<td> #
</td><td> &nbsp;%23
</td></tr>
<tr>
<td> {
</td><td> &nbsp;%7B
</td></tr>
<tr>
<td> }
</td><td> &nbsp;%7D
</td></tr>
<tr>
<td>
</td><td> &nbsp;%7C
</td></tr>
<tr>
<td> \
</td><td> &nbsp;%5C
</td></tr>
<tr>
<td> ^
</td><td> &nbsp;%5E
</td></tr>
<tr>
<td> ~
</td><td> &nbsp;%7E
</td></tr>
<tr>
<td> [
</td><td> &nbsp;%5B
</td></tr>
<tr>
<td> ]
</td><td> &nbsp;%5D
</td></tr>
<tr>
<td> `
</td><td> &nbsp;%60
</td></tr>
<tr>
<td> &nbsp;;
</td><td> &nbsp;%3B
</td></tr>
<tr>
<td> /
</td><td> &nbsp;%2F
</td></tr>
<tr>
<td> &nbsp;?
</td><td> &nbsp;%3F
</td></tr>
<tr>
<td> &nbsp;:
</td><td> &nbsp;%3A
</td></tr>
<tr>
<td> @
</td><td> &nbsp;%40
</td></tr>
<tr>
<td> =
</td><td> &nbsp;%3D
</td></tr>
<tr>
<td> &amp;
</td><td> &nbsp;%26
</td></tr></tbody></table>



#### 内容类型(.file_format)扩展

请求方要求返回指定的内容类型：Json, XML, HTML...，可以在请求报头Accept字段中或URL Path中指明。

##### 请求报头 Accept

>请求方要求(接受)返回的内容格式以及API版本设置，建议对于Operation API 统一返回数据格式为"application/json"，
对于Resouce API则可以根据具体情况支持不同的数据格式，如："application/json", "application/atom","application/rss"等等，
默认支持[JSON][JSON]格式，而某个Resouce API具体还支持哪些格式，需要查阅相应的 API 手册。 version参数为我们的**扩展参数**
仅当在不使用URI Versioning规划的时候有效，表示希望调用的API版本号，如果没有指定则为当前版本。如：

    Accept: application/xml;version=1.1

##### URL Path中的扩展名形式

另外一种指明返回内容类型的方式是在URL的Path最后附加扩展名的形式，如果没有任何指明，默认为"Json":

>http://ip/service/add.json?0=1&1=2&id=1&callback=mycallback


#### 分页(Pagination)扩展

对于需要返回大量的资源集合的时候，我们就需要分页机制，通过在URL上增加'page'参数来返回指定页的数据。
有的服务器还可以支持在URL上增加‘per_page’参数规定返回每页的条数。
通过在资源PATH上约定"#{PageNum}-"返回指定页的数据，有的服务还可以约定返回的每页条数: "#{PageNum}-/#{CountPerPage}"

能设置的最多返回条数的限制和默认返回条数在API的metadata信息中或者HTTP响应方报头中查到：

    Per-Page-Limit: 100
    Per-Page-Limit: 30
    Per-Page-Default: 30

如果没有指定页号，则是返回第一页的数据。

    https://api.example.com/resource?page=1&per_page=10

    https://api.example.com/resource/page/1/10

    https://api.example.com/resource/1-/10


根据需要你可以在返回的HTTP Header头中，通过 [Link 字段](http://www.w3.org/Protocols/9707-link-header.html)来指明分页信息。

    Link: <https://api.example.com/resource?page=2&per_page=10>; rel="next",
          <https://api.example.com/resource?page=5&per_page=10>; rel="last"


rel 的值:
* next: 下一页的URL
* prev: 前一页的URL
* first:第一页的URL
* last: 最后一页的URL

####  回调(callback)参数

callback参数是为了对 Web Browser 提供跨域支持扩展而增加的。跨域支持的API调用必须是[HTTP GET](http://www.w3.org/Protocols/rfc2616/rfc2616-sec9.html#sec9.3)。在API调用URL上增加一个callback参数，内容为一个回调js函数名称。 

当在服务器端发现URL中存在实现callback参数的时候，将返回的json对象塞入该回调函数，以如下形式返回javascript, 假设我们存在如下的调用：

>http://ip/service/add?0=1&1=2&id=1&callback=mycallback

    mycallback({"result":3, "error":null, "id":1});

## API 调用约定

### 资源与操作

#### Resource/Object

提供给客户调用，并遵循全球统一资源标识规范的数据资源API，
一般我们可以对数据资源进行CRUD(Create, Read, Update, Delete)操作。
我们用一个英文名词来命名Resource API，如，相片我们命名为Photo。

资源又可以分为实体（Entity）资源和聚合（List）资源。
资源上可以有若干操作(operations)和子资源。

##### Entity

Entity(实体)是某类数据的呈现(representation of data)。 
实体由若干属性(attributes)构成。

例子:

<pre>
http://api.example.com/customers/1234   ##返回Id号为1234号的顾客的信息
http://api.example.com/orders/2007/10/776654
http://api.example.com/products/electronic/computers/pc/4554
</pre>

##### List(Aggregation)

List(聚合类)资源是由若干Entity资源组成。
大量聚合类资源的获取需要分页获取的，没有指定页号的总是返回第一页的数据。 

例子：
<pre>
## Resource API
http://example.com/customers        ##返回第一页的顾客Id号列表
http://example.com/customers/2-     ##返回第二页的顾客Id号列表

## Operation API
http://example.com/customers/search?vip=true&p=2 ##返回VIP的顾客Id号列表(第二页)
</pre>

##### 读取资源 — HTTP Get 方式

使用 HTTP Get 方式读取指定的资源，URI 为该资源的全球唯一标识。
例如：列举所有商品Id列表。

    GET http://api.example.com/product

读取资源可以指定参数，这些参数既可以在报头中，也可以在URI参数上中指定。注意，也许有的参数只能在报头中，有的参数也许只能在URI参数上，这样的参数需要在API中说明。如果请求的一个参数同时存在于报头和URI参数中，那么以报头中的参数为准。 例如：
获取指定语言为简体中文的122号文章

    GET http://api.example.com/article/12?lng=zh-cn

为了减少URI长度，URI的参数名称与报头中参数名称可能存在差异——更为简短。标准的参数对照表如下：

<table cellspacing="0">

<tbody><tr>
<th> 报头参数
</th><th> URI参数
</th><th> 说明
</th></tr>
<tr>
<td> Accept
</td><td> .fmt
</td><td> 请求接受的数据格式的文件扩展名，如: ".json", ".atom",".rss"。
</td></tr>
<tr>
<td> Accept-Language
</td><td> lng
</td><td> 请求接受的语言，如: "zh-cn"。
</td></tr>
<tr>
<td> Protocol-Version
</td><td> pv
</td><td> 协议版本号
</td></tr>
<tr>
<td> API_Key
</td><td> key
</td><td> URL参数仅当跨域调用需要，以后可能会被废弃。授权API_Key（仅当访问受限API服务的时候必须）
</td></tr>
<tr>
<td> Content-Type,charset
</td><td> c
</td><td> 请求资源的字符集，对应于Content-Type报头中的子参数charset，只允许UTF-8
</td></tr>
<tr>
<td> Accept,Version
</td><td> v
</td><td> 请求资源的版本号，对应于Accept报头中的扩展子参数Version
</td></tr></tbody></table>

##### 创建资源 — HTTP Post 方式

我们采用HTTP Post 方法来创建(添加)从属资源(subordinate resources)——即从属于父资源存在的资源，父资源一般为聚合形式的资源，如所有的文章，所有的订单。创建后的新资源的URI是由服务器决定的，新资源的URI通过响应报头Location告诉给客户端。如建立新订单:

    Request:
      POST http://www.example.com/order
      {"item1": ..., "item2": ...,}
    Response:
        201 Created
        Location: /order/10043


HTTP Post 方法还用来追加数据，如日志记录。这个时候没有新的从属资源被产生，数据只是被附加到资源中。

##### 更新资源 — HTTP Patch 方式

HTTP Patch 方式是常用的更新数据的方式，它只更新已经存在的数据，如:

    Old data: {id: 1, name: "Jack", age: 23, sex: 'male'}
    Patch: {name: "Mike"}
    New data: {id: 1, name: "Mike", age: 23, sex: 'male'}


##### 替换资源 — HTTP Put 方式

HTTP Put 方式可以用于以整体替换的形式更新资源，例如：

    Old data: {id: 1, name: "Jack", age: 23, sex: 'male'}
    Put: {name: "Mike"}
    New data: {id: 1, name: "Mike"}


它还可以用于创建资源，与HTTP Post方式创建资源不同之处在于，
HTTP Put 方式创建的资源URI是由客户预先指定的，而HTTP Post
方式创建的新资源URI是由服务器指定的。

##### 删除资源 — HTTP Delete 方式

Http Delete方式用于删除已有的资源。


#### Operation

已命名的在服务中的一个API远程操作调用，我们用一个英文动词来命名Operation API，通常一个操作附属于某个资源。
如，登录API我们命名为Login。本文中术语Proceudre，Method，Operation API都是同一个意思。


操作总是HTTP POST方法，如果某个操作需要CDN缓存返回结果,那么请作为只读资源进行定义GET。


### 返回结果

返回结果的状态首先会在HTTP状态码上体现，接着是相关信息(Reason-Phrase)，如果是错误，那么更细节的错误信息可以在Entity-Body上体现。

    Status-Line = HTTP-Version SP Status-Code SP Reason-Phrase CRLF
    Reason-Phrase = ErrorCode SP Message SP Id 

Reason-Phrase 为可选，里面的三个元素都是可选。有错误代码，信息，和仅当异步调用才存在的Id.

错误代码总是为负数，Id总是为正数。错误代码使用与[XML-RPC相同的规范](http://xmlrpc-epi.sourceforge.net/specs/rfc.fault_codes.php)
从 -32768 到 -32000（包括该数字） 被保留作为服务器的预定义错误.

本规范预定义的错误代码如下：

<table cellspacing="0">

<tbody><tr>
<th> code
</th><th> message
</th><th> Meaning
</th></tr>
<tr>
<td> -32700
</td><td> Parse error.
</td><td> Invalid format. An error occurred on the server while parsing the text.
</td></tr>
<tr>
<td> -32600
</td><td> Invalid Request.
</td><td> The received data not a valid API Request.
</td></tr>
<tr>
<td> -32601
</td><td> Method not found.
</td><td> The requested API does not exist / is not available.
</td></tr>
<tr>
<td> -32602
</td><td> Invalid params.
</td><td> Invalid method parameters.
</td></tr>
<tr>
<td> -32603
</td><td> Internal error.
</td><td> Internal error.
</td></tr>
<tr>
<td> -32604
</td><td> No method name.
</td><td> No method name supplied for this request.
</td></tr>
<tr>
<td> -32099..-32000
</td><td> Server error.
</td><td> Reserved for implementation-defined server-errors.
</td></tr>
<tr>
<td> -32399..-32300
</td><td> transport error
</td><td> Reserved for implementation-defined transport error
</td></tr>
<tr>
<td> -32499..-32400
</td><td> system error
</td><td> Reserved for implementation-defined system error
</td></tr>
<tr>
<td> -32500..
</td><td> application error
</td><td> for application defined errors.
</td></tr></tbody></table>

余下的则可以作为应用的自定义错误号。

#### 成功结果的HTTP状态码

* HTTP 状态码[200 OK](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.2.1)
  * 当使用调用成功后，可以返回HTTP 状态码 200。如果本次请求的是被 Cache(如，CDN)的成功验证，
    则返回响应可以是[304(未修改)](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.3.5)。 
* HTTP 状态码 [201 Created](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.2.2)
  * 对于 新建资源的API，则应该返回 HTTP 状态码 [201 Created](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.2.2),
    同时在Location字段中返回新创建的资源的URL,如：

        201 Created
        Location: /product/10043


* HTTP 状态码  [202 Accepted](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.2.3)
  * 请求被接受，但是不会被马上处理，请求稍后会被处理（可以在Location返回一个URI，以便客户能稍后
    查询其状态，若无法让客户查询状态，那么至少应该在实体正文(Entity-Body)中提供关于何时能处理请
    求的估计）。可以用于批处理（事务）请求中的过程，当请求事务执行过程中，每一步成功总是返回http
    状态码[202 Accepted](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.2.3)表示事务进行中。 
* HTTP 状态码 [204 No Content](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.2.5)
  * 表示实体正文(Entity-Body)内容为空。如果是HTTP POST/PUT方式返回该状态码表示接受投递的数据；
    如果是HTTP GET 方式则表示该资源存在，但是正文为空。 
* HTTP 状态码 [206 Partial Content](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.2.7)
  * 用于HTTP GET方式中获取部分数据的请求服务（使用Range请求报头的HTTP Get请求）。该部分GET方式常用于大型
    二进制文件的断点续传。报头需要提供Date。ETag和Content-Location的值应该和正常的Get请求相同。 
* HTTP 状态码 [207 Multi-Status](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.2.8)
  * 这是WebDAV对HTTP标准的一个扩展，它用于响应批量请求(Batch request)。当一个请求对多个资源进行操作的时候，
    可能会出现某些操作成功，某些操作失败的情况，这样单个响应代码不能表达该请求的状态。该响应代码告诉客户端，
    实体正文是多个HTTP响应代码的列表，批量请求中的每一个操作对应一个响应代码。

#### 服务重定向操作的状态码

* HTTP 状态码 [301 Moved Permanently](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.3.2)
  * 如果该服务器不支持客户所请求的API，允许服务器使用HTTP 状态码[301 Moved Permanently](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.3.2)
     将客户重定向到支持该API服务器上。 
* HTTP 状态码 [302 Found](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.3.3)
  * 操作已经处理，但是正文必须到Location指定的URI中获得。 
* HTTP 状态码 [303 See Other](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.3.4)
  * 请求已经被处理，但是由于该资源URI不是全局规范的URI，所以用Location指明全局规范的URI。
    这样使得一个资源可以有多个URI。但是资源的全局规范URI只有一个。 
* HTTP 状态码 [304 Not Modified](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.3.5)
  * 用于客户端已经拥有数据，没必要重复发送的情况。返回的实体正文为空。 
* HTTP 状态码 [307 Temporary Redirect](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.3.8)
  * 当服务器当前正忙，允许服务器使用HTTP 状态码[307 Temporary Redirect](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.3.8)
    将客户重定向到另一服务器. 
* 其它
  * 有关重定向操作的其它状态码请见HTTP协议规范中重定向状态码[10.3节](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.3)。

#### 错误失败的状态码

* HTTP 状态码 [400 Bad Request](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.4.1)
  * 表示客户端发送的请求有问题。 
* HTTP 状态码 [401 Unauthorized](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.4.2)
  * 未认证错误，WWW-Authenticate 将会告诉客户端接受哪些认证方式。 
* HTTP 状态码 [403 Forbidden](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.4.4)
  * 禁止访问，可能该资源只允许在特定时间段访问或者只允许特定IP地址的用户访问。这隐含该资源存在的意思。如果不想透露该信息，可以谎报一个404（not found） 
* HTTP 状态码 [404 Not Found](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.4.5)
  * 调用的API没有在该服务器上发现 
* HTTP 状态码 [405 Method Not Allowed](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.4.6)
  * 该HTTP方法不支持，比如有的API可能不支持HTTP PATCH方法。Allow响应报头将列出该API支持的HTTP方法。如："Allow: GET, POST" 
* HTTP 状态码 [406 Not Acceptable](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.4.7)
  * 不接受，服务器无法满足客户端的要求。除Head方法外，服务器应该在响应的实体正文中返回能接受的资源列表。 
* HTTP 状态码 [408 Request Timeout](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.4.9)
  * 请求超时，客户端和服务器建立连接后，服务器在超时前没有收到请求数据，就会发送该响应代码并关闭连接。 
* HTTP 状态码 [410 Gone](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.4.11)
  * 用于服务器知道该资源曾经存在过，但是现在已经不存在了的情况。 
* HTTP 状态码 [415 Unsupported Media Type](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.4.16)
  * 服务器不能理解客户端发送的数据格式，比如服务器期望的是JSON格式的数据，但是客户端却发送的是XML的格式。如果数据格式正确，
    但是里面的内容却有问题，就应该返回 500（Internal Server Error）。 
* HTTP 状态码 [500 Internal Server Error](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.5.1)
  * 内部服务器错误，其中错误对象的具体错误代码参见前述《错误代码》一节. 
* HTTP 状态码 [503 Service Unavailable](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.5.4)
  * 表示服务器太忙而不能接受服务，服务器可以发送Retry-After响应报头告知客户何时可以重试。


## API Meta Data

通过 API的 Help 资源，我们可以获取服务器上的所有API的Meta-data信息，API名称，版本等信息。
该help 资源总是返回当前层级的API描述, 例如:

返回服务器上的所有根目录层级的API的meta-data.

    http://api.example.com/help
    [
      {name: '/help', type: 'list', methods:'GET', description: "list the all api in the current level which user can visited."
        return: {'type':'arr'
          , 'arr': {'type':'obj'
            , 'obj':[{'type':'str', name:'name', description: 'API的名称'}
            , {'type':'str', name:'type', description: 'API的类型'}
            , {'type':'arr|str', name:'methods', description: 'API的支持的HTTP Methods'}
            , {'type':'obj', name:'return'
              , 'obj':[{'type':'str', name:'type', description: '返回结果数据类型'}
                , {'type':'str', name:'description', 'description': '返回结果数据说明'}
                , {'type':'arr|obj', name:'obj|arr', 'description': '当类型为数组或对象的时候其子类型的定义'}
              ]
              , description: 'API的返回结果数据描述'}
            ]}
        }
      }
      , {name: '/help/names', type: 'list', methods:'GET', description: "枚举出客户能访问的当前层级下的所有API名称。"}
      , {name: '/help/versions', type: 'list', methods:'GET', description: "枚举出支持的版本列表。"}
      , {name: '/echo', type: 'data', params: {type: 'any', name: 'data'}, return: {'type': any},  methods:'GET', description: "原样返回data参数的内容。"}
      , {name: '/multicall', type, : 'func', methods:['GET', 'POST']
        , params: {'type': 'arr', 'arr': {'type': 'obj'
          , 'obj', [{type: 'str', name: 'api', description: 'API名称'}
              , {type: 'arr|obj', name: 'params', description: '该API的参数可以按位置引用(arr)或者按名称应用(obj)'}
            ]
          }}
        , return: {type: 'arr|obj', description: '按调用次序返回各个调用是否成功的执行结果数组'}
        , description: "批量调用，成批的执行调用"}
    ]

返回某个API的meta-data:

    http://api.example.com/product/help

API meta-data 由一个或若干API Descriptor(m描述)构成。


使用举例

<pre>请求：
POST /multicall HTTP/1.1
Accept: application/json

{ "id": 1,
  "params": [
       { "method":"sum", "params":{"a":1,"b":1} },
       { "method":"sum", "params":[2,2] },
       { "method":"sum", "params":{"a":3,"b":3} }
  ]
}

响应：
200 OK
Content-Type: application/json; charset=utf-8

{
  "id": 1,
  "result": [
      { "result":2 },
      { "result":4 },
      { "result":6 }
  ]
}

</pre> 


### API Descriptor

API描述是一个简单的JSON对象，通过该对象的属性描述了API的名称，版本，说明等内容：

* name
  * 遵循命名规范的API名称 
* type
  * 描述该API的类型，API的类型有三类，是远程操作(Operation API)：“func”，还是数据API(Resource API)：“data”, "list".
  * func: 操作 API
  * data: 单一资源API
  * list: 聚合资源API
* methods
  * 描述该API支持的HTTP Method 方式，只支持单个用字符串，支持多种方式用列表，如: ["GET","POST"]。 
* return
  * 一个简单的JSON对象，描述该API返回的数据类型和说明:
    * type: 描述该API返回的数据类型，对于没有返回值的特殊API（如：通知等）则数据类型为“nil”。 
    * description: 【可选】描述该API返回数据的说明
* format
  * 【Resource API才有】描述该Resource API支持的数据格式，只支持单个用字符串，支持多种方式用列表，格式之间用英文半角逗号“,”分隔，如：["json","rss","atom"]. 
* params
  * 【可选】参数列表数组，参数描述内容详见下一节《API参数描述》。当有参数的时候需要。 
* version
  * 该API的当前版本号 
* versions
  * 【可选】该API的版本列表： [{"0.1":"deprecated"}, "0.2", "0.3", "0.4", {"0.5":"current"}]
* alias
  * 【可选】该API的别名列表
* description
  * 【可选】该API的功能说明
* author:
  * 【可选】该API的作者
* examples:
  * 【可选】该API的示范例子


例子

<pre>{
  "name": "divide",
  "description":"Divide one number by another",
  "type":"method",
  "methods": "GET,POST",
  "returns":{ "type": "num", "description": "the result of division." },
  "params":[{"type":"num","name":"dividend","required":true},
            {"type":"num","name":"divisor","required":true}]
}


{
  "name": "system.methods",
  "description":"list all API for the service",
  "type":"data",
  "methods": "GET",
  "returns":{ "type": "arr", "description": "the list of API names" },
  "format": "json"
  "params":[{"type":"str","name":"methods"},
            {"type":"num","name":"type"}]
}
</pre> 

###  API参数描述

API参数描述是一个简单的JSON对象，通过该对象的属性描述了API参数的名称，类型，说明等内容： 

* type
  * 描述API参数的类型，详见下一节《API参数类型描述》。 
* 'arr' or 'obj' type的子类型
  * 当 type 是 arr 或者 obj的时候，用以描述数组或者对象元素的类型
* name
  * API参数名称 
* required
  * 【可选】是否为必需赋值的参数，该属性没有的时候默认为 false.
* description
  * 【可选】该参数说明


### API参数类型描述

API参数类型可以是如下的字符串值： 

* "num": 数值类型 
* "bit": 布尔类型 
* "str": 字符串类型 
* "arr": 数组类型 
* "obj": 对象类型 
* "any": 任意类型 
* "nil": 空类型（用于"returns"返回类型中）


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
[HTTP-Date]:http://www.w3.org/Protocols/rfc2616/rfc2616-sec3.html#sec3.3
[HTTP-Length]:http://www.w3.org/Protocols/rfc2616/rfc2616-sec4.html#sec4.4 "Message Length"
[URL]:http://www.ietf.org/rfc/rfc1738.txt
[URL]:http://tools.ietf.org/html/rfc1737
[W3C Access Control]:http://www.w3.org/TR/access-control/
