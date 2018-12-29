# ASP.NET CORE 使用NLog集成日志至Elasticsearch

文章主要展示如何在 Asp.Net Core 框架中对接日志至 Elasticsearch 。
## 软件环境
* Elasticsearc 5.x/6.x
* Asp.Net Core 2.x
* NLog 4.5.x
* NLog.Web.AspNetCore 4.7.0
* NLog.Targets.ElasticSearch 5.0.0

## 项目接入教程
### 1. 接入日志种类
* 请求日志  
  一般情况，我们需要将请求日志拆分开，独立一个索引进行展示，并方便查看应用请求情况与各种数据分析，如：接口请求耗时、接口错误率等接口调用情况分析。
* 通用日志  
  为方便日志分析，我们将所有日志统一打印至一个索引，并通过不同的日志级别进行区分，用户可方便根据相关内容查询所有日志。

### 2. 接入步骤
#### 2.1 使用NLog作为项目日志组件
可参考 **[官方文档](https://github.com/NLog/NLog.Web/wiki/Getting-started-with-ASP.NET-Core-2)**

#### 2.2 使用NLog.Targets.ElasticSearch将日志写入Elasticsearch
(1) 项目组件中添加包引用：
``` bash
Install-Package NLog.Targets.ElasticSearch
```
(2) 在nlog.config文件中添加如下节点
``` xml
<!-- 注意在此添加所需要引用的组件 -->
<extensions>
  <add assembly="NLog.Web.AspNetCore"/>
  <add assembly="NLog.Targets.ElasticSearch"/>
</extensions>
<!-- 添加日志写入目标节点 -->
<targets>
  <!-- 请求日志写入规则 -->
  <target name="requestLog" xsi:type="BufferingWrapper" flushTimeout="5000">
    <target xsi:type="ElasticSearch"
        name="ElasticSearchTarget"
        uri="http://{elastic-host}:9200"
        includeAllProperties ="true"
        index="zac-{servicename}-requestlog-${date:format=yyyy.MM.dd}">
      <field name="user" layout="${aspnet-user-identity}"/>
      <field name="host" layout="${machinename}"/>
      <field name="usergent" layout="${aspnet-request-useragent}"/>
      <field name="requestTime" layout="${longdate}"/>
    </target>
  </target>
  <!-- 通用日志写入规则 -->
  <target name="log" xsi:type="BufferingWrapper" flushTimeout="5000">
    <target xsi:type="ElasticSearch"
        name="ElasticSearchTarget"
        uri="http://{elastic-host}:9200"
        index="zac-{servicename}-log-${date:format=yyyy.MM.dd}">
      <field name="host" layout="${machinename}"/>
      <field name="user" layout="${aspnet-user-identity}"/>
    </target>
  </target>
</targets>
<!-- 指定规则写入目标日志 -->
<rules>
  <logger name="*" writeTo="requestLog">
    <filters>
      <when condition="contains('${message}','api/health')" action="IgnoreFinal" />
      <when condition="!contains('${message}','[request]')" action="Ignore" />
      <when condition="contains('${message}','[request]')" action="LogFinal" />
    </filters>
  </logger>
  <!-- 过滤微软默认日志 -->
  <logger name="Microsoft.*" maxLevel="Info" final="true" />
  <logger name="*" writeTo="log" />
</rules>
```
(3) 添加请求日志中间件
* 添加 RequestLogMiddleware.cs
  ``` csharp
  /// <summary>
  ///     请求日志中间件
  /// </summary>
  public class RequestLogMiddleware
  {
      private readonly ILogger _logger;
      private readonly RequestDelegate _next;

      /// <inheritdoc />
      public RequestLogMiddleware(RequestDelegate next, ILogger<RequestLogMiddleware> logger)
      {
          _next = next;
          _logger = logger;
      }

      /// <summary>
      /// 读取请求内容
      /// </summary>
      private async Task<string> FormatRequest(HttpRequest request)
      {
          var body = request.Body;
          request.EnableRewind();

          var buffer = new byte[Convert.ToInt32(request.ContentLength)];
          await request.Body.ReadAsync(buffer, 0, buffer.Length);
          var bodyAsText = Encoding.UTF8.GetString(buffer);
          request.Body = body;

          return bodyAsText;
      }

      /// <summary>
      /// 读取输出内容
      /// </summary>
      private async Task<string> FormatResponse(HttpResponse response)
      {
          response.Body.Seek(0, SeekOrigin.Begin);
          var bodyAsText = await new StreamReader(response.Body).ReadToEndAsync();
          response.Body.Seek(0, SeekOrigin.Begin);

          return bodyAsText;
      }

      /// <summary>
      ///     调用方法
      /// </summary>
      public async Task Invoke(HttpContext context)
      {
          var stopwatch = Stopwatch.StartNew();
          await _next(context);
          stopwatch.Stop();

          _logger.LogInformation(
              "[request] {ipAddress} {duration} {method} {statusCode} {requestUrl}",
              context.Connection.RemoteIpAddress.ToString(),
              $"{stopwatch.ElapsedMilliseconds.ToString()} ms",
              context.Request.Method,
              context.Response.StatusCode.ToString(),
              UriHelper.GetDisplayUrl(context.Request));
      }
  }
  /// <summary>
  ///     请求处理中间件拓展
  /// </summary>
  public static class RequestLogMiddlewareExtensions
  {
      /// <summary>
      /// before calling .UseStaticFiles method.
      /// </summary>
      public static IApplicationBuilder UseRequestLog(this IApplicationBuilder app)
      {
          return app.UseMiddleware<RequestLogMiddleware>();
      }
  }
  ```
* 在Startup.cs中启用请求日志中间件
  ``` csharp
  public void Configure(IApplicationBuilder app, IHostingEnvironment env)
  {
      // 添加至app.UseMvc()前
      app.UseRequestLog();
  }
  ```
以上步骤完成后，启动项目日志则写入到Elasticsearch。

### 3 在kibana后台配置查看面板
#### 3.1 登录kibana后台，创建该服务索引用于查看请求、通用日志
打开菜单：Management --> Index Patterns --> Create index pattern 按照指引操作即可！
#### 3.2 在发现也配置查看面板
1. 打开菜单：Discover --> 选择自己新加的Index 
2. 从左侧列表添加需要展示的列
3. 保存并重命名为自己服务有意义的名称