---
title: Spring MVC 深度解析：请求处理流程与拦截器
date: 2026-06-17 14:00:00
tags:
  - Spring MVC
  - DispatcherServlet
  - 拦截器
  - 面试
categories:
  - Java 进阶之路
---

> 本文是「Java 进阶之路」系列的一部分，聚焦实战与面试。以下示例基于 **Spring Framework 6 / Spring Boot 3**（使用 `jakarta.servlet.*` 与 `jakarta.validation.*` 命名空间）。

<!-- more -->

## 15.1 请求处理全流程（DispatcherServlet 源码）

```text
客户端 HTTP 请求
    │
    ▼
Servlet 容器（Tomcat / Jetty / Undertow）
    │
    ▼
Filter 过滤器链（doFilter）
    │
    ▼
DispatcherServlet.doDispatch()  ← 前端控制器核心入口
    │
    ├── 1. getHandler(processedRequest) → 返回 HandlerExecutionChain（目标 Handler + 匹配的拦截器链）
    │      └── HandlerMapping（如 RequestMappingHandlerMapping）
    │          容器启动阶段已扫描 @RequestMapping 注册进 MappingRegistry，请求期直接查表匹配 URL 与 HTTP 方法
    │
    ├── 2. getHandlerAdapter(mappedHandler.getHandler()) → 找到支持执行该 Handler 的适配器
    │      └── HandlerAdapter（如 RequestMappingHandlerAdapter）
    │
    ├── 3. mappedHandler.applyPreHandle() → 正序执行拦截器 preHandle()
    │      └── 任意一个返回 false：立即倒序触发已通过拦截器的 afterCompletion() 并结束请求
    │
    ├── 4. ha.handle() → 执行 Handler（Controller 目标方法），返回 ModelAndView（REST 接口返回 null）
    │      ├── 参数解析：HandlerMethodArgumentResolver
    │      │   ├── @RequestParam  → RequestParamMethodArgumentResolver
    │      │   ├── @PathVariable  → PathVariableMethodArgumentResolver
    │      │   ├── @RequestBody   → RequestResponseBodyMethodProcessor（委托 HttpMessageConverter 反序列化）
    │      │   └── 自定义参数解析器
    │      └── 返回值处理：HandlerMethodReturnValueHandler
    │          ├── @ResponseBody / @RestController → RequestResponseBodyMethodProcessor（JSON 序列化直写响应流）
    │          └── 普通视图名 / ModelAndView → 交由后续视图渲染
    │
    ├── 5. mappedHandler.applyPostHandle() → 倒序执行拦截器 postHandle()
    │      （注意：若第 4 步抛出异常，此步跳过，直接进入 processDispatchResult）
    │
    └── 6. processDispatchResult() → 统一异常处理、视图渲染与收尾
           ├── 6.1 若发生异常 → processHandlerException() 调用 HandlerExceptionResolver 链
           │       （如 ExceptionHandlerExceptionResolver 触发 @ControllerAdvice / @ExceptionHandler）
           ├── 6.2 若 mv != null 且未标记已处理 → render() 通过 ViewResolver 解析并渲染视图
           └── 6.3 mappedHandler.triggerAfterCompletion() → 倒序执行所有 preHandle 返回 true 的拦截器 afterCompletion()
```

---

## 15.2 HandlerMapping 与 HandlerAdapter

Spring MVC 通过 **`HandlerMapping`**（路由查找）与 **`HandlerAdapter`**（统一调用）的解耦，支持在同一个 `DispatcherServlet` 中无缝兼容注解 Controller、静态资源、函数式端点等多种处理器。

### 15.2.1 常见组件映射关系

| HandlerMapping 实现 | 负责映射的 Handler 类型 | 对应的 HandlerAdapter | 典型场景 |
|---------------------|------------------------|----------------------|----------|
| `RequestMappingHandlerMapping` | `HandlerMethod`（`@RequestMapping` 标注的方法） | `RequestMappingHandlerAdapter` | 日常绝大多数 REST API / MVC Controller |
| `SimpleUrlHandlerMapping` | `ResourceHttpRequestHandler` / `HttpRequestHandler` | `HttpRequestHandlerAdapter` | 静态资源（`/static/**`）、自定义原始 HTTP 处理器 |
| `BeanNameUrlHandlerMapping` | 实现 `Controller` 接口的旧式 Bean | `SimpleControllerHandlerAdapter` | 传统 Spring MVC 兼容场景 |
| `RouterFunctionMapping` | `HandlerFunction`（Spring MVC.fn） | `HandlerFunctionAdapter` | 函数式路由风格接口 |

### 15.2.2 为什么需要 `HandlerAdapter`？（适配器模式）

不同处理器的方法签名、参数绑定方式与返回值完全不同（例如 `HandlerMethod` 需要通过反射配合参数解析器调用，而 `HttpRequestHandler` 直接调用 `handleRequest(req, resp)`）。`DispatcherServlet` 不关心具体 Handler 类型，只面向 `HandlerAdapter` 接口编程：

```java
// HandlerAdapter 核心契约（简化展示）
public interface HandlerAdapter {
    boolean supports(Object handler); // 判断当前适配器是否支持该 Handler
    ModelAndView handle(HttpServletRequest request,
                        HttpServletResponse response,
                        Object handler) throws Exception;
}
```

每当新增一种 Handler 类型，只需新增对应的 `HandlerMapping` 与 `HandlerAdapter`，无需改动 `DispatcherServlet` 核心代码，完美符合开闭原则（OCP）。

---

## 15.3 参数解析器与返回值处理器

### 15.3.1 常见参数绑定注解

```java
import jakarta.validation.Valid;
import java.util.List;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestHeader;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    // @RequestParam：查询参数（Query String）
    @GetMapping
    public List<User> searchUsers(@RequestParam String name,
                                  @RequestParam(defaultValue = "1") int page) {
        return userService.search(name, page);
    }

    // @PathVariable：URL 路径参数
    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }

    // @RequestBody：读取请求体并经 HttpMessageConverter 反序列化为对象
    @PostMapping
    public User createUser(@RequestBody @Valid UserDTO userDTO) {
        return userService.create(userDTO);
    }

    // @RequestHeader：读取指定 HTTP 请求头
    @GetMapping("/current")
    public String currentToken(@RequestHeader("Authorization") String token) {
        return token;
    }

    // @ModelAttribute（表单/查询参数绑定为对象，可省略注解）
    @PostMapping("/form")
    public User submitForm(UserDTO userDTO) {
        return userService.create(userDTO);
    }
}
```

### 15.3.2 自定义参数解析器（`HandlerMethodArgumentResolver`）

当多个接口都需要获取当前登录用户时，可自定义 `@CurrentUser` 注解配合 `HandlerMethodArgumentResolver`，避免在每个 Controller 里重复解析 Token：

```java
import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;
import org.springframework.core.MethodParameter;
import org.springframework.stereotype.Component;
import org.springframework.web.bind.support.WebDataBinderFactory;
import org.springframework.web.context.request.NativeWebRequest;
import org.springframework.web.context.request.RequestAttributes;
import org.springframework.web.method.support.HandlerMethodArgumentResolver;
import org.springframework.web.method.support.ModelAndViewContainer;

@Target(ElementType.PARAMETER)
@Retention(RetentionPolicy.RUNTIME)
public @interface CurrentUser {}

@Component
public class CurrentUserArgumentResolver implements HandlerMethodArgumentResolver {

    @Override
    public boolean supportsParameter(MethodParameter parameter) {
        return parameter.hasParameterAnnotation(CurrentUser.class)
                && LoginUser.class.isAssignableFrom(parameter.getParameterType());
    }

    @Override
    public Object resolveArgument(MethodParameter parameter,
                                  ModelAndViewContainer mavContainer,
                                  NativeWebRequest webRequest,
                                  WebDataBinderFactory binderFactory) {
        // 从鉴权拦截器预先写入的请求属性中读取登录态
        return webRequest.getAttribute("LOGIN_USER", RequestAttributes.SCOPE_REQUEST);
    }
}
```

在 `WebMvcConfigurer` 中注册：

```java
@Configuration
public class ArgumentResolverConfig implements WebMvcConfigurer {
    private final CurrentUserArgumentResolver currentUserArgumentResolver;

    public ArgumentResolverConfig(CurrentUserArgumentResolver currentUserArgumentResolver) {
        this.currentUserArgumentResolver = currentUserArgumentResolver;
    }

    @Override
    public void addArgumentResolvers(List<HandlerMethodArgumentResolver> resolvers) {
        resolvers.add(currentUserArgumentResolver);
    }
}
```

### 15.3.3 返回值处理器与 `HttpMessageConverter`

- **`HandlerMethodReturnValueHandler`**：负责把 Controller 方法的返回值转换为 HTTP 响应或 `ModelAndView`。例如 `RequestResponseBodyMethodProcessor` 同时实现了 `HandlerMethodArgumentResolver`（处理 `@RequestBody`）和 `HandlerMethodReturnValueHandler`（处理 `@ResponseBody`）。
- **`HttpMessageConverter`**：负责 HTTP 报文体（`InputStream`/`OutputStream`）与 Java 对象之间的双向转换。JSON 场景默认使用 Jackson 的 `MappingJackson2HttpMessageConverter`，根据请求的 `Content-Type`（反序列化）和 `Accept` 头（内容协商序列化）自动挑选转换器。
- 自定义返回值处理器可实现 `HandlerMethodReturnValueHandler` 并通过 `WebMvcConfigurer.addReturnValueHandlers()` 注册（若需统一包装 JSON 响应，通常更推荐使用 `ResponseBodyAdvice`）。

---

## 15.4 拦截器 vs 过滤器

### 15.4.1 核心对比

| 特性 | 过滤器（`jakarta.servlet.Filter`） | 拦截器（`HandlerInterceptor`） |
|------|------------------------------------|--------------------------------|
| 所属规范 | Servlet 规范（Boot 3 迁至 `jakarta.servlet.*`，Boot 2 为 `javax.servlet.*`） | Spring MVC 框架 |
| 触发位置 | `DispatcherServlet` 之前与之后（Servlet 容器层） | `DispatcherServlet.doDispatch()` 内部 |
| 作用范围 | 所有进入 Servlet 容器的请求（含静态资源、JSP、Servlet） | 匹配路径的所有进入 `DispatcherServlet` 的请求（**注意：配置 `/**` 时同样会拦截静态资源**，需通过 `excludePathPatterns` 放行或在 `preHandle` 中判断 `handler instanceof HandlerMethod`） |
| 注入 Spring Bean | **在 Spring Boot 中通过 `@Component` 或 `FilterRegistrationBean` 注册的 Filter 可以直接注入 Spring Bean**；仅传统原生 `web.xml`（未整合 Spring）中注册的 Filter 不能直接 `@Autowired` | 由 Spring 容器管理，可直接注入 Spring Bean（前提是通过容器注入拦截器实例，**不能 `new`**） |
| 访问上下文 | 仅能访问 `ServletRequest` / `ServletResponse` | 还能访问目标 `Handler`（如 `HandlerMethod` 上的自定义注解）和 `ModelAndView` |

### 15.4.2 过滤器与多拦截器的洋葱执行顺序

```text
请求进入
  → Filter1.doFilter() 前半段
    → Filter2.doFilter() 前半段
      → DispatcherServlet.doDispatch()
        → Interceptor1.preHandle()         [正序]
          → Interceptor2.preHandle()       [正序]
            → Controller 目标方法执行
          ← Interceptor2.postHandle()      [倒序，异常时跳过]
        ← Interceptor1.postHandle()        [倒序，异常时跳过]
        → processDispatchResult()          [异常处理 / 视图渲染]
          ← Interceptor2.afterCompletion() [倒序，仅 preHandle 返回 true 的执行]
        ← Interceptor1.afterCompletion()   [倒序]
    ← Filter2.doFilter() 后半段
  ← Filter1.doFilter() 后半段
响应返回
```

> **短路规则**：若 `Interceptor1.preHandle()` 返回 `true` 而 `Interceptor2.preHandle()` 返回 `false`，则 Controller 与所有 `postHandle()` 都不会执行，`Interceptor2.afterCompletion()` 也不会执行，但 **`Interceptor1.afterCompletion()` 仍会执行**以释放其申请的资源。

### 15.4.3 拦截器正确实现与注册（规避 `new` 导致的 NPE 经典坑）

```java
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.context.annotation.Configuration;
import org.springframework.stereotype.Component;
import org.springframework.web.method.HandlerMethod;
import org.springframework.web.servlet.HandlerInterceptor;
import org.springframework.web.servlet.ModelAndView;
import org.springframework.web.servlet.config.annotation.InterceptorRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Component
public class AuthInterceptor implements HandlerInterceptor {

    private final TokenService tokenService;

    public AuthInterceptor(TokenService tokenService) {
        this.tokenService = tokenService;
    }

    @Override
    public boolean preHandle(HttpServletRequest request,
                             HttpServletResponse response,
                             Object handler) {
        // 放行非 Controller 方法请求（如静态资源 ResourceHttpRequestHandler）
        if (!(handler instanceof HandlerMethod)) {
            return true;
        }
        String token = request.getHeader("Authorization");
        if (token == null || !tokenService.validate(token)) {
            response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
            return false; // 中断请求
        }
        return true;
    }

    @Override
    public void postHandle(HttpServletRequest request,
                           HttpServletResponse response,
                           Object handler,
                           ModelAndView modelAndView) {
        // Handler 执行后、视图渲染前逻辑
    }

    @Override
    public void afterCompletion(HttpServletRequest request,
                                HttpServletResponse response,
                                Object handler,
                                Exception ex) {
        // 清理 ThreadLocal 等资源（无论是否异常都会回调）
    }
}

@Configuration
public class WebConfig implements WebMvcConfigurer {

    private final AuthInterceptor authInterceptor;

    // 关键：注入由 Spring 托管的 Bean，切勿直接 new AuthInterceptor()，
    // 否则其内部的 tokenService 无法被注入，运行时会抛出 NullPointerException！
    public WebConfig(AuthInterceptor authInterceptor) {
        this.authInterceptor = authInterceptor;
    }

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(authInterceptor)
                .addPathPatterns("/api/**")
                .excludePathPatterns("/api/login", "/api/register", "/static/**");
    }
}
```

---

## 15.5 全局异常处理（@ControllerAdvice）

```java
import jakarta.validation.ConstraintViolationException;
import java.util.stream.Collectors;
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.validation.BindException;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.ResponseStatus;
import org.springframework.web.bind.annotation.RestControllerAdvice;

@Slf4j
@RestControllerAdvice // = @ControllerAdvice + @ResponseBody
public class GlobalExceptionHandler {

    /** 1. 业务异常（按需返回对应 HTTP 状态码，此处用 ResponseEntity 灵活控制） */
    @ExceptionHandler(BizException.class)
    public ResponseEntity<Result<Void>> handleBizException(BizException e) {
        log.warn("业务异常: code={}, msg={}", e.getCode(), e.getMessage());
        return ResponseEntity.status(HttpStatus.BAD_REQUEST)
                .body(Result.fail(e.getCode(), e.getMessage()));
    }

    /** 2. @RequestBody JSON 对象参数校验失败 */
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public Result<Void> handleMethodArgumentNotValid(MethodArgumentNotValidException e) {
        String message = e.getBindingResult().getFieldErrors().stream()
                .map(f -> f.getField() + ": " + f.getDefaultMessage())
                .collect(Collectors.joining(", "));
        return Result.fail(400, message);
    }

    /** 3. 表单 / Query 对象参数绑定校验失败 */
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    @ExceptionHandler(BindException.class)
    public Result<Void> handleBindException(BindException e) {
        String message = e.getBindingResult().getFieldErrors().stream()
                .map(f -> f.getField() + ": " + f.getDefaultMessage())
                .collect(Collectors.joining(", "));
        return Result.fail(400, message);
    }

    /** 4. 方法单参数校验失败（如 Controller 类标注 @Validated，方法参数标注 @Min/@NotBlank） */
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    @ExceptionHandler(ConstraintViolationException.class)
    public Result<Void> handleConstraintViolation(ConstraintViolationException e) {
        String message = e.getConstraintViolations().stream()
                .map(v -> v.getPropertyPath() + ": " + v.getMessage())
                .collect(Collectors.joining(", "));
        return Result.fail(400, message);
    }

    /** 5. 兜底系统异常 */
    @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR)
    @ExceptionHandler(Exception.class)
    public Result<Void> handleException(Exception e) {
        log.error("系统未捕获异常", e);
        return Result.fail(500, "系统内部错误");
    }
}
```

> **常见盲区：`@ControllerAdvice` 无法捕获哪些异常？**
> `@ControllerAdvice` 由 `DispatcherServlet` 内的 `ExceptionHandlerExceptionResolver` 驱动，因此**无法捕获 `Filter` 过滤器中抛出的异常**（此时请求尚未进入 `DispatcherServlet`）。若需统一处理 Filter 异常：
> 1. 在 Filter 内捕获并直接写出 JSON 错误响应；
> 2. 或在 Filter 中注入 `HandlerExceptionResolver`（限定 `@Qualifier("handlerExceptionResolver")`），显式调用 `resolver.resolveException(request, response, null, ex)` 转发给 `@ControllerAdvice` 统一处理；
> 3. 或交由 Spring Boot 的 `/error`（自定义 `ErrorController`）兜底。

---

## 15.6 文件上传与下载

### 15.6.1 文件上传配置（`StandardServletMultipartResolver`）

Spring Boot 3 默认基于 Servlet 3.0+ 原生 `Part` API 自动装配 **`StandardServletMultipartResolver`**（已移除旧版 `CommonsMultipartResolver`），通过 `MultipartFile` 接收上传文件：

```yaml
spring:
  servlet:
    multipart:
      enabled: true
      max-file-size: 10MB       # 单个文件最大体积
      max-request-size: 50MB    # 单次请求总体积上限
      file-size-threshold: 2MB  # 超过该阈值写入临时磁盘，避免占满堆内存
```

### 15.6.2 文件上传安全防护实战

文件上传是 Web 安全高危入口，生产代码必须落实 **4 道防线**：
1. **扩展名白名单校验**（绝不使用黑名单）；
2. **文件头魔数（Magic Number）校验**（读取前几个字节校验真实文件类型，防止攻击者将恶意脚本改后缀为 `.png` 上传）；
3. **UUID 重命名**（丢弃客户端原始文件名，防止覆盖已有文件及特殊字符注入）；
4. **防路径穿越（Path Traversal）校验**：对最终路径执行 `normalize()` 并断言 `startsWith(baseDir)`，彻底杜绝 `../../etc/passwd` 类攻击。

```java
import java.io.IOException;
import java.io.InputStream;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.StandardCopyOption;
import java.util.Map;
import java.util.Set;
import java.util.UUID;
import org.springframework.core.io.FileSystemResource;
import org.springframework.core.io.Resource;
import org.springframework.http.ContentDisposition;
import org.springframework.http.HttpHeaders;
import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.multipart.MultipartFile;
import org.springframework.web.servlet.mvc.method.annotation.StreamingResponseBody;

@RestController
@RequestMapping("/api/files")
public class FileController {

    private static final Path BASE_DIR = Path.of("/var/app/uploads").toAbsolutePath().normalize();
    private static final Set<String> ALLOWED_EXTS = Set.of("png", "jpg", "jpeg", "pdf");
    private static final Map<String, byte[]> MAGIC_NUMBERS = Map.of(
            "png", new byte[]{(byte) 0x89, 0x50, 0x4E, 0x47},
            "jpg", new byte[]{(byte) 0xFF, (byte) 0xD8, (byte) 0xFF},
            "jpeg", new byte[]{(byte) 0xFF, (byte) 0xD8, (byte) 0xFF},
            "pdf", new byte[]{0x25, 0x50, 0x44, 0x46} // %PDF
    );

    /** 安全文件上传 */
    @PostMapping("/upload")
    public String upload(@RequestParam("file") MultipartFile file) throws IOException {
        if (file.isEmpty()) {
            throw new IllegalArgumentException("上传文件不能为空");
        }
        // 1. 扩展名白名单校验
        String originalName = file.getOriginalFilename();
        String ext = extractExtension(originalName);
        if (!ALLOWED_EXTS.contains(ext)) {
            throw new IllegalArgumentException("不支持的文件类型: " + ext);
        }
        // 2. Magic Number 魔数校验
        if (!matchesMagicNumber(file, ext)) {
            throw new IllegalArgumentException("文件内容与扩展名不匹配");
        }
        // 3. UUID 重命名 + 4. 防路径穿越校验
        String safeName = UUID.randomUUID().toString().replace("-", "") + "." + ext;
        Files.createDirectories(BASE_DIR);
        Path targetPath = BASE_DIR.resolve(safeName).normalize();
        if (!targetPath.startsWith(BASE_DIR)) {
            throw new SecurityException("非法文件路径");
        }

        try (InputStream in = file.getInputStream()) {
            Files.copy(in, targetPath, StandardCopyOption.REPLACE_EXISTING);
        }
        return safeName;
    }

    /** 流式下载方式一：ResponseEntity<Resource>（自动支持零拷贝/分块传输，不占满堆内存） */
    @GetMapping("/download/{storedName}")
    public ResponseEntity<Resource> download(@PathVariable String storedName,
                                             @RequestParam(defaultValue = "附件.pdf") String displayName) {
        Path filePath = resolveSafePath(storedName);
        if (!Files.exists(filePath)) {
            return ResponseEntity.notFound().build();
        }
        // RFC 5987 标准 UTF-8 编码 Content-Disposition，彻底避免中文文件名乱码
        ContentDisposition disposition = ContentDisposition.attachment()
                .filename(displayName, StandardCharsets.UTF_8)
                .build();

        return ResponseEntity.ok()
                .header(HttpHeaders.CONTENT_DISPOSITION, disposition.toString())
                .contentType(MediaType.APPLICATION_OCTET_STREAM)
                .body(new FileSystemResource(filePath));
    }

    /** 流式下载方式二：StreamingResponseBody（适合超大文件或动态导出报表流式写出） */
    @GetMapping("/stream/{storedName}")
    public ResponseEntity<StreamingResponseBody> streamDownload(@PathVariable String storedName) {
        Path filePath = resolveSafePath(storedName);
        if (!Files.exists(filePath)) {
            return ResponseEntity.notFound().build();
        }
        ContentDisposition disposition = ContentDisposition.attachment()
                .filename(storedName, StandardCharsets.UTF_8)
                .build();

        StreamingResponseBody body = outputStream -> {
            try (InputStream in = Files.newInputStream(filePath)) {
                in.transferTo(outputStream); // 按缓冲区流式写出，避免 OOM
            }
        };
        return ResponseEntity.ok()
                .header(HttpHeaders.CONTENT_DISPOSITION, disposition.toString())
                .contentType(MediaType.APPLICATION_OCTET_STREAM)
                .body(body);
    }

    private Path resolveSafePath(String filename) {
        Path resolved = BASE_DIR.resolve(filename).normalize();
        if (!resolved.startsWith(BASE_DIR)) {
            throw new SecurityException("检测到路径穿越风险");
        }
        return resolved;
    }

    private String extractExtension(String filename) {
        if (filename == null || !filename.contains(".")) {
            return "";
        }
        return filename.substring(filename.lastIndexOf('.') + 1).toLowerCase();
    }

    private boolean matchesMagicNumber(MultipartFile file, String ext) throws IOException {
        byte[] expected = MAGIC_NUMBERS.get(ext);
        if (expected == null) {
            return false;
        }
        byte[] header = new byte[expected.length];
        try (InputStream in = file.getInputStream()) {
            int read = in.read(header);
            if (read < expected.length) {
                return false;
            }
        }
        for (int i = 0; i < expected.length; i++) {
            if (header[i] != expected[i]) {
                return false;
            }
        }
        return true;
    }
}
```

---

## 面试精选

### 1. Spring MVC 的请求处理流程？

客户端请求经 Servlet 容器与 Filter 链进入 `DispatcherServlet.doDispatch()`：① `HandlerMapping`（启动期已将 `@RequestMapping` 注册到 `MappingRegistry`）查表返回 `HandlerExecutionChain`（含目标 Handler 与匹配拦截器链）；② `HandlerAdapter` 适配执行目标方法（经 `HandlerMethodArgumentResolver` 解析参数、`HandlerMethodReturnValueHandler` 处理返回值）；③ 正序执行拦截器 `preHandle()`，方法正常结束后倒序执行 `postHandle()`；④ 进入 `processDispatchResult()`，异常时由 `HandlerExceptionResolver` 处理，有视图时由 `ViewResolver` 渲染；⑤ 最终倒序触发所有已通过 `preHandle()` 的拦截器 `afterCompletion()`。

### 2. 拦截器和过滤器的区别？

过滤器属于 Servlet 规范（Boot 3 为 `jakarta.servlet.Filter`），在 `DispatcherServlet` 前后执行，作用于所有请求；拦截器属于 Spring MVC 框架，在 `doDispatch()` 内执行，可访问 `HandlerMethod` 与 `ModelAndView`（注意配置 `/**` 同样会拦截静态资源，需放行或判断 `instanceof HandlerMethod`）。**在 Spring Boot 中，通过 `@Component` 或 `FilterRegistrationBean` 注册的 Filter 同样可以直接注入 Spring Bean**（仅传统未整合 Spring 的 `web.xml` Filter 不能）。多组件呈洋葱模型：`Filter → Interceptor.preHandle → Controller → Interceptor.postHandle → processDispatchResult → Interceptor.afterCompletion → Filter`。

### 3. `@ControllerAdvice` 的作用及局限性？

`@ControllerAdvice` 配合 `@ExceptionHandler` 实现全局异常统一处理，配合 `@InitBinder` 自定义数据绑定，配合 `@ModelAttribute` 做全局数据预处理（`@RestControllerAdvice = @ControllerAdvice + @ResponseBody`）。其局限在于只能处理进入 `DispatcherServlet` 之后的异常，**无法直接捕获 `Filter` 中抛出的异常**，Filter 异常需自行处理、交由 `/error` 或委托 `HandlerExceptionResolver` 转发。

### 4. `@RequestBody` 和 `@ResponseBody` 的原理？

两者均由 `RequestResponseBodyMethodProcessor`（同时实现参数解析器与返回值处理器）处理，底层委托 `HttpMessageConverter`（JSON 默认为 `MappingJackson2HttpMessageConverter`）将请求体流反序列化为 Java 对象（可配合 `@Valid` 触发参数校验），或将 Java 对象序列化后直接写入响应流，跳过 `ViewResolver`。

### 5. 文件上传如何防范安全漏洞？大文件下载怎么避免 OOM？

上传必须落实四重防护：扩展名白名单校验、文件头 Magic Number 魔数校验、UUID 重命名、以及 `baseDir.resolve(name).normalize().startsWith(baseDir)` 防止路径穿越（生产还建议直传 OSS/S3 并关闭存储目录执行权限）。大文件下载切忌一次性读入 `byte[]`，应使用 `ResponseEntity<Resource>` 或 `StreamingResponseBody` 流式传输，并利用 `ContentDisposition.attachment().filename(name, StandardCharsets.UTF_8)` 解决中文文件名乱码。

---

**系列导航**：📖 返回总纲：{% post_link 'Java开发工程师学习进阶大纲' 'Java 进阶学习大纲' %} ｜ ⬅️ 上一篇：{% post_link '第十四章：SpringBoot' %} ｜ ➡️ 下一篇：{% post_link '第十六章：MyBatis' %}
