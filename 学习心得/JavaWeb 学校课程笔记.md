# 一、绪论

## 1.1 Web 技术的演进

Java Web 技术从 1990 年代至今大致经历了四个阶段：Web 1.0 时代以静态页面为主，只能展示固定内容；Web 1.5 时代通过 JSP/Servlet 在服务器端动态生成 HTML；Web 2.0 时代借助 AJAX 实现页面局部刷新，显著提升了用户体验；现代 Web 则走向前后端分离，前端框架负责页面渲染，后端专注于提供 JSON 数据接口。

| 时期                   | 前端技术                     | 后端技术              | 交互方式        | 核心特点                                       |
| -------------------- | ------------------------ | ----------------- | ----------- | ------------------------------------------ |
| **Web 1.0（1990 年代）** | 静态 HTML                  | 无                 | 页面跳转        | 只读、静态，内容固定，每次交互都要刷新整个页面，本质是“只读型”信息展示       |
| **Web 1.5（2000 年代）** | HTML + 少量 JS             | JSP / Servlet     | 表单提交刷新      | 服务器动态生成 HTML，可实现个性化内容；但每次请求仍刷新整页，用户体验有限    |
| **Web 2.0（2010 年代）** | HTML / CSS / JS + jQuery | Spring MVC        | AJAX 局部刷新   | 异步交互、RIA；页面无需整体重载即可与服务器通信，前端逻辑逐渐重要         |
| **现代 Web（至今）**       | Vue / React / Angular    | Spring Boot / 微服务 | API 接口、JSON | 前后端分离、SPA；前端负责页面渲染，后端只提供 JSON 数据接口，可独立开发部署 |

虽然 JSP/Servlet 技术出现得较早，但学习 JSP 和 Servlet 仍然具有一定的价值。

## 1.2 Web 项目结构

一个标准的 Java Web 项目具有特定的目录结构，理解这个结构对于开发和部署至关重要：

```
项目根目录/  
├── src/  
│   └── main/  
│       ├── java/                 # Java 源代码（Servlet、JavaBean 等）  
│       ├── resources/            # 配置文件  
│       └── webapp/               # Web 资源目录  
│           ├── index.html / *.jsp  
│           ├── css/、js/、images/  
│           └── WEB-INF/          # 受保护目录，客户端无法直接访问  
│               ├── web.xml       # Web 应用配置文件（配置 Servlet、过滤器、监听器等）  
│               └── lib/          # 项目依赖的 JAR 包  
└── pom.xml                       # Maven 配置文件
```

`WEB-INF` 目录是受保护的，客户端无法直接访问其中的资源。`web.xml` 是 Web 应用的配置文件，用于配置 Servlet、过滤器、监听器等组件。

# 二、Servlet 核心技术

Servlet 是 Java Web 开发的基石，它是一种运行在服务器端的 Java 程序，用于接收客户端请求并生成动态响应。

## 2.1 什么是 Servlet？

Servlet 本质上是一个遵循特定规范的 Java 类，能够接收 HTTP 请求、处理业务逻辑并返回 HTTP 响应。下图展示了 Servlet 在 Web 应用程序中的位置：

![[Servlet 的定位.png]]

下面是一个简单的 Servlet 示例：

```java
@WebServlet("/hello")
public class HelloServlet extends HttpServlet {

    @Override
    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        // 设置响应内容类型和编码
        response.setContentType("text/html;charset=UTF-8");

        // 获取字符输出流
        PrintWriter out = response.getWriter();

        // 输出 HTML 页面
        out.println("<!DOCTYPE html>");
        out.println("<html lang=\"zh-CN\">");
        out.println("<head>");
        out.println("    <meta charset=\"UTF-8\">");
        out.println("    <title>Hello Servlet</title>");
        out.println("</head>");
        out.println("<body>");
        out.println("    <h1>Hello, Servlet!</h1>");
        out.println("    <p>当前时间：" + new Date() + "</p>");
        out.println("</body>");
        out.println("</html>");
    }
}
```

在这个例子中，`@WebServlet("/hello")` 注解将该 Servlet 映射到 `/hello` 路径。当用户访问 `http://localhost:8080/项目名/hello` 时，容器会调用对应的 `doGet()` 方法处理请求。

## 2.2 Servlet 的生命周期

Servlet 的生命周期指的是它从创建到销毁的整个过程，主要包括以下几个阶段：

- Servlet 初始化时调用 **`init()`** 方法。
- Servlet 调用 **`service()`** 方法处理客户端请求。
- Servlet 销毁前调用 **`destroy()`** 方法。
- 最后由 JVM 的垃圾回收器回收 Servlet 对象。

### 2.2.1 `init()` 方法

Servlet 第一次被访问时，容器会创建 Servlet 实例，并调用 `init()` 方法进行初始化。`init()` 方法在整个生命周期中只会被调用一次。我们可以在此方法中执行一些一次性初始化工作，如建立数据库连接、加载配置文件等。

```java
@WebServlet("/lifecycle")
public class LifecycleServlet extends HttpServlet {

    private String initParam;

    // 初始化阶段：只执行一次
    @Override
    public void init() throws ServletException {
        initParam = getServletConfig().getInitParameter("message");
        System.out.println("init() 执行，初始化参数：" + initParam);
    }
}
```

### 2.2.2 `service()` 方法

```java
@WebServlet("/lifecycle")
public class LifecycleServlet extends HttpServlet {

    // 服务阶段：每次请求都会执行
    @Override
    protected void service(HttpServletRequest request,
                          HttpServletResponse response)
            throws ServletException, IOException {

        System.out.println("service() 执行，请求方式：" + request.getMethod());

        // 可以在这里统一处理请求
        response.setContentType("text/html;charset=UTF-8");
        PrintWriter out = response.getWriter();

        out.println("<!DOCTYPE html>");
        out.println("<html lang=\"zh-CN\">");
        out.println("<head>");
        out.println("    <meta charset=\"UTF-8\">");
        out.println("    <title>Servlet 生命周期</title>");
        out.println("</head>");
        out.println("<body>");
        out.println("<h1>service() 被调用了</h1>");
        out.println("<p>请求方式：" + request.getMethod() + "</p>");
        out.println("</body>");
        out.println("</html>");
    }
}
```

当请求到达时，容器会调用 Servlet 的 `service()` 方法。在 `HttpServlet` 中，`service()` 方法会检查 HTTP 请求类型（GET、POST、PUT、DELETE 等），并根据请求方式调用相应的 `doGet()`、`doPost()`、`doPut()`、`doDelete()` 等方法。


### 2.2.3 `destroy()` 方法

`destroy()` 方法用于在 Servlet 销毁前释放资源，例如关闭数据库连接、停止后台线程、将 Cookie 列表或点击计数器写入磁盘等。`destroy()` 方法执行完成后，Servlet 对象会被标记为可回收状态，等待 JVM 进行垃圾回收。

```java
@WebServlet("/lifecycle")
public class LifecycleServlet extends HttpServlet {

    // 销毁阶段：只执行一次
    @Override
    public void destroy() {
        System.out.println("destroy() 执行，释放资源");
    }
}
```

## 2.3 Http 请求与响应对象

`HttpServletRequest` 和 `HttpServletResponse` 是 Servlet 处理请求和生成响应的核心对象。

### 2.3.1 HttpServletRequest

**HttpServletRequest** 封装了客户端请求的全部信息，包括请求参数、请求头、请求方式等。参考：[Servlet 客户端 HTTP 请求](https://www.runoob.com/servlet/servlet-client-request.html)

下面是 `HttpServletRequest` 的基本示例：

```java
@WebServlet("/request-info")
public class RequestInfoServlet extends HttpServlet {

    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        response.setContentType("text/html;charset=UTF-8");
        PrintWriter out = response.getWriter();

        // 获取请求行信息
        out.println("请求方法：" + request.getMethod() + "<br>");
        out.println("请求URI：" + request.getRequestURI() + "<br>");
        out.println("请求URL：" + request.getRequestURL() + "<br>");
        out.println("协议版本：" + request.getProtocol() + "<br>");

        // 获取请求头
        out.println("User-Agent：" + request.getHeader("User-Agent") + "<br>");
        out.println("客户端IP：" + request.getRemoteAddr() + "<br>");

        // 获取请求参数
        String name = request.getParameter("name");
        String age = request.getParameter("age");

        out.println("姓名：" + (name != null ? name : "未提供") + "<br>");
        out.println("年龄：" + (age != null ? age : "未提供") + "<br>");

        // 获取所有参数名
        out.println("<h3>所有参数：</h3>");
        Enumeration<String> paramNames = request.getParameterNames();

        while (paramNames.hasMoreElements()) {
            String paramName = paramNames.nextElement();
            String[] paramValues = request.getParameterValues(paramName);
            out.println(paramName + "：" + String.join(",", paramValues) + "<br>");
        }
    }
}
```

### 2.3.2 HttpServletResponse

**HttpServletResponse** 用于构建响应结果，可以设置响应状态码、响应头以及响应内容。参考：[Servlet 服务器 HTTP 响应](https://www.runoob.com/servlet/servlet-server-response.html)

下面是 `HttpServletResponse` 的基本示例：

```java
@WebServlet("/response-demo")
public class ResponseDemoServlet extends HttpServlet {

    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        // 设置响应状态码
        response.setStatus(HttpServletResponse.SC_OK); // 200

        // 设置响应头
        response.setHeader("Cache-Control", "no-cache");
        response.setDateHeader("Expires", 0);

        // 设置内容类型和编码
        response.setContentType("text/html;charset=UTF-8");

        // 重定向到另一个页面
        // response.sendRedirect("/<project_name>/other-page");

        // 输出内容
        PrintWriter out = response.getWriter();
        out.println("<html><body>");
        out.println("<h2>响应示例</h2>");
        out.println("<p>这是一个成功的响应</p>");
        out.println("</body></html>");
    }
}
```

## 2.4 请求转发与重定向

请求转发和重定向是实现页面跳转的两种常见方式，但二者有本质区别：

**请求转发（forward）**：属于服务器内部跳转，整个过程在服务器内部完成，浏览器感知不到跳转的发生，地址栏也不会改变。由于转发前后共享同一个 `request` 对象，因此可以在请求中传递数据。

```java
@WebServlet("/forward-demo")
public class ForwardDemoServlet extends HttpServlet {

    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        // 在 request 中设置属性，转发后可以获取
        request.setAttribute("message", "这是转发传递的消息");

        // 获取 RequestDispatcher 并转发
        RequestDispatcher dispatcher = request.getRequestDispatcher("/target.jsp");
        dispatcher.forward(request, response);
    }
}
```

**重定向（redirect）**：服务器会返回 302 状态码和新的 URL，浏览器收到响应后会再次向新地址发起请求。因此，重定向会导致地址栏发生变化，而且前后是两次独立的请求，无法共享原来的 `request` 数据。

```java
@WebServlet("/redirect-demo")
public class RedirectDemoServlet extends HttpServlet {

    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        // 重定向到另一个 Servlet
        response.sendRedirect("/<project_name>/target-servlet");

        // 或者重定向到外部网站
        // response.sendRedirect("https://www.example.com");
    }
}
```

## 2.5 Session 会话管理

HTTP 协议是无状态的，这意味着每次请求都是相互独立的，服务器无法判断多个请求是否来自同一个客户端。为了解决这个问题，Servlet 提供了 Session 机制。

### 2.5.1 登录

Session 会在服务器端保存用户的状态信息，并为每个用户分配唯一的 Session ID，再通过 Cookie 传递给客户端。

```java
@WebServlet("/login")
public class LoginServlet extends HttpServlet {

    protected void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        String username = request.getParameter("username");
        String password = request.getParameter("password");

        // 验证用户名密码
        if ("admin".equals(username) && "123456".equals(password)) {

            // 获取 Session
            HttpSession session = request.getSession();

            // 在 Session 中保存用户信息
            session.setAttribute("username", username);
            session.setAttribute("loginTime", new java.util.Date());

            // 设置 Session 超时时间（秒），默认 30 分钟
            session.setMaxInactiveInterval(30 * 60);

            // 跳转至欢迎页面
            response.sendRedirect("/项目名/welcome");

        } else {

            // 登录失败，转发回登录页并显示错误信息
            request.setAttribute("error", "用户名或密码错误");
            request.getRequestDispatcher("/login.jsp").forward(request, response);
        }
    }
}
```

### 2.5.2 校验

在需要验证用户身份的页面中，可以从 Session 中读取用户信息：

```java
@WebServlet("/welcome")
public class WelcomeServlet extends HttpServlet {

    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        // 获取 Session，false 表示如果 Session 不存在则不创建
        HttpSession session = request.getSession(false);

        if (session != null && session.getAttribute("username") != null) {

            String username = (String) session.getAttribute("username");
            Date loginTime = (Date) session.getAttribute("loginTime");

            response.setContentType("text/html;charset=UTF-8");
            PrintWriter out = response.getWriter();

            out.println("<html><body>");
            out.println("<h2>欢迎您，" + username + "！</h2>");
            out.println("<p>登录时间：" + loginTime + "</p>");
            out.println("<a href='/项目名/logout'>退出登录</a>");
            out.println("</body></html>");

        } else {

            // 未登录，重定向到登录页
            response.sendRedirect("/项目名/login.jsp");
        }
    }
}
```

### 2.5.3 登出

用户退出登录时，需要销毁对应的 Session：

```java
@WebServlet("/logout")
public class LogoutServlet extends HttpServlet {

    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        HttpSession session = request.getSession(false);

        if (session != null) {

            // 使 Session 失效
            session.invalidate();
        }

        // 重定向到登录页
        response.sendRedirect("/项目名/login.jsp");
    }
}
```

三、 JSP 语法与内置对象

JSP（JavaServer Pages）是一种动态网页技术，它允许在 HTML 页面中嵌入 Java 代码，最终被容器编译成 Servlet 执行。
其本质上就是 Servlet。当一个 JSP 页面第一次被访问时，容器会将其转换为一个  Servlet，然后编译成 class 文件执行。例如，一个简单的 index.jsp 页面，会被转换成类似这样的 Servlet：

```java
public class index_jsp extends HttpJspBase {

    public void _jspService(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        response.setContentType("text/html;charset=UTF-8");
        JspWriter out = response.getWriter();

        out.write("<html>\n");
        out.write("<body>\n");
        out.write("<h1>Hello JSP</h1>\n");
        out.write("</body>\n");
        out.write("</html>\n");
    }
}
```

3.1 脚本元素

JSP 提供了三种脚本元素，用于在页面中嵌入 Java 代码：

1. **声明（Declaration）**：使用 `<%! %>` 定义成员变量和方法，这些会被转换成 Servlet 类的成员。

```java
<%!
    // 定义成员变量
    private int visitCount = 0;

    // 定义方法
    public String getServerInfo() {
        return getServletConfig().getServletContext().getServerInfo();
    }
%>

<p>服务器信息：<%= getServerInfo() %></p>
```

2. **脚本（Scriptlet）**：使用 `<% %>` 定义 Java 代码块，这些代码会被原样插入到 `_jspService` 方法中。

```java
<%
    // 这里的代码在 _jspService 方法中执行
    String name = request.getParameter("name");
    if (name == null || name.isEmpty()) {
        name = "访客";
    }

    // 可以包含复杂的 Java 逻辑
    List<String> items = new ArrayList<>();
    items.add("Java");
    items.add("Python");
    items.add("JavaScript");
%>
```

3. **表达式（Expression）**：使用 `<%= %>` 输出表达式的值，相当于 `out.print()` 的简化形式。

```java
<p>您好，<%= name %>！</p>
<p>当前时间：<%= new java.util.Date() %></p>

<h3>编程语言列表：</h3>
<ul>
    <% for (String item : items) { %>
        <li><%= item %></li>
    <% } %>
</ul>
```

## 3.3 JSP 指令

JSP 指令用于向容器提供编译指令，常见指令包括 `page`、`include` 和 `taglib`。

**page 指令**：用于设置页面的属性，如导入包、设置编码、指定错误页面等。

```
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8" %>  
<%@ page import="java.util.*, java.text.*" %>  
​  
<%@ page errorPage="/error.jsp" %>  
<%@ page isErrorPage="true" %>  
​  
<%@ page session="true" %>  
<%@ page buffer="8kb" %>  
<%@ page autoFlush="true" %>  
<%@ page isThreadSafe="true" %>
```

**include 指令**：用于在当前页面中包含另一个文件的内容，这种包含是在编译时进行的，称为**静态包含**。

```
<%-- 包含页面头部 --%>  
<%@ include file="/common/header.jsp" %>  
​  
<%-- 页面主要内容 --%>  
<div class="content">  
    <h2>主要内容区域</h2>  
</div>  
​  
<%-- 包含页面底部 --%>  
<%@ include file="/common/footer.jsp" %>
```

**taglib 指令**：用于引入标签库（如 JSTL），详见


## 3.4 JSP 内置对象

JSP 提供了 **9 个内置对象**，可以在脚本和表达式中直接使用，无需提前声明。

1. request 对象

`request` 对应 `HttpServletRequest`，用于获取请求信息（请求方式、请求头、请求参数等），也可以通过 `setAttribute()` 设置属性，在转发后的页面中获取。

```
<%  
    String method = request.getMethod();  
    String uri = request.getRequestURI();  
    String userAgent = request.getHeader("User-Agent");  
​  
    // 获取请求参数  
    String username = request.getParameter("username");  
​  
    // 设置属性，可以在转发后的页面获取  
    request.setAttribute("message", "来自请求的属性");  
%>  
<p>请求方式：<%= method %></p>  
<p>请求 URI：<%= uri %></p>
```

2. response 对象

`response` 对应 `HttpServletResponse`，用于设置响应信息（内容类型、响应头、状态码、重定向等）。

```
<%  
    // 设置响应类型  
    response.setContentType("text/html;charset=UTF-8");  
    // 添加响应头  
    response.setHeader("Refresh", "5;url=index.jsp");  
    // response.sendError(HttpServletResponse.SC_NOT_FOUND, "页面不存在");  
%>  
<p>5 秒后将自动跳转到首页</p>
```

3. session 对象

`session` 对应 `HttpSession`，用于管理用户会话，可以在多个请求之间保存用户状态。JSP 中 `session` 已是内置对象，可直接调用其方法（默认由 `page` 指令的 `session="true"` 开启）。

```
<%  
    // 获取 Session 中的属性  
    String username = (String) session.getAttribute("username");  
    // 设置 Session 属性  
    session.setAttribute("lastAccess", new java.util.Date());  
    // 获取 Session ID  
    String sessionId = session.getId();  
%>  
<p>Session ID：<%= sessionId %></p>  
<p>用户名：<%= username != null ? username : "未登录" %></p>
```

4. application 对象

`application` 对应 `ServletContext`，代表整个 Web 应用，所有用户共享同一个 `application` 对象，常用于读取应用初始化参数、获取真实路径以及存放全局共享数据。

```
<%  
    // 获取应用初始化参数  
    String adminEmail = application.getInitParameter("adminEmail");  
    // 获取应用的真实路径  
    String realPath = application.getRealPath("/");  
    // 设置应用级属性（所有用户共享，注意并发同步）  
    synchronized (application) {  
        Integer count = (Integer) application.getAttribute("visitCount");  
        if (count == null) {  
            count = 0;  
        }  
        application.setAttribute("visitCount", count + 1);  
    }  
%>  
<p>应用路径：<%= realPath %></p>  
<p>管理员邮箱：<%= adminEmail %></p>  
<p>总访问次数：<%= application.getAttribute("visitCount") %></p>
```

5. out 对象

`out` 对应 `JspWriter`，用于向客户端输出内容，并可以查看缓冲区状态。

```
<%  
    out.println("<h3>使用 out 对象输出</h3>");  
    int bufferSize = out.getBufferSize();  
    int remaining = out.getRemaining();  
%>  
<p>缓冲区大小：<%= bufferSize %></p>  
<p>剩余空间：<%= remaining %></p>
```

6. pageContext 对象

`pageContext` 对应 `PageContext`，提供对 JSP 页面所有对象和命名空间的访问，可以获取其他内置对象，也能在四个作用域中存取属性。

```
<%  
    // 通过 pageContext 获取其他内置对象  
    ServletRequest req = pageContext.getRequest();  
    ServletResponse res = pageContext.getResponse();  
    HttpSession sess = pageContext.getSession();  
    ServletContext app = pageContext.getServletContext();  
​  
    // 在不同作用域中存取属性  
    pageContext.setAttribute("message", "page 作用域", PageContext.PAGE_SCOPE);  
    pageContext.setAttribute("message", "request 作用域", PageContext.REQUEST_SCOPE);  
    pageContext.setAttribute("message", "session 作用域", PageContext.SESSION_SCOPE);  
    pageContext.setAttribute("message", "application 作用域", PageContext.APPLICATION_SCOPE);  
​  
    // 查找属性（按 page → request → session → application 顺序）  
    Object msg = pageContext.findAttribute("message");  
%>
```

7. config 对象

`config` 对应 `ServletConfig`，包含 Servlet 的配置信息，可获取初始化参数和 Servlet 名称。

```
<%  
    // 获取 Servlet 初始化参数  
    String param = config.getInitParameter("paramName");  
    // 获取 Servlet 名称  
    String servletName = config.getServletName();  
%>  
<p>Servlet 名称：<%= servletName %></p>
```

8. page 对象

`page` 代表当前 JSP 页面实例，相当于 Java 中的 `this`，实际开发中很少使用。

```
<%  
    Object currentPage = page;  
%>
```

9.exception 对象

`exception` 对应 `Throwable`，仅在错误页面（`<%@ page isErrorPage="true" %>`）中可用，代表未捕获的异常，常用于展示错误信息。

```
<%@ page isErrorPage="true" %>  
<%  
    String errorMessage = exception.getMessage();  
    exception.printStackTrace(new java.io.PrintWriter(out));  
%>  
<h3>发生错误：</h3>  
<p><%= errorMessage %></p>
```

# 四、EL 和 JSTL

## 4.1 为什么需要 EL 和 JSTL？

传统 JSP 页面中常混杂大量 Java 脚本：

<%  
    User user = (User) request.getAttribute("user");  
    if (user != null) {  
%>  
<p>用户名：<%= user.getName() %></p>  
<%  
    }  
%>

这种写法存在明显问题：**页面中混杂大量 Java 代码，难以维护，美工人员看不懂，开发人员也觉得繁琐**。EL（Expression Language）和 JSTL（JSP Standard Tag Library）的出现，就是为了让 JSP 页面回归视图本职，彻底消除页面中的 Java 脚本。

|技术|作用|优势|
|---|---|---|
|EL|简化数据访问|无需类型转换，自动处理 null 值，简洁直观|
|JSTL|替代 Java 脚本|标签化逻辑，页面更干净，易于维护|

> **黄金法则**：JSP 页面中不应该出现任何 Java 脚本（`<% %>`、`<%= %>`、`<%! %>`），所有动态内容都应该通过 EL 和 JSTL 实现。这不仅使页面更美观，也让前后端分工更清晰。

## 4.2 EL 表达式基础

EL（表达式语言）提供了一种简洁的方式来访问 Java 数据，语法为：`${表达式}`。

### 1) 基本语法示例

假设 Servlet 中设置了以下属性：

// Servlet 中的代码  
request.setAttribute("username", "张三");  
session.setAttribute("age", 25);  
application.setAttribute("company", "XX 科技");

在 JSP 中就可以这样获取：

<p>用户名：${username}</p> <%-- 输出：张三 --%>  
<p>年龄：${age}</p>       <%-- 输出：25 --%>  
<p>公司：${company}</p>   <%-- 输出：XX科技 --%>

EL 会自动从 `page`、`request`、`session`、`application` 四个作用域中查找属性，无需指定从哪个作用域获取。

### 2) 访问 JavaBean 属性

public class User {  
    private String name;  
    private int age;  
    // getter/setter 省略  
}  
​  
User user = new User();  
user.setName("李四");  
user.setAge(30);  
request.setAttribute("user", user);

<p>姓名：${user.name}</p> <%-- 相当于 user.getName() --%>  
<p>年龄：${user.age}</p>  <%-- 相当于 user.getAge() --%>

### 3) 访问集合元素

// Servlet 中存入 List 和 Map  
List<String> cities = Arrays.asList("北京", "上海", "广州");  
​  
Map<String, Object> map = new HashMap<>();  
map.put("key 1", "value 1");  
map.put("key 2", "value 2");  
​  
request.setAttribute("cityList", cities);  
request.setAttribute("dataMap", map);

<%-- 访问List --%>  
<p>第一个城市：${cityList[0]}</p> <%-- 输出：北京 --%>  
​  
<%-- 访问Map --%>  
<p>key 1 的值：${dataMap.key 1}</p>     <%-- 输出：value1 --%>  
<p>key 2 的值：${dataMap["key 2"]}</p>  <%-- 输出：value2 --%>

### 4) EL 内置对象

EL 提供了 11 个内置对象，最常用的有：

|内置对象|作用|示例|
|---|---|---|
|`param`|获取请求参数|`${param.username}`|
|`paramValues`|获取多值参数|`${paramValues.hobby[0]}`|
|`requestScope`|获取 request 属性|`${requestScope.user}`|
|`sessionScope`|获取 session 属性|`${sessionScope.cart}`|
|`applicationScope`|获取 application 属性|`${applicationScope.count}`|
|`header`|获取请求头|`${header["User-Agent"]}`|
|`cookie`|获取 Cookie|`${cookie.JSESSIONID.value}`|

<%-- 获取URL参数：http://localhost/hello?name=admin --%>  
<p>参数 name：${param.name}</p>  
​  
<%-- 获取请求头 --%>  
<p>浏览器信息：${header["User-Agent"]}</p>  
​  
<%-- 指定作用域获取属性 --%>  
<p>request 中的用户：${requestScope.user.name}</p>  
<p>session 中的购物车：${sessionScope.cart.total}</p>

### 5) EL 运算符

EL 支持常用的算术、关系和逻辑运算符：

<%-- 算术运算 --%>  
<p>10 + 5 = ${10 + 5}</p> <%-- 15 --%>  
​  
<%-- 关系运算 --%>  
<p>10 > 5 = ${10 > 5}</p> <%-- true --%>  
<p>是否相等：${username == 'admin'}</p>  
<p>是否为空：${empty userList}</p> <%-- 判断是否为null或空集合 --%>  
​  
<%-- 条件运算（三目运算符） --%>  
<p>${empty user ? '游客' : user.name}</p>

## 4.3 JSTL 标签库

JSTL 是一组标准标签，用于替代 JSP 中的 Java 代码。使用前需要引入标签库。

4.3.1 引入 JSTL

在 JSP 页面顶部添加：

<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>

如果是 Maven 项目，需要在 `pom.xml` 中添加依赖：

<dependency>  
    <groupId>javax.servlet</groupId>  
    <artifactId>jstl</artifactId>  
    <version>1.2</version>  
</dependency>

4.3.1 核心标签
1.`<c:out>` 输出

用于输出变量值，可以避免 XSS 攻击（自动转义 HTML）：

<%-- 传统方式 --%>  
<%= request.getAttribute("username") %>  
​  
<%-- JSTL方式 --%>  
<c:out value="${username}" default="游客" />  
​  
<%-- 转义HTML示例 --%>  
<c:out value="${content}" escapeXml="true" />

2.`<c:set>` 和 `<c:remove>`

设置和移除变量：

<%-- 设置变量 --%>  
<c:set var="score" value="85" scope="request" />  
​  
<%-- 设置JavaBean属性 --%>  
<c:set target="${user}" property="name" value="王五" />  
​  
<%-- 移除变量 --%>  
<c:remove var="score" scope="request" />

3.`<c:if>` 条件判断

<c:set var="age" value="20" />  
<c:if test="${age >= 18}">  
    <p>成年人</p>  
</c:if>  
<%-- 没有else，需要配合<c:choose>实现多分支 --%>

4.`<c:choose>` 多分支判断

相当于 Java 中的 `if-else if-else`：

<c:set var="score" value="85" />  
<c:choose>  
    <c:when test="${score >= 90}"><p>优秀</p></c:when>  
    <c:when test="${score >= 75}"><p>良好</p></c:when>  
    <c:when test="${score >= 60}"><p>及格</p></c:when>  
    <c:otherwise><p>不及格</p></c:otherwise>  
</c:choose>

5.`<c:forEach>` 循环遍历

最常用的标签，用于遍历数组、集合、Map 等：

<% // Servlet 中准备数据  
   List<String> names = Arrays.asList("张三", "李四", "王五");  
   request.setAttribute("nameList", names);  
​  
   Map<String, Object> map = new HashMap<>();  
   map.put("k 1", "v 1");  
   map.put("k 2", "v 2");  
   request.setAttribute("dataMap", map);  
%>  
​  
<%-- 遍历List --%>  
<ul>  
    <c:forEach items="${nameList}" var="name" varStatus="status">  
        <li>${status.index + 1}. ${name}</li> <%-- 输出序号和姓名 --%>  
    </c:forEach>  
</ul>  
​  
<%-- 遍历Map --%>  
<table border="1">  
    <c:forEach items="${dataMap}" var="entry">  
        <tr><td>${entry.key}</td><td>${entry.value}</td></tr>  
    </c:forEach>  
</table>  
​  
<%-- 指定范围循环 --%>  
<c:forEach begin="1" end="10" step="2" var="i">  
    <p>${i}</p> <%-- 输出：1,3,5,7,9 --%>  
</c:forEach>

6.`<c:url>` 和 `<c:param>`

用于生成 URL，自动处理重写和转义：

<%-- 生成带参数的URL --%>  
<c:url value="/user/detail" var="userUrl">  
    <c:param name="id" value="1001" />  
    <c:param name="type" value="vip" />  
</c:url>  
​  
<a href="${userUrl}">用户详情</a>  
<%-- 生成的URL：/项目名/user/detail?id=1001&type=vip --%>

# 六、过滤器与监听器基础

过滤器和监听器是 Servlet 规范中的重要组件，它们能够在请求处理的不同阶段介入，实现横切关注点的功能。

## 6.1 过滤器（Filter）

过滤器是一种可以在请求到达 Servlet 之前，以及在响应返回客户端之前进行拦截处理的组件。它非常适合实现日志记录、编码设置、权限验证等横切关注点。

### 1) Filter 接口

所有过滤器都必须实现 `Filter` 接口（Tomcat 10+ 为 `jakarta.servlet.Filter`，旧版为 `javax.servlet.Filter`），该接口包含三个方法：

public interface Filter {  
    // 初始化方法，在 Web 应用启动时调用  
    default public void init(FilterConfig filterConfig) throws ServletException {}  
​  
    // 过滤方法，每次请求都会调用  
    public void doFilter(ServletRequest request, ServletResponse response,  
                         FilterChain chain) throws IOException, ServletException;  
​  
    // 销毁方法，在 Web 应用关闭时调用  
    default public void destroy() {}  
}

### 2) 字符编码过滤器示例

这是最常见的过滤器之一，用于统一设置请求和响应的编码：

@WebFilter("/*") // 过滤所有请求  
public class EncodingFilter implements Filter {  
    private String encoding = "UTF-8";  
​  
    @Override  
    public void init(FilterConfig filterConfig) throws ServletException {  
        // 从配置参数中获取编码设置  
        String paramEncoding = filterConfig.getInitParameter("encoding");  
        if (paramEncoding != null && !paramEncoding.isEmpty()) {  
            encoding = paramEncoding;  
        }  
        System.out.println("EncodingFilter 初始化，使用编码：" + encoding);  
    }  
​  
    @Override  
    public void doFilter(ServletRequest request, ServletResponse response,  
                         FilterChain chain) throws IOException, ServletException {  
​  
        // 设置请求编码  
        request.setCharacterEncoding(encoding);  
        // 设置响应编码  
        response.setContentType("text/html;charset=" + encoding);  
        // 继续执行过滤器链  
        chain.doFilter(request, response);  
        System.out.println("请求处理完成，响应已返回");  
    }  
​  
    @Override  
    public void destroy() {  
        System.out.println("EncodingFilter 销毁");  
    }  
}

> 注：在类的上方标 `@WebFilter("/*")` 表示过滤所有请求；如果不用注解，也可以使用 `web.xml` 配置。

### 3) 登录验证过滤器示例

检查用户是否已登录，未登录则跳转到登录页：

@WebFilter("/admin/*") // 只过滤/admin 路径下的请求  
public class LoginFilter implements Filter {  
    private static final Set<String> EXCLUDED_PATHS = new HashSet<>();  
​  
    @Override  
    public void init(FilterConfig filterConfig) throws ServletException {  
        // 排除登录相关路径  
        EXCLUDED_PATHS.add("/admin/login");  
        EXCLUDED_PATHS.add("/admin/login.jsp");  
        EXCLUDED_PATHS.add("/admin/css/");  
        EXCLUDED_PATHS.add("/admin/js/");  
    }  
​  
    @Override  
    public void doFilter(ServletRequest request, ServletResponse response,  
                         FilterChain chain) throws IOException, ServletException {  
​  
        HttpServletRequest req = (HttpServletRequest) request;  
        HttpServletResponse resp = (HttpServletResponse) response;  
        String path = req.getRequestURI().substring(req.getContextPath().length());  
​  
        // 检查是否为排除路径  
        for (String excludedPath : EXCLUDED_PATHS) {  
            if (path.startsWith(excludedPath)) {  
                chain.doFilter(request, response);  
                return;  
            }  
        }  
​  
        // 检查 Session 中是否有用户信息  
        HttpSession session = req.getSession(false);  
        if (session == null || session.getAttribute("user") == null) {  
            // 未登录，跳转到登录页  
            req.setAttribute("message", "请先登录");  
            req.getRequestDispatcher("/admin/login.jsp").forward(req, resp);  
            return;  
        }  
​  
        // 已登录，继续执行  
        chain.doFilter(request, response);  
    }  
​  
    @Override  
    public void destroy() {  
        EXCLUDED_PATHS.clear();  
    }  
}

## 6.2 监听器（Listener）

监听器用于监听 Web 应用中的事件，包括应用启动关闭、Session 创建销毁、属性变化等。它可以实现统计在线人数、加载配置文件等功能。

### 1) ServletContextListener

最常用的监听器，在 Web 应用启动和关闭时触发：

@WebListener  
public class AppContextListener implements ServletContextListener {  
​  
    @Override  
    public void contextInitialized(ServletContextEvent sce) {  
        ServletContext context = sce.getServletContext();  
        System.out.println("=== Web 应用启动 ===");  
        System.out.println("服务器信息：" + context.getServerInfo());  
        System.out.println("应用上下文路径：" + context.getContextPath());  
​  
        // 加载配置文件  
        String configLocation = context.getInitParameter("configLocation");  
        if (configLocation != null) {  
            try {  
                InputStream is = context.getResourceAsStream(configLocation);  
                Properties props = new Properties();  
                props.load(is);  
                // 将配置存入 application 作用域  
                context.setAttribute("config", props);  
                System.out.println("配置文件加载成功");  
            } catch (Exception e) {  
                e.printStackTrace();  
            }  
        }  
​  
        // 初始化数据库连接池  
        try {  
            Class.forName("com.mysql.cj.jdbc.Driver");  
            System.out.println("数据库驱动加载成功");  
        } catch (ClassNotFoundException e) {  
            e.printStackTrace();  
        }  
​  
        // 设置应用启动时间  
        context.setAttribute("startTime", new Date());  
    }  
​  
    @Override  
    public void contextDestroyed(ServletContextEvent sce) {  
        System.out.println("=== Web 应用关闭 ===");  
        ServletContext context = sce.getServletContext();  
        Date startTime = (Date) context.getAttribute("startTime");  
        System.out.println("应用运行时长：" +  
                (new Date().getTime() - startTime.getTime()) / 1000 + "秒");  
        // 关闭数据库连接池等资源  
    }  
}

### 2) HttpSessionListener

用于监听 Session 的创建和销毁，常用于实现在线人数统计：

@WebListener  
public class OnlineUserListener implements HttpSessionListener {  
    // 在线人数计数器  
    private static int onlineCount = 0;  
​  
    @Override  
    public void sessionCreated(HttpSessionEvent se) {  
        // Session 创建时在线人数加 1  
        onlineCount++;  
        HttpSession session = se.getSession();  
        ServletContext context = session.getServletContext();  
        // 将在线人数存入 application 作用域  
        context.setAttribute("onlineCount", onlineCount);  
        System.out.println("Session 创建，ID：" + session.getId());  
        System.out.println("当前在线人数：" + onlineCount);  
    }  
​  
    @Override  
    public void sessionDestroyed(HttpSessionEvent se) {  
        // Session 销毁时在线人数减 1  
        onlineCount--;  
        HttpSession session = se.getSession();  
        ServletContext context = session.getServletContext();  
        context.setAttribute("onlineCount", Math.max(onlineCount, 0));  
        System.out.println("Session 销毁，ID：" + session.getId());  
        System.out.println("当前在线人数：" + onlineCount);  
    }  
}

### 3) ServletRequestListener

监听每个请求的创建和销毁，可以记录请求日志：

@WebListener  
public class RequestLogListener implements ServletRequestListener {  
​  
    @Override  
    public void requestInitialized(ServletRequestEvent sre) {  
        HttpServletRequest request = (HttpServletRequest) sre.getServletRequest();  
        // 记录请求开始时间  
        long startTime = System.currentTimeMillis();  
        request.setAttribute("startTime", startTime);  
​  
        String remoteAddr = request.getRemoteAddr();  
        String requestURI = request.getRequestURI();  
        String method = request.getMethod();  
​  
        System.out.println("[" + new Date() + "] 请求开始：" +  
                method + " " + requestURI + " 来自：" + remoteAddr);  
    }  
​  
    @Override  
    public void requestDestroyed(ServletRequestEvent sre) {  
        HttpServletRequest request = (HttpServletRequest) sre.getServletRequest();  
        Long startTime = (Long) request.getAttribute("startTime");  
        if (startTime != null) {  
            long duration = System.currentTimeMillis() - startTime;  
            System.out.println("[" + new Date() + "] 请求结束，耗时：" + duration + "ms");  
        }  
    }  
}