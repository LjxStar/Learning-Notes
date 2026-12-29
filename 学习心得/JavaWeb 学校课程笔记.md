一、绪论
1.1 web 技术的演进
Java Web 技术从 1990 年代至今经历了四个阶段：Web 1.0 的静态页面只能展示固定内容；Web 1.5 时代 JSP/Servlet 实现服务器端动态生成 HTML；Web 2.0 借助 AJAX 实现页面局部刷新，大幅提升用户体验；现代 Web 则走向前后端分
离，前端框架负责渲染，后端只提供 JSON 数据 API。

| 时期                   | 前端技术                     | 后端技术              | 交互方式        | 核心特点                                       |
| -------------------- | ------------------------ | ----------------- | ----------- | ------------------------------------------ |
| **Web 1.0（1990 年代）** | 静态 HTML                  | 无                 | 页面跳转        | 只读、静态，内容固定，每次交互都要刷新整个页面，本质是“只读型”信息展示       |
| **Web 1.5（2000 年代）** | HTML + 少量 JS             | JSP / Servlet     | 表单提交刷新      | 服务器动态生成 HTML，可实现个性化内容；但每次请求仍刷新整页，用户体验有限    |
| **Web 2.0（2010 年代）** | HTML / CSS / JS + jQuery | Spring MVC        | AJAX 局部刷新   | 异步交互、RIA；页面无需整体重载即可与服务器通信，前端逻辑逐渐重要         |
| **现代 Web（至今）**       | Vue / React / Angular    | Spring Boot / 微服务 | API 接口、JSON | 前后端分离、SPA；前端负责页面渲染，后端只提供 JSON 数据接口，可独立开发部署 |
虽然 JSP/Servlet 技术发展较早，但学习 JSP 和 Servlet 技术仍有其一定的价值。

二、Servlet 核心技术与生命周期

Servlet 是 Java Web 开发的基石，它是一种运行在服务器端的 Java 程序，专门用于处理客户端请求并生成动态响应

2.1 什么是 Servlet ？
Servlet 本质上是一个 Java 类，它遵循特定的规范，能够接收 HTTP 请求、处理业务逻辑、并返回 HTTP 响应。下图显示了 Servlet 在 Web 应用程序中的位置：

![[Pasted image 20261229102151.png]]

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

在这个例子中， @WebServlet("/hello") 注解将 Servlet 映射到"/hello"路径。当用户访问`http://localhost:8080/项目名/hello` 时，容器的请求，doGet 方法就会被执行。

2.2 Servlet 的生命周期
Servlet 生命周期可被定义为从创建直到毁灭的整个过程。以下是 Servlet 遵循的过程：

- Servlet 初始化后调用 **init ()** 方法。
- Servlet 调用 **service()** 方法来处理客户端的请求。
- Servlet 销毁前调用 **destroy()** 方法。
- Servlet 由 JVM 的垃圾回收器进行垃圾回收。

2.2.1