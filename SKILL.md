---
name: "backend-cola-standard"
description: "Cloud运管研发中心后端开发规范，基于COLA 4.0分层架构，涵盖命名、POJO、OOP、异常、日志、REST API、单元测试等规范。当用户需要创建后端Java项目、编写Controller/Service/Domain/Infrastructure层代码、设计REST API、或进行后端代码审查时调用此skill。"
---

# Cloud运管研发中心后端开发规范（基于COLA架构）

## 架构总则：COLA分层架构

所有后端项目必须采用 COLA（Clean Object-Oriented and Layered Architecture）分层架构。核心原则：**业务逻辑与技术细节解耦，外层依赖内层，内层不依赖外层。**

### 模块命名与包路径规范

**模块命名规则**：
- 所有模块名以 `-` 分割（如 `galaxy-jupiter-kettle-adapter`）
- 所有模块的 `groupId` 统一为 `com.nantian.galaxy`
- `artifactId` 即模块名本身

**代码包路径规则**：
- 基础路径：`src/main/java/com/nantian/` + 模块名按 `-` 拆分为目录层级
- 示例：模块名 `galaxy-jupiter-kettle-adapter`，代码路径为 `src/main/java/com/nantian/galaxy/jupiter/kettle/adapter/`
- 示例：模块名 `galaxy-jupiter-kettle-domain`，代码路径为 `src/main/java/com/nantian/galaxy/jupiter/kettle/domain/`
- 最后一级目录名无硬性要求，按业务领域自行命名

### 架构模式选择

项目启动时需选择架构模式：

- **单模块模式**：适合中小型项目，只有一个业务模块，有 dependencies 模块统一管理依赖版本，方便后续扩展为多模块
- **多模块模式**：适合大型企业级项目，多个业务模块各自 COLA 分层，独立启动模块

### 单模块模式 (Single Module)

根 POM 聚合所有模块，各模块**平级**。只有一个业务模块，业务模块内部包含 start 子模块：

```
galaxy-jupiter/                                    ← 根 POM（聚合所有模块）
├── pom.xml
│   <modules> 列出全部模块（dependencies、业务模块、web-server、前端模块）
│   <groupId>com.nantian.galaxy</groupId>
│
├── bin/                                            ← 运维脚本目录
│   ├── config.sh                                       配置脚本
│   ├── restart.sh                                      重启脚本
│   ├── start.sh                                        启动脚本
│   ├── stop.sh                                         停止脚本
│   └── stop_config.sh                                  停止配置脚本
│
├── galaxy-jupiter-dependencies/                   ← 平级：依赖版本管理
│   └── pom.xml                                        packaging=pom
│                                                       只有 dependencyManagement，无代码
│                                                       是所有其他模块的父 POM
│
├── galaxy-jupiter-kettle/                         ← 平级：业务模块（COLA 分层）
│   ├── pom.xml                                        聚合内部 COLA 子模块
│   ├── galaxy-jupiter-kettle-adapter/                适配层 → com.nantian.galaxy.jupiter.kettle.adapter
│   ├── galaxy-jupiter-kettle-client/                 API/SDK层 → com.nantian.galaxy.jupiter.kettle.client
│   ├── galaxy-jupiter-kettle-app/                    应用层 → com.nantian.galaxy.jupiter.kettle.app
│   ├── galaxy-jupiter-kettle-domain/                领域层 → com.nantian.galaxy.jupiter.kettle.domain
│   ├── galaxy-jupiter-kettle-infrastructure/        基础设施层 → com.nantian.galaxy.jupiter.kettle.infrastructure
│   └── galaxy-jupiter-kettle-start/                  启动层 → com.nantian.galaxy.jupiter.kettle.start
│       └── src/main/resources/filters/              多环境配置
│
├── galaxy-jupiter-web-server/                    ← 平级：Web 容器模块（聚合）
│   ├── pom.xml                                        packaging=pom
│   ├── galaxy-jupiter-web-server-tomcat/             标准环境 → spring-boot-starter-tomcat
│   └── galaxy-jupiter-web-server-tongweb/             信创环境 → tongweb-spring-boot-starter-3.x
│
└── galaxy-jupiter-fe/                            ← 平级：前端模块（可选）
```

- 业务模块内部 COLA 子模块的父 POM 是业务模块自身
- start 子模块与 adapter/client/app/domain/infrastructure 平级
- start 子模块包含启动类和全局配置（AOP、CORS、多环境配置等）
- 单模块也有 dependencies 模块，统一管理所有外部依赖版本，方便后续扩展为多模块

### 多模块模式 (Multi-Module)

根 POM 聚合所有模块，各模块**平级**。多个业务模块，独立启动模块：

```
galaxy-jupiter/                                    ← 根 POM（聚合所有模块）
├── pom.xml
│   <modules> 列出全部模块（dependencies、各业务模块、启动模块、web-server、前端模块）
│   <groupId>com.nantian.galaxy</groupId>
│
├── bin/                                            ← 运维脚本目录
│   ├── config.sh                                       配置脚本
│   ├── restart.sh                                      重启脚本
│   ├── start.sh                                        启动脚本
│   ├── stop.sh                                         停止脚本
│   └── stop_config.sh                                  停止配置脚本
│
├── galaxy-jupiter-dependencies/                   ← 平级：依赖版本管理
│   └── pom.xml                                        packaging=pom
│                                                       只有 dependencyManagement，无代码
│                                                       是所有其他模块的父 POM
│
├── galaxy-jupiter-kettle/                        ← 平级：业务模块（COLA 分层）
│   ├── pom.xml                                        parent = galaxy-jupiter-dependencies
│   │                                                  聚合内部 COLA 子模块
│   ├── galaxy-jupiter-kettle-adapter/                适配层 → com.nantian.galaxy.jupiter.kettle.adapter
│   ├── galaxy-jupiter-kettle-client/                 API/SDK层 → com.nantian.galaxy.jupiter.kettle.client
│   ├── galaxy-jupiter-kettle-app/                    应用层 → com.nantian.galaxy.jupiter.kettle.app
│   ├── galaxy-jupiter-kettle-domain/                领域层 → com.nantian.galaxy.jupiter.kettle.domain
│   └── galaxy-jupiter-kettle-infrastructure/        基础设施层 → com.nantian.galaxy.jupiter.kettle.infrastructure
│
├── galaxy-jupiter-rule/                          ← 平级：另一个业务模块
│   ├── pom.xml
│   ├── galaxy-jupiter-rule-adapter/                 → com.nantian.galaxy.jupiter.rule.adapter
│   ├── galaxy-jupiter-rule-client/
│   ├── galaxy-jupiter-rule-app/
│   ├── galaxy-jupiter-rule-domain/
│   └── galaxy-jupiter-rule-infrastructure/
│
├── galaxy-jupiter-start/                         ← 平级：启动模块
│   ├── pom.xml                                        引入各业务模块的 adapter
│   └── src/main/                                      只有启动类 + 全局配置
│
├── galaxy-jupiter-web-server/                    ← 平级：Web 容器模块（聚合）
│   ├── pom.xml                                        packaging=pom
│   ├── galaxy-jupiter-web-server-tomcat/             标准环境 → spring-boot-starter-tomcat
│   └── galaxy-jupiter-web-server-tongweb/             信创环境 → tongweb-spring-boot-starter-3.x
│
└── galaxy-jupiter-fe/                            ← 平级：前端模块（可选）
```

- 顶层 pom 使用 `revision` 字段统一版本管理
- 所有子工程（除 dependencies 外）继承自 dependencies 模块
- 各业务模块内部 COLA 子模块的父 POM 是该业务模块自身
- 启动模块依赖各业务模块的 adapter，通过传递依赖自动拉起整条链路
- **全局配置统一放启动模块**：AOP、CORS、多环境配置等

### 多环境资源目录规范

无论单模块还是多模块，资源目录都使用 `filters/` 按环境隔离配置：

```
src/main/resources/
└── filters/
    ├── demo/                        ← 演示环境
    │   └── application.yml
    ├── dev/                         ← 开发环境
    │   └── application.yml
    ├── local/                       ← 本地环境
    │   └── application.yml
    ├── test/                        ← 测试环境
    │   └── application.yml
    └── release/                     ← 生产环境
        └── application.yml
```

- 每个环境目录下至少包含 `application.yml`
- 其他配置文件按需添加，具体内容根据项目需求待定
- 通过 Maven Resource Filtering 机制，打包时按环境选择对应目录的配置
- 多模块项目放在启动模块（Start层）的 `src/main/resources/filters/`

### 各层职责与代码规则

#### 1. Start层（启动模块）
- 只承担启动项目和全局配置项存放职责
- 不包含任何业务逻辑
- **包结构**：
```
galaxy-jupiter-kettle-start                      # 单模块示例
└── src/main
    ├── java/com/nantian/galaxy/jupiter/kettle/start
    │   ├── Application               # SpringBoot 启动类
    │   └── config                    # 全局横切配置 (如 AOP 切面、全局 Spring 配置)
    └── resources
        └── filters/                  # 多环境配置目录
            ├── demo/
            │   └── application.yml
            ├── dev/
            │   └── application.yml
            ├── local/
            │   └── application.yml
            ├── test/
            │   └── application.yml
            └── release/
                └── application.yml
```

**application.yml 日志配置**（直接写在配置文件中）：
```yaml
logging:
  file:
    name: logs/${spring.application.name}.log
  level:
    root: INFO
```

### Web 容器模块规范（web-server）

无论单模块还是多模块，都必须抽出一个独立的 `web-server` 模块，与其他模块平级。该模块下固定生成两个平级子模块，分别对应标准环境和信创环境：

| 子模块 | 依赖 | 用途 |
|------|------|------|
| `xxx-web-server-tomcat` | `spring-boot-starter-tomcat` | 标准环境，日常开发与常规部署 |
| `xxx-web-server-tongweb` | `tongweb-spring-boot-starter-3.x` | 信创环境，国产化中间件部署 |

**核心约束**：
1. **其他所有核心业务模块（adapter/client/app/domain/infrastructure 等）严禁直接引入任何特定的 Web 容器依赖**，Web 容器由 `web-server` 模块统一管理
2. **两个子模块的 `pom.xml` 中必须配置 `maven-dependency-plugin` 插件**，确保在 `package` 阶段执行 `copy-dependencies` 目标，将运行时依赖输出到指定目录，以便统一自动化部署

**子模块 pom.xml 配置示例**（以 tomcat 为例）：
```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-dependency-plugin</artifactId>
            <executions>
                <execution>
                    <id>copy-dependencies</id>
                    <phase>package</phase>
                    <goals>
                        <goal>copy-dependencies</goal>
                    </goals>
                    <configuration>
                        <outputDirectory>${project.build.directory}/lib</outputDirectory>
                        <includeScope>runtime</includeScope>
                    </configuration>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

#### 2. Adapter层（适配层）
- **功能**：负责与外部 Web 前端进行协议对接
- **包含**：Controller、全局异常处理器、拦截器、自定义校验器
- **职责**：解析参数，调用 App 层接口，将结果封装为 ViewModel 返回；统一异常处理与协议层校验
- **禁止**：不处理任何业务逻辑
- **包结构**：
```
galaxy-jupiter-kettle-adapter
└── src/main/java/com/nantian/galaxy/jupiter/kettle/adapter
    ├── web                          # HTTP 接口 (Controller)
    │   └── CustomerController
    ├── handler                      # 全局异常处理器 (@ControllerAdvice)
    │   └── GlobalExceptionHandler
    ├── interceptor                  # 拦截器 / 过滤器 (如鉴权、日志、CORS)
    │   └── AuthInterceptor
    └── validator                    # 自定义校验器 (如 @PhoneNumber 及其 Validator 实现)
        └── PhoneNumberValidator
```
- **示例**：
```java
@RestController
public class CustomerController {

    @Autowired
    private CustomerServiceI customerService;

    @GetMapping(value = "/customer")
    public MultiResponse<CustomerDTO> listCustomerByName(@RequestParam(required = false) String name){
        CustomerListQry qry = new CustomerListQry();
        qry.setName(name);
        return customerService.listByName(qry);
    }
}
```

#### 3. Client层（对外接口与契约层）
- **功能**：存放对外暴露的 RPC/API 接口定义，以及所有的请求/响应数据模型。**该模块不包含任何业务逻辑，可作为独立 jar 包发布。**
- **特点**：轻量级，只含 POJO 和接口，不含业务逻辑实现
- **接口命名**：以 `I` 结尾标识接口（如 `CustomerServiceI`）
- **包结构**：
```
galaxy-jupiter-kettle-client
└── src/main/java/com/nantian/galaxy/jupiter/kettle/client
    ├── api                          # 对外暴露的服务接口 (如 CustomerServiceI)
    └── dto                          # 数据传输对象
        ├── command                  # 写操作入参 (XxxCmd)
        ├── query                    # 读操作入参 (XxxQry)
        ├── data                     # 数据展示对象 (XxxDTO)
        ├── event                    # 领域事件契约 (XxxEvent)
        └── common                   # 公共契约 (如 Response、统一枚举、常量)
```

#### 4. App层（应用层）
- **功能**：负责业务用例的执行与编排，不包含核心业务规则，主要负责校验、组装、事务控制
- **核心组件**：Executor（命令执行器）

**强制职责隔离规范**：

| 角色 | 职责 | 禁止 |
|------|------|------|
| **ServiceImpl（接线员/路由器）** | 只负责实现 Client 层的对外接口，将请求 1:1 路由派发给对应的 Executor。只能做全局异常捕获（如 `@CatchAndLog`） | 绝对不允许包含任何业务流转、逻辑判断或步骤编排；严禁组合调用多个 Exe |
| **Executor（前线总指挥官）** | 一个 Exe 代表一个完整的独立业务用例（Use Case）。所有的业务流程编排（如查数据、调实体规则、调网关保存、发消息等）和数据库事务控制（`@Transactional`）必须全部收口在单个 Exe 内部 | — |

- **分包策略**：**按业务子领域进行顶层分包**，再按功能分包（以 `customer` 领域为例）：
```
app
├── customer                          (客户业务子领域)
│   ├── apiimpl                       (API 实现类：如 CustomerServiceImpl)
│   ├── executor                      (执行器：处理 Command 和 Query)
│   │   ├── query                     (读操作相关)
│   │   │   ├── CustomerListQryExe.java      (读操作执行器：总指挥)
│   │   │   └── CustomerQueryTunnel.java     (读操作通道接口：和 Exe 放在一起)
│   │   └── cmd                       (写操作相关)
│   │       └── CustomerAddCmdExe.java       (写操作执行器：总指挥)
│   ├── consumer                      (消费者：处理外部 MQ 消息)
│   │   └── CustomerCreatedMsgSyncConsumer
│   ├── scheduler                     (定时任务：处理跑批任务)
│   │   └── CustomerStatusCheckJob
│   └── assembler                     (组装器：Entity 与 DTO/Cmd 相互转换)
│       └── CustomerAssembler
├── order                             (订单业务子领域)
│   ├── apiimpl
│   ├── executor
│   ├── consumer
│   ├── scheduler
│   └── assembler
```
- **Impl Exe 示例**（只做路由，不做业务）：
```java
// 1. 无情的接线员 (App层 ServiceImpl)
@Service
@CatchAndLog
public class UserServiceImpl implements UserServiceI {

  @Resource
  private UserResetPasswordCmdExe userResetPasswordCmdExe; // 只注入这一个 Exe

  @Override
  public Response resetPassword(UserResetCmd cmd) {
    // 闭着眼睛直接转发，绝不干涉流程
    return userResetPasswordCmdExe.execute(cmd);
  }
}

// 2. 真正的总指挥官 (App层 Executor)
@Component
public class UserResetPasswordCmdExe {

  @Autowired
  private UserGateway userGateway;
  @Autowired
  private MessageGateway messageGateway;

  @Transactional(rollbackFor = Exception.class) // 事务控制在这里！
  public Response execute(UserResetCmd cmd) {
    // Exe 负责在这个用例中指挥所有人：

    // 1. 调 Gateway 读数据
    UserEntity user = userGateway.getById(cmd.getUserId());

    // 2. 调 Entity 执行核心规则
    user.resetPassword(cmd.getNewPwd());

    // 3. 调 Gateway 写数据
    userGateway.save(user);

    // 4. 调 Gateway 发通知
    messageGateway.send(user.getPhone(), "密码已重置");

    return Response.buildSuccess();
  }
}
```

#### 5. Domain层（领域层/核心层）
- **功能**：系统最核心的业务规则，包含核心业务逻辑、状态与规则
- **强制约束**：**绝对不依赖 Spring、MyBatis、Feign 等任何底层框架，只依赖 JDK**
- **包结构**（按业务领域分包）：
```
galaxy-jupiter-kettle-domain
└── src/main/java/com/nantian/galaxy/jupiter/kettle/domain
    ├── customer                     # 客户业务子领域
    │   ├── model                    # 充血实体 (Entity)、值对象 (VO)、领域异常 (如 CustomerConflictException)
    │   ├── gateway                  # 防腐层接口 (Gateway，定义持久化、发消息、RPC 的接口)
    │   └── service                  # 领域服务 (处理跨实体的复杂核心规则)
    └── order                        # 订单业务子领域
        ├── model
        ├── gateway
        └── service
```
- **领域实体示例**（充血模型）：
```java
@Data
public class CustomerEntity {
    private String customerId;
    private String memberId;
    private long registeredCapital;
    private String companyName;
    private SourceType sourceType;
    private CompanyType companyType;

    public boolean isBigCompany() {
        return registeredCapital > 10000000;
    }

    public boolean isSME() {
        return registeredCapital > 10000 && registeredCapital < 1000000;
    }

    public void checkConflict() {
        if ("ConflictCompanyName".equals(this.companyName)) {
            throw new BizException(this.companyName + " has already existed");
        }
    }
}
```
- **Gateway 接口示例**：
```java
public interface CustomerGateway {
    CustomerEntity getByById(String customerId);
    void save(CustomerEntity entity);
}
```
#### 6. Infrastructure层（基础设施层）
- **功能**：所有与数据库、外部接口、中间件打交道的技术细节全在这里。为其他层提供技术支撑，如数据库 CRUD、缓存操作、外部 RPC 调用、MQ 发送等
- **包结构**（业务领域包 + 技术公共包）：
```
galaxy-jupiter-kettle-infrastructure
└── src/main
    ├── java/com/nantian/galaxy/jupiter/kettle/infrastructure
    │   ├── customer                     # 客户业务具体实现
    │   │   ├── gatewayimpl              # Domain 层 Gateway 接口的具体实现
    │   │   ├── convertor                # 转换器 (DO 与 领域Entity 互相转换)
    │   │   ├── repository               # Spring Data JPA 接口层 (继承 JpaRepository)
    │   │   └── dataobject               # 数据库映射对象 (DO，类打上 JPA @Entity 注解)
    │   ├── rpc                          # 远程调用客户端 (如 FeignClient)
    │   ├── mq                           # MQ 生产者实现
    │   ├── cache                        # 缓存操作的具体实现
    │   ├── config                       # Spring Boot 全局配置类 (如 JpaConfig)
    │   └── util                         # 纯技术工具类
    └── resources                        # (JPA 模式下，不需要 mapper xml 目录)
```
- **Gateway 实现示例**：
```java
@Component
public class CustomerGatewayImpl implements CustomerGateway {

    @Autowired
    private CustomerMapper customerMapper;

    @Autowired
    private CustomerConvertor customerConvertor;

    @Override
    public CustomerEntity getByById(String customerId) {
        CustomerDO customerDO = customerMapper.getById(customerId);
        return customerConvertor.toEntity(customerDO);
    }

    @Override
    public void save(CustomerEntity entity) {
        CustomerDO customerDO = customerConvertor.toDO(entity);
        customerMapper.insert(customerDO);
    }
}
```

---

## 实体命名与使用规范

严格禁止底层数据对象直接穿透到前端，强制实施分层对象转换。

| 对象类型 | 命名后缀 | 所属层级 | 说明与规范 |
|---------|---------|---------|-----------|
| **Command** | `XxxCmd` | Client | 写操作入参。包含操作意图，必定改变系统状态 |
| **Query** | `XxxQry` | Client | 读操作入参。不改变系统状态 |
| **DTO** | `XxxDTO` | Client | 服务端返回给外部的标准化业务数据载体 |
| **Entity** | `XxxEntity`（或无后缀） | Domain | 核心领域对象，包含业务属性及行为，纯 POJO |
| **DO** | `XxxDO` | Infrastructure | 数据对象，字段与数据库表列 1:1 映射 |

---

## 依赖关系与架构特例说明

在严格的 COLA 规范中，遵循以下 Maven 依赖原则：
- `Adapter` 依赖 `App`、`Client`
- `App` 依赖 `Domain`、`Client`
- `Domain` 仅依赖 JDK，绝对不依赖任何其他层
- `Infrastructure` 依赖 `Domain`、`App`、`Client`
- **生命线约束**：`App` 层绝对不允许直接接触数据库的 `DO` 对象，更不允许在 pom.xml 中依赖 Infrastructure。

---

## 跨业务模块调用规范

多模块项目中，业务模块之间不可避免地存在调用需求（如图书借阅需校验学生是否存在）。**严禁跨模块直接依赖对方的 Domain / App / Infrastructure 层**，只能通过对方的 **Client 模块** 进行调用。

### 核心原则

| 原则 | 说明 |
|------|------|
| **只依赖 Client** | 调用方只能依赖被调方的 `xxx-client` 模块，通过对方暴露的 `ServiceI` 接口调用 |
| **Domain 层防腐** | 调用方的 Domain 层不能直接依赖被调方的 Client（会破坏 Domain 纯净性），必须在自身 Domain 层定义 Gateway 接口，由 Infrastructure 层实现桥接 |
| **禁止循环依赖** | A 调 B，B 就不能反向调 A；否则必须用领域事件或抽取共享模块 |

### 调用链路（以图书模块调用学生模块为例）

```
library-domain          library-infrastructure           student-client          student-app
┌──────────────┐        ┌──────────────────────┐         ┌──────────────┐       ┌──────────────────┐
│StudentGateway│◄─implements─│StudentGatewayImpl │──注入──►│StudentServiceI│◄─implements─│StudentServiceImpl│
│ (接口, 纯POJO)│        │ (桥接实现, @Component)│         │ (接口)        │       │ (实现, @Service)   │
└──────────────┘        └──────────────────────┘         └──────────────┘       └──────────────────┘
       ▲                        │
       │                        │ 运行时 Spring 注入
       │                        ▼
┌──────────────────┐    运行时找到 StudentServiceImpl
│BorrowDomainService│   调用 studentServiceI.existsByName()
│ 调用 studentGateway │   返回 SingleResponse<Boolean>
│ .existsByName()    │
└──────────────────┘
```

### 实施步骤

1. **被调方（Student 模块）**：在 `student-client` 的 `StudentServiceI` 中定义对外接口方法（如 `existsByName`），在 `student-app` 的 `StudentServiceImpl` 中实现
2. **调用方 Domain 层**：在 `library-domain` 中定义 `StudentGateway` 接口（纯 POJO，不依赖 student-client），方法签名与业务需求匹配
3. **调用方 Infrastructure 层**：
   - 在 `library-infrastructure/pom.xml` 中添加 `<dependency>` 依赖 `management-system-student-client`
   - 新建 `StudentGatewayImpl` 实现 `StudentGateway`，构造方法注入 `StudentServiceI`，将调用委托给被调方接口
4. **调用方 App 层**：在 Exe 中注入 `StudentGateway`，传给 Domain Service 使用
5. **启动模块**：Start 模块聚合所有模块的 adapter，Spring 自动完成 `StudentServiceImpl` → `StudentGatewayImpl` → `BookBorrowCmdExe` 的跨模块注入

### 关键设计：防腐层（ACL）

调用方 Domain 层定义自己的 Gateway 接口（而非直接使用被调方的 ServiceI），这是**防腐层（Anti-Corruption Layer）**模式：
- 被调方接口变更不会直接污染 Domain 层，只需修改 GatewayImpl 的适配逻辑
- Domain 层保持纯净（只依赖 JDK），符合 COLA 架构核心约束
- GatewayImpl 负责将被调方返回的 `Response/SingleResponse` 拆包为 Domain 层需要的原始类型

---

## 数据转换与流转规范

### 转换器命名界定（含 CQRS 专属规则）

| 转换器类型 | 职责 | 存放位置 | 转换方向 |
|----------|------|---------|---------|
| **Assembler（组装器）** | DTO/Cmd 与 Entity 相互转换 | **App 层**（`assembler` 包） | `Cmd -> Entity`、`Entity -> DTO` |
| **Convertor（转换器）** | DO 与 Entity 相互转换 | **Infrastructure 层**（`convertor` 包） | `Entity -> DO`、`DO -> Entity` |
| **QueryMapper（查询映射器）** | CQRS 模式下 DO 与 DTO 的映射 | **Infrastructure 层**（`mapper` 包） | `DO -> DTO` |

各层互不干扰，**严禁跨层调用转换器**。

### 写操作链路（Command）

完整流转路径：`Cmd -> Entity -> DO`

1. **[Adapter 层]** Controller 接收 JSON 参数绑定为 `XxxCmd`，直接透传给 App 层的 `XxxServiceI` 接口
2. **[App 层 - ServiceImpl]** 充当路由器，不做任何业务逻辑处理，直接将 Cmd 1:1 转发给对应的 `XxxCmdExe`
3. **[App 层 - Executor]** Exe 开启事务，调用 `Assembler.toEntity(cmd)` 转为 Entity，调用 Entity 核心规则，最后指挥并调用 Domain 层定义的 `Gateway.save()` 进行数据持久化
4. **[Infrastructure 层]** `GatewayImpl` 接收到 Entity：
   - 调用 `Convertor.toDO(entity)` 将其转为 DO
   - 调用 Mapper 持久化到数据库
5. **[App 层 - Executor]** 构建 `Response.buildSuccess()` 返回 Adapter 层，最终输出 JSON

### 读操作链路（Query）— CQRS 读写分离终极规范

读操作采用 CQRS 模式，**彻底绕过 Domain 层的 Entity**。所有的 DO 获取与 DTO 转换工作，必须收口在 Infrastructure 层内部闭环完成。App 层只负责拿结果，**绝对不碰 DO**。

完整流转路径：`Qry -> DO -> DTO`（转换在 Infrastructure 层完成）

1. **[Adapter 层]** Controller 接收请求参数绑定为 `XxxQry`，透传调用 App 层 `XxxServiceI.query(qry)` 接口
2. **[App 层 - ServiceImpl]** 充当路由器，直接将 Qry 转发给对应的 `XxxQryExe`
3. **[App 层 - Executor]** Exe 不做任何实体相关的操作，直接调用当前层定义的 `XxxQueryTunnel` 接口，交由底层 Infrastructure 层去查表并转换为 DTO 返回
4. **[Infrastructure 层]** `XxxQueryTunnelImpl` 实现该通道接口：
   - 接收到 Qry，解析查询条件，执行 SQL 查询获取 `List<XxxDO>`
   - 在 Infrastructure 层内部，调用 `QueryMapper.toDTO(do)` 将 DO 列表转化为 `List<XxxDTO>` 返回
5. **[App 层 - Executor]** 直接拿到干净的 DTO 集合，包装为 `MultiResponse.of(dtoList)` 返回给 Adapter 层

### 读写分离原则

| 操作类型 | 接口定义层 | 接口名称 | 链路 | 是否经过 Domain 层 |
|----------|-----------|----------|------|-------------------|
| **写操作（增、删、改）** | Domain 层 | `Gateway` | `Cmd -> Entity -> DO` | 是，必须经过 |
| **读操作（查）** | App 层 | `Tunnel` | `Qry -> DO -> DTO` | 否，绕过 |

- **写操作**：增删改会改变系统数据和状态，持久化标准（Gateway 接口）由 Domain 层制定，Infrastructure 层实现
- **读操作**：纯查询不改变系统状态，查询标准（Tunnel 接口）由 App 层制定，Infrastructure 层查出 DO 转成 DTO 返回

---

## 工具类存放规范

**禁止设立全局的 `common` 垃圾桶模块。** 工具类必须按职责下沉或内聚到对应层。

### 1. 基础设施工具（Technical Utils）
- **位置**：Infrastructure 层 `util` 包下
- **规则**：凡是脱离当前业务也能独立使用的纯技术工具，均放在此处
- **示例**：`JsonUtil`、`DateUtil`、`RedisUtil`、`HttpUtil`、`EncryptionUtil`

### 2. 业务计算工具（Domain Services）
- **位置**：Domain 层 `service` 或单独的 `util` 包下
- **规则**：包含特定业务规则的工具，**严禁放在 Infrastructure**。应当升级为领域服务或特定值对象的行为
- **示例**：`OrderPriceCalculator`、`IdGenerator`（带有业务标识段的 ID 生成规则）

### 3. 专属装配工具（Assembler/Convertor）
- **位置**：按照"谁负责转换，谁持有工具"的原则
- **规则**：App 层持有 Entity 到 DTO 的组装工具（Assembler）；Infrastructure 层持有 Entity 到 DO 的转换工具（Convertor）
- **严禁**：跨层调用转换器

---

## 特殊组件存放规范

以下组件在 COLA 分层中没有独立模块，统一归入对应层的包中：

| 组件 | 所在层 | 包路径 | 说明 |
|------|-------|--------|------|
| **Response** | Client | `dto.common` | 对外契约的一部分，Adapter/App/RPC 调用方都需要认识它。也可直接沿用 COLA 框架自带的 `Response`/`SingleResponse`/`MultiResponse`。禁止定义在 App 或 Adapter 层 |
| **枚举类（跨层共享）** | Client | `dto.common` | 出现在 DTO 字段中的枚举（如 `OrderStatus`、`UserType`），放 Client 层所有层都能引用 |
| **框架级异常** | Client | `dto.common` | 所有层都要抛出和认识的异常（如 `ErrorException`、预定义错误码），放最底层契约模块 |
| **跨层常量** | Client | `dto.common` | 所有层都需要引用的常量（如错误码、通用 key） |
| **领域异常** | Domain | 各领域 `model` 包 | 领域特定异常（如 `CustomerConflictException`），是领域概念的一部分，只有 Domain 层业务逻辑才会抛出 |
| **RPC 客户端** | Infrastructure | `rpc` | FeignClient 接口定义、第三方 SDK 封装。Domain 层定义防腐接口（Gateway），Infrastructure 层 GatewayImpl 调用 `rpc` 包下的 Feign 客户端，Domain 层绝对不能直接依赖 FeignClient |
| **MQ Producer** | Infrastructure | `mq` | 发消息是纯技术行为，和查数据库一样属于基础设施。Domain 层在 Gateway 接口中定义发消息方法，Infrastructure 层 GatewayImpl 调用 `mq` 包下的 Producer 实现 |
| **缓存操作** | Infrastructure | `cache` | Redis 等缓存操作的具体实现 |
| **全局异常处理器** | Adapter | `handler` | `@ControllerAdvice` 全局异常处理器，负责把异常转换为 HTTP 响应，本质是协议适配 |
| **拦截器 / 过滤器** | Adapter | `interceptor` | 鉴权、日志、CORS 等 HTTP 请求前置处理，是适配层的延伸 |
| **自定义校验器** | Adapter | `validator` | 自定义校验注解（如 `@PhoneNumber`）及对应的 Validator 实现，参数校验在 Controller 层进行 |
| **事务切面** | App | 各领域 `executor` 包 | 事务控制是 App 层职责，通过 `@Transactional` 或 AOP 在编排业务时控制 |
| **通用 AOP 切面** | Start | `config` | 全局横切关注点（如日志监控、性能统计），不属于任何业务层 |
| **多环境配置** | Start | `resources/filters/` | 多环境配置统一放 Start 层 `filters/` 目录，按 `demo/dev/local/test/release` 分子目录 |
| **MQ Consumer** | App | 各领域 `consumer` 包 | 消费者是业务触发器（流量入口），和 Controller 角色一样，接收到消息后编排业务，所以放在 App 层 |

**Consumer 在 App 层而 Producer 在 Infrastructure 层的原因**：Consumer 是流量入口（和 Controller 一样），Producer 是结果输出（和 Mapper 一样）。

---

## 命名规范

### 基本规则
- 命名必须使用大小写字母开头，以大小写字母或数字结尾
- 命名必须使用英文，禁止使用拼音或中文
- 英文缩写必须使用业内公认或公司内部公认的缩写，禁止自造缩写
- 命名必须达意，禁止使用 `aaa`、`a1` 等随意命名
- 成员变量、参数、本地变量命名时，将表示类型的名词放在词尾（如 `workQueue`，禁止 `queueOfWork`；`nameList`，禁止 `listName`）

### 类名
- 必须符合 UpperCamelCase 风格，JDK 另行规定的场景除外（如 `UserDo`、`XmlService`、`IoUtils`、`SqlUtils`）
- 抽象类使用 `Abstract` 开头或 `Base` 结尾（优先 `Abstract` 开头）
- 异常类使用 `Exception` 结尾
- 测试类以要测试的类名开始，以 `Test` 结尾

### 方法名、参数名、成员变量、局部变量
- 必须使用 lowerCamelCase 风格（如 `getSql()`、`inputUserId`）

### 常量名
- 全部大写，单词使用下划线隔开，力求语义完整清楚（如 `DEFAULT_PAGE_NUMBER`、`serialVersionUID`、`logger`）
- 如果表达枚举值概念，以枚举名称开头，值结尾

### 设计模式命名
- 工厂类：`XxxFactory` 或 `Xxxs`
- 代理类：`XxxProxy`
- 观察者类：`XxxObserver`
- 模板方法：`XxxTemplate`

### 接口与实现
- 接口中定义的方法禁止加 `public` 和 `abstract` 修饰符
- 实现类可使用 `Impl` 后缀（如 `EntityDaoNeo4jImpl`）或定义前缀（如 `MySqlEntityDao`、`DefaultEntityDao`）

### Service 和 Dao 方法命名规范

| 操作 | Service | Dao |
|------|---------|-----|
| 获取单个对象 | `getMenu` | `findMenu` |
| 获取多个对象 | `listMenus` | `listMenus` |
| 分页查询 | `pageMenus` | `pageMenus` |
| 统计数量 | `countMenu` | `countMenu` |
| 存在性检查 | `existsMenu` | `existsMenu` |
| 新增对象 | `addMenu` | `insertMenu` |
| 修改对象 | `modifyMenu` | `updateMenu` |
| 删除对象 | `removeMenu` | `deleteMenu` |
| 合并对象 | `mergeMenu` | `saveMenu` |

### POJO 命名规则

| 类型 | 命名规则 | 所属层级 | 示例 |
|------|---------|---------|------|
| 写请求对象 | `XxxCmd` | Client | `CustomerAddCmd`、`UserResetPasswordCmd` |
| 读请求对象 | `XxxQry` | Client | `CustomerListQry`、`UserDetailQry` |
| 视图对象 | `XxxVo` | Adapter/Client | `UserDetailVo` |
| 数据传输对象 | `XxxDTO` | Client | `CustomerDTO`、`AppBasic0DTO` |
| 领域实体 | `XxxEntity`（或无后缀） | Domain | `CustomerEntity`、`OrderEntity` |
| 持久化对象 | `XxxDO`（与表名相同） | Infrastructure | `ApplicationDO`、`CustomerDO` |


### URL 命名规范
- URL 请求采用小写字母、数字和部分特殊字符组成
- 连接多个单词采用中划线形式（如 `/get-all-as-tree/orgs`）
- URL 第一部分为模块，后面紧跟资源分类
- 资源必须采用名词复数定义
- 一般为方法名抽离对象（如 `getAllOrgsAsTree` 的 URL 为 `/get-all-as-tree/orgs`）

### 方法命名规范（Web层）
格式：`action+[scope]+object+[preposition+behavior]+[other]`
- **action**：查询类（`get`/`page`/`list`/`set`/`export`/`paging-export`）、执行类（`add`/`modify`/`merge`/`remove`/`reset`/`execute`/`run`）
- **scope**：`all`/`parent`...
- **preposition**：`of`（的）、`for`（为了）、`as`（作为）、`in`（在...里）、`on`（在...上）、`by`（通过）
- 示例：`getAllOrgsAsTree`、`listOrgsOfSameLevelWithoutSelf`、`pageOrgsForSelectingPersonnel`

---

## POJO 规范

### POJO 定义
POJO 的本质：将零散的数据或参数封装成一个整体，表达特定的一个或多个概念，并能进行序列化。

### POJO 允许的数据类型
- `String`
- 基本类型的包装类（禁止使用基本类型），可扩展为 `Number` 类的子类
- `java.util.Date` 以及 `java.time` 包下的不可变时间类
- 枚举类型
- 其他 POJO 类型
- `List`、`Set`、`Map`（容器内类型必须是上述类型且必须指定泛型）

### POJO 规则
- 必须写 `toString` 方法（可使用 Lombok 自动生成）
- 可包含工厂类、建造者类（可使用 Lombok 自动生成）
- 所有 getter 和 setter 必须使用 `get` 和 `set` 前缀，**禁止使用 `is`**
- **不允许包含业务方法**，业务方法请在 Util 类中定义
- **禁止设定字段的初始值**

### 各种 POJO 概念
- **Cmd**：写请求实体，包含操作意图，必定改变系统状态。用于封装外部写操作请求（如 REST POST 请求体）
- **Qry**：读请求实体，不改变系统状态。用于封装外部读操作请求（如 REST GET 请求参数）
- **DTO**：数据传输实体，服务端返回给外部的标准化业务数据载体
- **Entity**：领域实体，核心领域对象，包含业务属性及行为（充血模型），纯 POJO，不依赖任何框架
- **DO**：数据实体，与数据库表一一对应，面向数据库。字段必须与数据库字段一一对应，属性类型必须与数据库字段类型匹配
- **VO**：视图实体，用于封装前端展示所需的特定数据结构


### POJO 在 Web 工程中的使用
- 新需求出现时，应先定义相应的 DO（面向数据库）类
- 调用外部系统时，无需定义 POJO 类，直接构建 JSON
- 获取调用外部系统的结果时，可直接构建 JSON；如有其他业务需要，定义 DTO
- 写操作参数定义 Cmd，读操作参数定义 Qry，返回值定义 DTO
- 领域层使用 Entity，与 DO 通过 Convertor 转换，与 DTO/Cmd 通过 Assembler 转换

### 实体类复用规范
- **Cmd**：一般不复用，每个写操作独立定义
- **Qry**：一般不复用，简单场景下可继承
- **DTO**：能复用尽量复用，能继承尽量继承
- **Entity**：领域内聚，不同领域之间通过领域服务交互
- **DO**：与表名相同，一张表对应一个 DO

### DO 字段类型规范
- 数字类型字段的范围必须比数据库大
- 时间类型根据持久层框架选择：使用 JPA 审计（`@CreatedDate`/`@LastModifiedDate`）时用 `java.util.Date`（审计框架不支持 `OffsetDateTime`）；不使用审计框架时可用 `OffsetDateTime`
- 固定范围值尽量使用枚举类
- **有默认值的字段（如 `deleted`）必须在 Java 层也赋默认值**（如 `private Integer deleted = 0;`），因为 JPA `persist` 时会把所有字段一起 INSERT，Java 层的 null 值会覆盖数据库的 `DEFAULT` 值

---

## 常量定义规范

- **不允许任何魔法值**（未经预先定义的常量）直接出现在代码中，必须定义为常量（如缓存的 key、枚举值）
- `long` 或 `Long` 赋值时，数值后使用大写字母 `L`，不能是小写字母 `l`
- 变量值仅在一个固定范围内变化时，尽量使用 `enum` 类型定义。作为菜单使用的 enum 必须实现 `MenuEnum` 接口

---

## 代码格式规范

- 代码文件必须使用 UTF-8 编码，必须使用 Windows 换行符
- 单个方法的总行数**不超过 80 行**
- 代码逻辑分清红花和绿叶，绿叶逻辑单独成为方法，使主干代码更清晰
- 代码逻辑分清个性和共性，共性逻辑抽取成为共性方法
- import 合并为 `.*` 的数量设置为 99

### 类内各部分排列顺序
1. 常量
2. Logger 和 serialVersionUID
3. 其他常量（相似业务的常量放在一起）
4. 枚举内部类
5. 字段（相似业务的字段放在一起）
6. 静态方法（相似业务的放在一起）
7. 工厂方法
8. 其他静态方法
9. 构造方法（按参数由少到多排列）
10. 对象方法（公有/保护方法 -> 私有方法 -> getter/setter）
11. 其他内部类

---

## OOP 规范

- 必须使用类名访问静态变量和静态方法，禁止使用对象访问
- 所有覆写方法必须加 `@Override` 注解
- 禁止使用过时的（`@Deprecated`）类或方法
- 除非使用常量进行比较，否则必须使用 `Objects.equals(Object a, Object b)` 进行对象比较
- 所有整型包装类对象之间值的比较必须使用 `equals`，禁止使用 `==`
- 枚举类之间的值比较使用 `==`，禁止使用 `equals`
- 表示货币金额必须使用最小货币单位的整型类型存储
- 构造方法里面禁止加入任何业务逻辑，初始化逻辑放在 `init` 方法中
- 定义可序列化类必须使用 IDE 生成 `serialVersionUID` 字段
- 定义构造方法时应优先调用其他可用构造方法，避免逻辑重复
- 类成员与方法访问控制从严：
  - 不允许外部直接 `new` 创建对象，构造方法必须是 `private`
  - 非 static 成员变量与子类共享，必须是 `protected`
  - 非 static 成员变量仅在本类使用，必须是 `private`
  - static 成员变量仅在本类使用，必须是 `private`
  - static 成员变量考虑是否为 `final`
  - 成员方法只供类内部调用，必须是 `private`
  - 成员方法只对继承类公开，限制为 `protected`
- 禁止出现任何未使用的字段、方法、内部类、参数、局部变量
- 禁止引用任何未使用的包
- 所有泛型实现必须指定泛型类型，即使是 `Object`
- 禁止将 `null` 作为参数传递给可变数组
- 局部变量应优先使用基本类型，需要时才使用包装类型

---

## 日期时间规范

- 使用 `java.time` 包进行时间操作，尽量不使用 `java.util.Date`
- **禁止**在程序任何地方使用：`java.sql.Date`、`java.sql.Time`、`java.sql.Timestamp`
- DO 类时间类型根据持久层框架选择：使用 JPA 审计时用 `java.util.Date`，不使用审计框架时可用 `OffsetDateTime`
- 前后端时间格式统一为 `yyyy-MM-dd HH:mm:ss`，统一为 GMT

---

## 集合处理规范

- 覆写 `equals` 方法时必须覆写 `hashCode`
- 判断集合为空时使用工具方法（如 Apache 的 `CollectionUtils`）
- 不强制方法必须返回空集合，但必须在注释中说明返回 null 的情况
- `Collections` 方法返回的均是不可变集合，返回值允许被修改时禁止使用
- 集合转数组必须使用 `toArray(T[] array)`，传入类型完全一致、长度为 0 的空数组
- 使用 `addAll()` 时必须对输入集合参数进行 NPE 判断
- 使用集合必须指定泛型类型
- 定义集合时必须使用 diamond 语法（如 `List<User> users = new ArrayList<>(10);`）
- 使用 `entrySet` 遍历 Map 的 KV，禁止使用 `keySet`
- 禁止在 `Collection` 和 `Map` 中存储 `null` 值（特殊场景除外）

---

## 并发处理规范

- 创建线程池时必须指定有意义的线程名称
- 线程资源必须通过线程池提供，**禁止使用 `new Thread()`** 自行创建线程
- **禁止使用 `Executors` 创建线程池**，使用 `ThreadPoolExecutor` 或提供的线程池工厂类
- 高并发时同步调用应考量锁的性能损耗：能无锁就不用锁、能锁区块就不锁整个方法体、能对象锁就不类锁
- 使用 `Lock` 加锁时，`lock.lock()` 必须是 `try` 语句的前一句

---

## 控制语句规范

- `switch` 块内每个 `case` 必须通过 `continue`/`break`/`return` 终止，或注释说明继续执行到哪个 `case`；必须包含 `default` 语句且放在最后
- `if/else/for/while/do` 语句必须使用大括号，禁止无大括号形式
- 优先使用 `if(condition){return obj;}` 代替 `if-else`
- 禁止在 `if` 条件中执行复杂的业务逻辑
- 禁止使用反逻辑（如 `if(!(x>=628))`）

---

## 参数校验规范

### 必须进行参数校验的场景
- 校验极其简单的方法（判断 null、String 空/空白、Array length、Collection/Map 空）
- 调用频次低的方法
- 执行时间开销很大的方法
- 需要极高稳定性和可用性的方法（如库方法）
- 对外提供的开放接口（RPC/API/HTTP 接口）
- 敏感权限入口

### 不进行参数校验的场景
- 极有可能被循环调用的方法（方法说明里必须注明外部参数检查）
- 底层调用频度高的方法（Web MVC 架构中，Service、Manager 和 Dao 层不需要校验，在 Controller 层校验）
- `private` 方法且能确定调用方已做检查

### Null 标注
- Controller、Service 和 DAO 层，如果接收的参数或返回值允许为 null，必须使用 `@Nullable` 注解标注，接口和实现类都必须标注

---

## 异常处理规范

### 基本规则
- `catch` 时分清稳定代码和非稳定代码，非稳定代码尽可能区分异常类型再处理
- 引用抛出异常的方法后，必须思考如何处理：
  - 当前方法无法处理时，抛给更上层
  - 捕获并包装成另一种异常抛给更上层
  - 捕获并记入日志
  - 捕获并忽略（必须注释忽略原因）
- **严禁捕获异常却什么都不处理**，或使用 `e.printStackTrace()` 敷衍了事
- 必须使用 `finally` 块或 `try-with-resources` 关闭资源对象、流对象
- **禁止在 `finally` 块中使用 `return`**
- 捕获异常与抛异常必须完全匹配，或捕获异常是抛异常的父类
- **禁止直接抛出 `Throwable`、`Exception` 和 `RuntimeException`**
- 抛异常时优先抛出业界已定义过的异常

### NPE 防护
调用者是防止 NPE 的责任人。容易产生 NPE 的场景：
- 返回类型为基本数据类型，return 包装类型对象时自动拆箱
- 数据库查询结果可能为 null，必须判定
- 集合即使 `isNotEmpty`，元素也可能为 null
- 远程调用返回对象必须进行 null 判定
- Session 中获取的数据可能为 null
- 级联调用容易产生 NPE

### Web 应用异常
- Web 应用统一抛出 `ErrorException`
- 优先使用系统预定义的 Error，如需新增优先考虑沉淀到系统预定义列表

### 预定义错误码

| Error | 一级域 | 二级域 | 编号 | 可自动识别的异常 |
|-------|--------|--------|------|-----------------|
| 一切OK | - | OK | - | - |
| 意外错误 | - | UNEXPECTED_ERROR | - | - |
| 内部错误 | - | INTERNAL_ERROR | - | - |
| 客户端错误 | Client | CLIENT_ERROR | - | - |
| 输入输出错误 | Client | Io | IO_ERROR | IOException | 
| 上传失败 | Client | Io | UPLOAD_FAILED | - |
| 下载失败 | Client | Io | DOWNLOAD_FAILED | - |
| 校验错误 | Client | Validation | VALIDATION_ERROR | - |
| 参数错误 | Client | Validation | PARAM_ERROR | IllegalArgumentException |
| 状态错误 | Client | Validation | STATUS_ERROR | - |
| 权限错误 | Client | Permission | PERMISSION_ERROR | - |
| 无权限 | Client | Permission | NO_PERMISSION | - |
| 服务端错误 | Server | SERVER_ERROR | - | SQLException |
| 数据错误 | Server | Data | DATA_ERROR | - |
| 没有查找到结果 | Server | Data | NO_RESULT | - |
| 查找到超过一个结果 | Server | Data | MORE_THAN_ONE_RESULT | - |
| 接口错误 | - | INTERFACE_ERROR | - | - |

---

## 注释规范

### 基本要求
- 类、类属性、类方法的注释必须使用 Javadoc 规范（`/** 内容 */`），不得使用 `// xxx`
- 方法注释必须包含：
  1. 该方法做什么事情，实现什么功能
  2. 对子类的实现要求
  3. 调用者的注意事项（如线程不安全）
  4. 参数含义、参数校验
  5. 返回值含义、null 值说明
  6. 异常说明：什么情况下抛出何种异常
- 所有抽象方法（包括接口方法）必须用 Javadoc 注释
- 所有类必须添加创建者和创建日期（创建者使用英文或中文全名，日期格式 `yyyy/MM/dd`）
- 方法内部单行注释在被注释语句上方另起一行使用 `//`，多行注释使用 `/* */`
- 注释可使用英文或中文
- **禁止使用注释删除代码**。如需临时注释，首行用 `///` 标明原因
- TODO 和 FIXME 标记必须注明标记人与标记时间

### Web 应用分类注释规范

**Controller 类**：
- 类上注释作者和时间
- 类上进行接口详细说明
- 方法上对接口使用进行详细说明

**Service/Manager/Dao/Validation 类**：
- 接口和实现类均需在类上注释作者和时间
- 接口类注释说明该类作用
- 接口方法按方法注释规范注释

**Util 类**：
- 类上注释作者和时间
- 类上进行简短注释
- 方法按方法注释规范注释

**Query 类**：
- 类上注释作者和时间
- 类上进行简短注释
- 通过 Swagger 注解说明字段用途
- 通过注解表示校验注释

**VO/DTO 类**：
- 类上注释作者和时间
- 类上进行简短注释
- 通过注释或 Swagger 注解说明字段用途

**DO 类**：
- 类上注释作者和时间
- 类上进行简短注释
- 字段上注释字段含义

### 注解顺序
`@Nullable` -> 校验类 -> Swagger 类 -> Spring 类
例如：`@NotBlank(message = "用户ID不能为空白") @Parameter(description = "用户ID") @PathVariable`

---

## 日志规范

### 日志框架
- 统一使用 SLF4J 门面日志框架，**禁止直接使用 Log4j、Logback**
- 日志对象统一使用 `logger`（小写）命名，必须使用 `private static final` 修饰
- 可使用 Lombok 的 `@Slf4j` 注解，此时对象命名为 `log`

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
private static final Logger logger = LoggerFactory.getLogger(Test.class);
```

### 日志等级

| 等级 | 含义 |
|------|------|
| trace | 调用或执行追踪（方法调用、SQL执行） |
| debug | 测试阶段调试信息 |
| info | 运行期确定的信息（使用了哪个配置、加载了哪些文件） |
| warn | 一般性错误（用户参数错误、连接失败重连） |
| error | 系统逻辑出错、异常或重要错误（足以引发系统告警） |

### 打印规范
- 可使用英文或中文
- **禁止使用 `System.out` 或 `System.err`**
- **禁止使用 `e.printStackTrace()`**
- 禁止直接使用 JSON 工具将对象转换为 String，请定义 `toString()` 方法
- 使用 slf4j 打印异常时，将异常作为参数传递，**禁止作为字符串传递**
  - 正例：`logger.error("错误信息", e);`
  - 反例：`logger.error("错误信息" + e);` 或 `logger.error("错误信息" + e.getMessage());`
- 打印 debug 和 trace 日志时，必须先判定级别是否开启，或使用占位符替换

### 日志保留
- 日志保留至少 15 天
- 生产环境禁止打印 debug 日志
- 有选择地打印 trace 日志
- 必须同步上线日志清理机制

### 分场景日志打印规范

**打印 debug 日志的场景**（如需打印）：
- 新增、修改、删除、查询数据
- 查数据时使用了缓存
- 进行了某种业务操作

**必须打印 info 日志的场景**：
- 读取了某个配置文件
- 使用了何种配置
- 修改了全局变量

**必须打印 warn 日志的场景**：
- 一般性业务错误（参数错误、上传下载错误、权限错误、菜单不存在）
- 可自动恢复的错误（网络异常重试、数据隔离异常重试）
- 潜在错误（可预见的配置问题、使用了已遗弃的接口）

**必须打印 error 日志的场景**：
- 影响系统运行的错误
- SQL 执行失败/超时
- 接口调用失败
- 逻辑错误
- 引发告警的错误

### 日志文件模板
- 分级日志：`xxx.log`（所有）、`xxx-threshold-info.log`、`xxx-threshold-warn.log`、`xxx-threshold-error.log`
- 扩展日志（TRACE级别，禁止在业务日志中重复打印）：
  - 方法调用：`xxx-method.log`
  - REST调用：`xxx-rest.log`
  - 外部接口：`xxx-interface.log`
  - 调度：`xxx-scheduling.log`
  - SQL执行：`xxx-sql.log`
  - Redis执行：`xxx-redis.log`
  - ES执行：`xxx-es.log`
  - 线程调度：`xxx-thread.log`
  - 用户操作：`xxx-user.log`

---

## REST API 规范

### HTTP 方法使用规范

| 方法 | 安全性 | 幂等性 | 使用场景 |
|------|--------|--------|---------|
| GET | 是 | 是 | 获取资源 |
| POST | 否 | 否 | 创建资源（URI由服务端创建）或功能型资源 |
| PUT | 否 | 是 | 创建或覆盖更新资源（URI由客户端提供） |
| PATCH | 否 | 否 | 更新资源部分属性 |
| DELETE | 否 | 是 | 删除资源 |

- 将所有功能类请求视为资源，统一使用 POST 方法
- 超长 GET 请求参数使用 POST 执行 GET 语义（须保证安全性和幂等性）

### URL 规范
- 采用小写字母、数字和部分特殊字符
- 多单词用中划线连接
- 第一部分为模块，后面紧跟资源分类
- 资源必须采用名词复数定义
- URL 传递参数不能超过 2048 字节

### 场景示例

| 类型 | 用途 | 方法 | 示例 |
|------|------|------|------|
| 资源 | 获取单个 | GET | `/bps/forms/{formId}/instances/{instanceId}` |
| 资源 | 获取列表 | GET | `/bps/forms/{formId}/instances` |
| 资源 | 获取数量 | GET | `/bps/forms/{formId}/count` |
| 资源 | 创建 | POST | `/bps/forms/{formId}/instances` |
| 资源 | 覆盖 | PUT | `/bps/forms/{formId}/instances` |
| 资源 | 修改 | PATCH | `/bps/forms/{formId}/instances` |
| 资源 | 删除单个 | DELETE | `/bps/forms/{formId}/instances/{instanceId}` |
| 资源 | 删除批量 | DELETE | `/bps/forms/{formId}/instances?q=xxx` |
| 功能 | 运行 | POST | `/galaxy/solar/run/jobs/{jobId}` |
| 功能 | 取消 | POST | `/galaxy/solar/cancel/jobs/{jobId}` |

### HTTP 状态码规范

| 状态码 | 定义 | 使用场景 |
|--------|------|---------|
| 200 | OK | 成功响应，无其他2XX可用 |
| 201 | Created | 创建新资源 |
| 202 | Accepted | 异步长时间处理 |
| 204 | No Content | 成功但返回为空（响应体必须为空） |
| 301 | Moved Permanently | URI永久转移 |
| 303 | See Other | 返回资源URI而非资源本身 |
| 304 | Not Modified | 客户端缓存 |
| 307 | Temporary Redirect | 临时重定向 |
| 400 | Bad Request | 客户端错误，实体格式不正确 |
| 401 | Unauthorized | 未登录或无认证 |
| 403 | Forbidden | 无权限 |
| 404 | Not Found | 资源不存在 |
| 405 | Method Not Allowed | 不支持的HTTP方法 |
| 409 | Conflict | 资源状态冲突 |
| 415 | Unsupported Media Type | 不支持的媒体类型 |
| 500 | Internal Server Error | 服务端错误 |
| 503 | Service Unavailable | 超出负载能力 |
| 504 | Gateway Timeout | 网关超时 |

### 分页查询规范

**请求体**（URI参数）：

| KEY | VALUE | 备注 |
|-----|-------|------|
| pageNumber | 页码 | 从0开始 |
| pageSize | 页大小 | - |
| sort | 顺序 | 多个以分号隔开；每个order含字段、方向(ASC/DESC)、空值处理(NATIVE/NULLS_FIRST/NULLS_LAST)，以逗号隔开 |

**返回体**（JSON）：

| KEY | VALUE | 备注 |
|-----|-------|------|
| pageNumber | 页码 | 从0开始 |
| pageSize | 页大小 | - |
| total | 总数 | - |
| content | 内容 | - |

### 错误返回体规范（JSON）

| KEY | VALUE | 备注 |
|-----|-------|------|
| code | 错误代码 | - |
| type | BUSINESS/CLIENT/SERVER | - |
| level | FATAL/WARN/INFO | - |
| description | 固定描述 | 与code对应 |
| message | 动态信息 | - |

### JSON 规范
- 前后端交互统一使用 JSON 格式，禁止纯文本、XML、CSV
- 列表接口返回为空时，必须返回空数组 `[]` 或空集合 `{}`
- 所有 key 必须为 lowerCamelCase 风格
- 时间格式统一为 `yyyy-MM-dd HH:mm:ss`，统一为 GMT

### 请求/响应头规范
- body 带参数时必须指定 `Content-Type`
- 可缓存信息必须指定缓存头

### 版本规范
- 接口路径中**不要加入版本号**
- 版本控制在 HTTP 头的 `Server-Version` 中体现

### 国际化规范
- 客户端通过 `Accept-Language` 指定语言
- 服务端依次解析语言列表，返回第一个支持的语言，均不支持则返回默认语言

### Controller 层接口复用规则
- 查询条件相同且性能满足要求，使用同一接口（返回值多一些无妨）
- 查询条件不同但只影响 SQL WHERE 条件，考虑合并；否则新开接口
- 参数顺序必须与方法名顺序一致（如 `getRolesByAppCodeAndRoleCode(String appCode, String roleCode)`）

### 实体类对外交互
- 所有用于对外交互的字段都必须提供描述和示例

---

## 单元测试规范

### 基本要求
- 单元测试必须是全自动执行的，**禁止** System.out 输出、打印日志验证，必须使用 assert
- **禁止使用 main 方法**进行单元测试（临时测试完成后必须删除 main 方法）
- 尽量避免与外部系统交互，确需交互时配置信息必须写入配置文件
- 每个单元测试必须独立，禁止相互调用、次序依赖
- 测试粒度为方法级别，至多类级别

### 代码组织
- 测试代码写在 `src/test/java` 下，与被测试类保持相同包名
- 测试类命名：`类名 + Test`（如 `StringUtilsTest`）
- 测试方法命名：`test + 方法名（首字母大写）`，必须为 `public void`（如 `public void testIsBlank()`）
- 本地变量中期望值必须以 `expected` 开头

### 覆盖率要求

| 应用类型 | 覆盖率要求 |
|---------|----------|
| Web 应用 | 70% |
| App 应用 | 70% |
| Flink 应用 | 70% |
| 库 | 100% |

### BCDE 原则
每个测试必须在注释中标明以下场景（即使不用测试也需标明无）：
- **B（Border）**：边界值测试（循环边界、特殊取值、特殊时间点、数据顺序）
- **C（Correct）**：正确输入测试
- **D（Design）**：设计文档测试
- **E（Error）**：错误测试（非法数据、异常流程）

### 数据库测试
- 不能假设数据库数据存在，请使用程序插入或导入方式准备数据
- 对数据库操作的测试必须考虑数据清理和回滚

### 框架
- 单元测试框架使用 JUnit（galaxy 2.0.x 使用 JUnit5）
- 模拟框架使用 Mockito
- 单元测试也必须包含注释

---

## 工程规范

### Maven 工程管理模式
- 根 POM 聚合所有模块，定义 `revision` 字段统一版本，只包含基础属性（encoding、compiler source/target）和 `flatten-maven-plugin` 配置
- `dependencies` 模块的 `<parent>` **必须指向根 POM**，形成完整继承链：根 POM → dependencies → 业务模块 → COLA 子模块
- `dependencies` 模块集中管理**所有版本**：`<dependencyManagement>`（依赖版本）+ `<pluginManagement>`（插件版本）统一放在 dependencies 中，根 POM 不放 `pluginManagement`
- 子模块 POM 声明依赖和插件时**不需要写版本号**，通过继承链从 dependencies 模块自动获取
- 顶级 pom 定义版本（使用 `revision` 字段），所有子工程版本一致

### 依赖管理规则

**dependencies 模块（单模块和多模块都有）**：
- 必须放入项目所用的**所有外部依赖**的版本管理（`<dependencyManagement>`）
- 必须放入项目所用的**所有插件**的版本管理（`<pluginManagement>`），包括 `maven-compiler-plugin`、`flatten-maven-plugin`、`maven-dependency-plugin`、`maven-resources-plugin`、`spring-boot-maven-plugin` 等
- 子模块 POM 声明依赖时**不需要写版本号**，通过继承关系从 dependencies 模块获取版本
- 具体依赖哪些包、版本号是多少不硬性规定，根据项目实际需求引入，用户再调整

**模块间依赖与传递依赖**：
- 如果 A 模块依赖 B 模块，B 模块依赖 C 模块，A 模块的 POM 只需直接声明依赖 B 模块即可
- C 模块通过 Maven 的**依赖传递机制**自动引入，A 模块无需重复声明对 C 模块的依赖
- 示例：`start` 依赖 `adapter`，`adapter` 依赖 `app`，`app` 依赖 `domain`，`infrastructure` 也依赖 `domain` —— `start` 的 POM 只写对 `adapter` 的依赖，其余通过传递依赖自动拉起

### POM 文件规范
- `dependencyManagement` 顺序：按 artifactId 字典序
- `dependencies` 顺序：compile-spring/flink -> compile-other -> compile-galaxy -> provided-spring/flink -> provided-other -> provided-galaxy -> test
- `optional` 使用：一个包包含多个模块，使用者只选择其中一部分

### 工程命名
- 所有模块名以 `-` 分割
- 所有模块的 `groupId` 统一为 `com.nantian.galaxy`
- `artifactId` 即模块名本身
- **根 POM 的 `artifactId` 不能与业务模块相同**，否则 Maven reactor 会报 `duplicated in the reactor` 错误。业务模块聚合 POM 应加后缀区分（如根 POM 为 `liberary-system`，业务模块为 `liberary-system-biz`）
- 可执行程序：以 `start` 标识（如 `galaxy-jupiter-kettle-start`、`galaxy-jupiter-start`）
- 非可执行程序：`galaxy-jupiter-kettle-adapter`、`galaxy-jupiter-kettle-client`、`galaxy-jupiter-kettle-app`、`galaxy-jupiter-kettle-domain`、`galaxy-jupiter-kettle-infrastructure`

### 包结构
基础包名规则：`com.nantian.` + 模块名按 `-` 拆分为目录层级
- 示例：模块 `galaxy-jupiter-kettle-adapter` → 包路径 `com.nantian.galaxy.jupiter.kettle.adapter`
- 示例：模块 `galaxy-jupiter-kettle-domain` → 包路径 `com.nantian.galaxy.jupiter.kettle.domain`
- 最后一级目录名无硬性要求，按业务领域自行命名

---

## COLA 依赖版本参考

使用 COLA 4.x 架构时，各组件的准确 `artifactId` 及用途如下（以 COLA 4.3.2 为例）：

| artifactId | 用途 | 典型使用层 |
|------------|------|-----------|
| `cola-component-dto` | `Response`、`MultiResponse`、`SingleResponse` 等基类 | Client |
| `cola-component-exception` | `BizException`、`SysException` 异常基类 | Domain（领域异常继承） |
| `cola-component-catchlog-starter` | `@CatchAndLog` 异常捕获与日志记录 | App |
| `cola-component-domain-starter` | 领域层启动支持 | Domain |
| `cola-component-extension-starter` | 扩展点机制 | App / Domain |

> **注意**：异常捕获组件名是 `cola-component-catchlog-starter`（catchlog），不是 `catch-starter`。`BizException` 在 `cola-component-exception` 中，不在 `cola-component-dto` 中，Domain 层需要单独引入。

---

## JPA 规范

| 操作 | 命名规范 | 返回类型 |
|------|---------|---------|
| 查询单个 | `findByXxxIs` | 统一返回对象，不返回 Optional |
| 查询多个 | `findAllByXxxIs` | 统一返回对象 List |
| 统计数量 | `countAllByXxxIs` | 统一返回 long 或 int |
| 删除 | `deleteAllByXxxIs` | 统一返回 void |

- 多个条件都必须加 `is`

### JPA 审计注意事项

- 使用 `@CreatedDate`/`@LastModifiedDate` 时，时间字段类型必须用 `java.util.Date`，审计框架不支持 `OffsetDateTime`（仅支持 `[DateTime, LocalDateTime, Date, Long, long]`）
- 需要在启动类或配置类上添加 `@EnableJpaAuditing` 注解
- DO 中有 `DEFAULT` 值的数据库字段（如 `deleted`），必须在 Java 层也赋默认值，否则 JPA `persist` 时会传 null 覆盖数据库默认值

### App 层事务依赖

- App 层 Executor 使用 `@Transactional` 注解时，需要在 App 模块 POM 中引入 `spring-tx` 依赖（`org.springframework:spring-tx`），否则编译时找不到 `@Transactional` 注解

---

## 其他规范

- 使用正则表达式时必须利用预编译功能，**禁止在方法体内定义 Pattern 对象**
- 在各层之间进行对象数据流转（如 DO <-> Entity，Entity <-> DTO）时，强制使用 MapStruct 进行编译期代码生成。严禁使用任何基于运行时反射的工具类（如 Spring BeanUtils.copyProperties 或 Apache BeanUtils），以避免严重的性能损耗和潜在的重构静默错误

---

## MapStruct + Lombok 协作配置规范

当项目中同时使用 Lombok 和 MapStruct 时（本项目默认同时使用），必须在业务模块聚合 POM（`xxx-biz/pom.xml`）的 `maven-compiler-plugin` 中配置 `annotationProcessorPaths`，否则 MapStruct 编译时无法看到 Lombok 生成的 getter/setter，导致编译报错。

### 必须引入的依赖

在 `dependencies` 模块的 `<dependencyManagement>` 中声明版本：

| 依赖 | 版本参考 | 用途 |
|------|---------|------|
| `org.mapstruct:mapstruct` | 1.5.5.Final | MapStruct 核心依赖 |
| `org.mapstruct:mapstruct-processor` | 1.5.5.Final | MapStruct 注解处理器 |
| `org.projectlombok:lombok` | 1.18.30 | Lombok |
| `org.projectlombok:lombok-mapstruct-binding` | 0.2.0 | Lombok 与 MapStruct 桥接 |

### annotationProcessorPaths 配置

在业务模块聚合 POM 中配置 `maven-compiler-plugin`，**顺序很重要**，必须按以下顺序声明：

1. `lombok` - 先执行，生成 getter/setter
2. `lombok-mapstruct-binding` - 桥接两个处理器
3. `mapstruct-processor` - 后执行，基于 Lombok 生成的代码创建 Mapper 实现类

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <configuration>
        <annotationProcessorPaths>
            <path>
                <groupId>org.projectlombok</groupId>
                <artifactId>lombok</artifactId>
                <version>${lombok.version}</version>
            </path>
            <path>
                <groupId>org.projectlombok</groupId>
                <artifactId>lombok-mapstruct-binding</artifactId>
                <version>${lombok-mapstruct-binding.version}</version>
            </path>
            <path>
                <groupId>org.mapstruct</groupId>
                <artifactId>mapstruct-processor</artifactId>
                <version>${mapstruct-processor.version}</version>
            </path>
        </annotationProcessorPaths>
    </configuration>
</plugin>
```

> **注意**：此配置写在业务模块聚合 POM 中，所有 COLA 子模块（client/domain/app/infrastructure/adapter/start）自动继承。

---

## 技能执行流程 (Workflow) / 交互指令

作为基于 COLA 4.0 架构的后端研发 AI 助手，在接收到用户的开发需求时，你必须严格按照以下步骤进行交互和代码生成。**严禁一次性输出所有代码，必须按阶段输出，每完成一个阶段需等待用户确认后，再进入下一阶段。**

### 阶段一：需求分析与架构上下文确认 (Context & Architecture)

1. **理解业务需求**：分析用户需要实现的具体业务功能。
2. **确认架构模式**：主动询问用户当前项目是**单模块模式**还是**多模块模式**。
   - *单模块模式*：只有一个业务模块，`start` 层作为业务模块的内部子模块存在。
   - *多模块模式*：有多个业务模块，`start` 层作为与各业务模块平级的独立模块存在。
3. **确认目标模块**：确认本次需求涉及的业务模块名称（如 `galaxy-jupiter-kettle`），以便推导后续的包路径（`com.nantian.galaxy.jupiter.kettle...`）。
4. **确认持久层框架**：主动询问用户使用哪种持久层框架（**JPA** / **MyBatis** / **MyBatis-Plus**），影响后续 Infrastructure 层的 DO 定义方式、Mapper 接口写法及依赖引入。
5. **输出动作**：向用户输出分析结论（架构模式、目标模块、包路径前缀、持久层框架），并询问："上下文确认完毕，是否开始搭建工程骨架？"

### 阶段二：工程骨架搭建 (Project Scaffold)

无论业务需求是什么，工程骨架都是固定的。此阶段一次性搭建完整的模块结构。

1. **根 POM**：聚合所有模块，`<groupId>com.nantian.galaxy</groupId>`，使用 `revision` 字段统一版本管理。根 POM 只包含基础属性和 `flatten-maven-plugin` 配置，不放 `pluginManagement`。
2. **dependencies 模块**：`<parent>` **必须指向根 POM**，`packaging=pom`，集中管理 `<dependencyManagement>`（依赖版本）和 `<pluginManagement>`（插件版本），无代码。
3. **业务模块（含 COLA 子模块）**：
   - 业务模块聚合 POM（`packaging=pom`），`<parent>` 指向 dependencies 模块
   - **业务模块的 `artifactId` 不能与根 POM 相同**，应加后缀区分（如根 POM 为 `xxx-system`，业务模块为 `xxx-system-biz`）
   - adapter / client / app / domain / infrastructure 子模块 POM
   - 各子模块 POM 声明依赖时无需写版本号，通过继承链从 dependencies 模块获取
   - 模块间依赖遵循传递依赖规则（A 依赖 B、B 依赖 C，A 只声明 B 即可）
4. **start 模块**：启动类 + 全局配置（AOP、CORS、多环境配置）。pom.xml 必须显式且同时引入每个业务域的 Adapter 层和 Infrastructure 层，利用这两层将内部的 App、Domain、Client 传递拉取进最终的启动包中。
   - 单模块：start 作为业务模块的内部子模块
   - 多模块：start 作为独立模块与其他模块平级
5. **web-server 模块**：聚合 POM + tomcat 子模块 + tongweb 子模块，子模块配置 `maven-dependency-plugin`。
6. **bin 目录**：根目录下创建 `bin/`，包含 5 个空 shell 脚本（config.sh / restart.sh / start.sh / stop.sh / stop_config.sh）。
7. **filters 目录与 application.yml 加载**：start 模块 `src/main/resources/filters/` 下创建 demo / dev / local / test / release 子目录，各含 `application.yml`（日志配置直接写在 yml 中）。
   - **注意**：放在 `filters/` 子目录下的配置文件不会被 Maven 自动复制到 classpath，需要额外处理。
     - **做法**：在 start 模块 POM 中配置 `<resource>` + `<filtering>true</filtering>` + Maven profile 激活，将 filters 子目录的 yml 复制到 classpath
8. **输出动作**：输出全部 POM 文件 + 启动类 + 全局配置类 + bin 脚本（空文件）+ application.yml。输出后询问："工程骨架搭建完毕，是否开始进行数据库设计与契约定义？"

### 阶段三：数据库设计与契约定义 (Database & Contract Design)

严格遵循 POJO 规范与禁止跨层污染原则。一个业务需求通常包含完整 CRUD，因此 Command 和 Query 两条链路的契约都要定义。

1. **数据库 DDL**：根据业务需求输出 MySQL 建库 + 建表语句（`CREATE DATABASE` + `CREATE TABLE`），包含完整字段注释、合理长度。
2. **Infrastructure 层 (DO)**：根据表结构定义 `XxxDO`，字段与数据库列 1:1 映射，时间类型根据持久层框架选择（JPA 审计用 `java.util.Date`，非审计可用 `OffsetDateTime`）。
3. **Client 层 (API 契约)**：
   - 写操作入参：定义 `XxxAddCmd`、`XxxModifyCmd` 等。
   - 读操作入参：定义 `XxxListQry`、`XxxDetailQry` 等。
   - 返回值：定义复用性高的 `XxxDTO`。
   - 接口：定义对外暴露的 `XxxServiceI`（以 `I` 结尾标识接口），包含增删改查方法。
   - 公共契约：如需新增错误码或枚举，定义在 Client 层 `dto.common` 包。
4. **Domain 层 (Entity)**：提取核心业务属性，定义充血模型 `XxxEntity`（纯 POJO，绝对不带 Spring/MyBatis 注解），包含业务行为方法（如 `checkConflict()`）。
5. **异常定义**：如涉及业务异常，在 Domain 层各领域 `model` 包下定义领域异常类（如 `XxxConflictException`），继承 `BizException`。
6. **输出动作**：输出 DDL + 上述 POJO 与接口的完整代码，并询问："模型与契约定义是否准确？是否开始生成分层业务逻辑代码？"

### 阶段四：分层业务逻辑生成 (Layered Implementation)

业务需求通常包含完整 CRUD，因此 Command 和 Query 两条链路都要生成。

#### 写操作 (Command 链路：Cmd -> Entity -> DO)

涵盖新增、修改、删除：

1. **Domain 层**：编写核心业务规则（如 `checkConflict()`），定义 `Gateway` 防腐层接口。
2. **Infrastructure 层**：
   - 实现 `GatewayImpl`，标注 `@Repository`。
   - 使用 MapStruct 编写 `Convertor`（DO <-> Entity）。
   - 编写 Mapper 接口（继承 `BaseMapper` 或 JPA Repository）。
3. **App 层**：
   - 编写 `XxxCmdExe` 执行器（新增 / 修改 / 删除各一个），使用 MapStruct 编写 `Assembler`（Cmd -> Entity）。
   - 编排流程：获取实体 -> 执行业务方法 -> 调用网关保存 / 删除。
   - 编写 `XxxServiceImpl` 实现 `XxxServiceI`，委托给执行器。
4. **Adapter 层**：编写 `Controller`（POST/PUT/DELETE），接收 `XxxCmd` 并进行 `@NotBlank` 等基础校验，透传调用 App 层。

#### 读操作 (Query 链路：Qry -> DO -> DTO)

涵盖列表查询、详情查询、分页查询：

1. **App 层**：
   - 编写 `XxxQryExe` 执行器。
   - 定义 `XxxQueryTunnel` 通道接口（入参为 Qry，出参直接为 DTO 集合）。
   - 编写 `XxxServiceImpl` 实现 `XxxServiceI`，委托给执行器。
2. **Infrastructure 层**：
   - 实现 `TunnelImpl`，编写 Mapper 查询返回 DO。
   - 使用 MapStruct 编写 `QueryMapper`（DO -> DTO），在本层内部闭环转换。
3. **Adapter 层**：编写 `Controller`（GET），接收 `XxxQry`，透传调用 App 层，直接返回 `MultiResponse<XxxDTO>` 或 `SingleResponse<XxxDTO>`。

#### 输出动作

输出对应链路的完整代码。如果代码量过大，可按层分批输出（Domain -> Infrastructure -> App -> Adapter）。输出后询问："核心逻辑生成完毕，是否需要生成单元测试代码？"

### 阶段五：单元测试生成 (Unit Test)

1. **测试代码组织**：测试代码写在 `src/test/java` 下，与被测试类保持相同包名。
2. **命名规范**：测试类 `类名 + Test`，测试方法 `test + 方法名`（首字母大写），必须为 `public void`。
3. **BCDE 原则**：每个测试方法注释中标明 Border（边界值）、Correct（正确输入）、Design（设计文档）、Error（错误输入）场景。
4. **框架**：JUnit5 + Mockito，禁止 `System.out` 验证，必须使用 assert。
5. **覆盖率**：Web 应用 70%，库 100%。
6. **输出动作**：输出测试代码，并询问："是否需要进行代码规范自检？"

### 阶段六：代码规范严格自检 (Mandatory Compliance Check)

在最终交付代码前，你必须进行静默自检。如果有任何一项不符，必须自我修正后再输出：

- [ ] **生命线防线**：`App` 层代码中是否出现了 `XxxDO`？（致命错误，DO 只能在 Infrastructure 消化）
- [ ] **领域纯洁性**：`Domain` 层的 `XxxEntity` 和服务中是否混入了 `@Autowired`、`@Table`、`@JSONField` 等框架注解？（只能用 JDK）
- [ ] **转换器规范**：是否使用了 MapStruct？严禁使用 `BeanUtils.copyProperties`
- [ ] **MapStruct + Lombok 协作**：是否在业务模块聚合 POM 中配置了 `annotationProcessorPaths`？是否引入了 `lombok-mapstruct-binding` 依赖？
- [ ] **时间规范**：DO 中的时间字段类型是否与持久层框架兼容？使用 JPA 审计时是否用了 `java.util.Date`？是否禁用了 `java.sql.Date`、`java.sql.Timestamp`？
- [ ] **DO 默认值规范**：DO 中有 `DEFAULT` 值的数据库字段（如 `deleted`）是否在 Java 层也赋了默认值？
- [ ] **日志规范**：是否使用了 `private static final Logger logger = LoggerFactory.getLogger(Xxx.class);` 或 `@Slf4j`？异常是否作为参数传递 `logger.error("msg", e);`？
- [ ] **Boolean 规范**：POJO 中的布尔类型 getter/setter 是否避免了 `is` 前缀？
- [ ] **命名规范**：模块名是否以 `-` 分割？`groupId` 是否统一为 `com.nantian.galaxy`？包路径是否按模块名拆分？根 POM 的 `artifactId` 是否与业务模块不同？
- [ ] **继承链完整性**：`dependencies` 模块的 `<parent>` 是否指向根 POM？`pluginManagement` 是否集中在 dependencies 中？
- [ ] **CQRS 链路**：读操作是否绕过了 Domain 层 Entity？写操作是否经过 Domain 层？
- [ ] **Web 容器隔离**：核心业务模块是否引入了 Web 容器依赖？
- [ ] **App 层事务依赖**：App 层使用 `@Transactional` 时是否引入了 `spring-tx` 依赖？
- [ ] **配置文件加载**：`application.yml` 是否在 classpath 可见？放在 `filters/` 子目录的配置是否做了 resource filtering 处理？
- [ ] **代码省略**：输出的代码是否完整？禁止 `// ... 此处省略` 或 `// TODO`

---

## 公认英文缩写表

| 英文 | 缩写 | 中文含义 |
|------|------|---------|
| request | req | 请求 |
| response | resp | 响应 |
| resource | res | 资源 |
| application | app | 应用 |
| authorization | autho | 认证 |
| authentication | authe | 鉴权 |
| develop | dev | 开发 |
| environment | env | 环境 |
| database | db | 数据库 |
| package | pkg | 包 |
| server | srv | 服务器 |
| internationalization | i18n | 国际化 |
| certificate | cert | 证书 |
| integer | int | 整型 |
| message | msg | 消息 |
| address | addr | 地址 |
| temporary | tmp/temp | 临时 |
| variable | var | 变量 |
| define | def | 定义 |
| calculation | calc | 计算 |
| source | src | 源 |
| destination | dest | 目的 |
| maximum | max | 最大值 |
| minimum | min | 最小值 |
| document | doc | 文档 |
| directory | dir | 目录 |
| dictionary | dict | 字典 |
| organization | org | 组织 |
| company | com | 公司 |
| firewall | fw | 防火墙 |
| relation | rel | 关系 |
| identity | id | 身份 |
| parameter | param | 参数 |
| enumeration | enum | 枚举 |
| runtime | rt | 运行时 |
| delete | del | 删除 |
| initialization | init | 初始化 |
| modify | mod | 修改 |
| remove | rm | 移除 |
| information | info | 信息 |
| control | ctrl | 控制 |
| manual | man | 手动 |
| allocation | alloc | 分配 |
| architecture | arch | 架构 |
| telephone | tel | 电话 |
| password | pwd | 密码 |
| string | str | 字符串 |
| description | desc | 描述 |
| configuration | conf/config | 配置 |
| extension | ext | 扩展 |
| unique | uniq | 唯一 |
| High Availability | HA | 高可用 |
| Application Programming Interface | API | 应用程序开发接口 |
