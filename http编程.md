网络编程 - web开发基础底层的！

**一切的网络开发，本质上就是服务的请求与响应处理**

> 静态web、动态web

web、网页的意思：https://www.baidu.com/

静态web不发生变化：

- html、css
- 提供给所有人看的，数据几乎不发生变化

动态web，所有人看到的都不一样

- 淘宝：千人千面
- 提供给所有人看到的数据都不一致，会发生变化。不同时间不同地点都可能不同。



> web应用程序

web应用程序：指的是可以给浏览器访问的程序。

B/S 浏览器，天然跨平台。（web）：服务器

- 只需要一个浏览器就可以了
- a.html   b.html  https://www.baidu.com/index.html web资源，可以被外界访问。
- 你们能访问到的任何一个网上资源，都是存在与这个世界的某台服务器或者电脑上。
- url  统一资源定位符。通过它可以定位到网络上任何一个向你开放的资源。
- web应用程序 - 服务器。
- 域名的背后就是一个ip ， 域名解析。



> Http

文本：string 、txt

http:超文本传输协议 （图片、视频、音频、定位、地图）。建立底层TCP协议之上。

默认端口：80

https: 安全http协议。（加上了一个ssl，保证安全。）

默认端口：443



> 请求-响应

https://space.bilibili.com/95256449   请求

- https 协议连接到某个机器上 59.36.228.18 : 443
- 这个服务器上有个web应用 bilibili 。 /userid ，动态的，根据传递userid，查出这个用户的信息
- 封装到页面然后返回给浏览器。响应



核心名词单独解释
在写代码之前，先把最核心的术语讲清楚，后续代码会反复用到：
1. Handler（处理器）
Go HTTP 服务的核心接口，定义如下：
运行
type Handler interface {
    ServeHTTP(ResponseWriter, *Request)
}
任何实现了ServeHTTP方法的类型，都可以作为 HTTP 请求的处理器。它是所有请求处理逻辑的抽象：你的业务代码、路由、中间件，本质上都是 Handler。
2. HandlerFunc（处理器函数）
一个函数类型，定义为：
go
运行
type HandlerFunc func(ResponseWriter, *Request)
它本身实现了 Handler 接口（Go 会为这个函数类型自动实现 ServeHTTP 方法，内部就是调用函数自身）。
作用：让普通的函数可以直接作为处理器使用，不需要为了实现接口专门定义结构体，极大简化了代码。
3. 路由（Router）
根据 HTTP 请求的 URL 路径、请求方法等信息，将请求分发到对应业务处理器的机制。简单说就是「URL 路径 → 处理逻辑」的映射规则。
4. ServeMux（多路复用器 / 内置路由器）
net/http 内置的默认路由实现，它本身也实现了 Handler 接口。
作用：维护路径与 Handler 的映射表，收到请求后按规则匹配到对应的 Handler 并执行。
DefaultServeMux 是包级别的全局默认 ServeMux 实例。
5. ResponseWriter（响应写入器）
接口类型，用于构造 HTTP 响应：可以设置状态码、响应头、写入响应体。所有响应内容都通过它写入客户端。
6. Request（请求对象）
结构体类型，完整封装了 HTTP 请求的所有信息：请求方法、URL、请求头、请求体、Cookie、客户端地址等。
7. 中间件（Middleware）
一种设计模式：接收一个 Handler 作为参数，返回一个新的 Handler。新 Handler 会在原有处理逻辑前后插入通用逻辑（日志、鉴权、限流等），实现非业务逻辑的复用。
