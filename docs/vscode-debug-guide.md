# VS Code 调试 OpenSearch 指南

本文介绍如何在 VS Code 中调试 OpenSearch 源码，包括调试运行中的 OpenSearch 节点、单元测试和集成测试。

---

## 前置条件

### 1. Java 环境

OpenSearch 编译最低需要 **JDK 11**，推荐使用 JDK 17（兼容性更好）。确保环境变量已设置：

```bash
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
```

验证：

```bash
java -version
./gradlew --version
```

### 2. VS Code 插件

在 VS Code 扩展商店安装以下插件：

| 插件 | 作用 |
|------|------|
| **Extension Pack for Java** (Microsoft) | Java 语言支持、调试器、测试运行器 |
| **Gradle for Java** (Microsoft) | Gradle 任务面板、构建支持 |

安装完成后，左侧活动栏会出现 **Gradle** 和 **Testing** 面板。

### 3. 项目构建

首次导入时，让 Gradle 完成同步：

```bash
# 下载依赖并编译，确认环境没问题
./gradlew :server:compileJava
```

---

## 调试配置概览

项目根目录已预置 `.vscode/launch.json` 和 `.vscode/tasks.json`，提供以下几种调试方式：

| 方式 | 适用场景 | 复杂度 |
|------|---------|--------|
| **远程 Attach** | 调试运行中的 OpenSearch 节点 | ⭐ 简单（推荐） |
| **调试测试** | 调试单元测试 / 集成测试 | ⭐ 简单 |
| **直接启动** | 快速验证启动逻辑 | ⭐⭐⭐ 复杂 |

---

## 方式一：远程 Attach 调试 OpenSearch（推荐）

这是 OpenSearch 官方文档推荐的方式。原理是：先用 Gradle 启动 OpenSearch 并开放调试端口，再用 VS Code 连接上去下断点。

### 步骤

#### 1. 启动 OpenSearch 并开启调试端口

在终端执行：

```bash
./gradlew run --debug-jvm
```

日志中会出现：

```
Listening for transport dt_socket at address: 5005
```

**注意**：OpenSearch 启动过程中可能会有**多个 JVM**（如安全配置、密钥库工具等），它们会依次占用 `5005`、`5006`、`5007`... 最终主节点会在某个端口上监听。

#### 2. 在 VS Code 中 Attach

按 `Ctrl+Shift+D` 打开 **Run and Debug** 面板，选择配置：

```
Attach to OpenSearch (port 5005)
```

按 `F5` 启动调试。如果连接失败（端口被临时 JVM 占用），尝试多按几次 `F5`（VS Code 会自动重试），或查看日志确认主节点的实际调试端口。

#### 3. 下断点

在源码中点击行号左侧设置红点，例如：

- `server/src/main/java/org/opensearch/bootstrap/OpenSearch.java` — 启动入口
- `server/src/main/java/org/opensearch/rest/` — REST 请求处理
- `server/src/main/java/org/opensearch/search/` — 搜索逻辑

当 OpenSearch 执行到该位置时，VS Code 会自动暂停。

### 使用 VS Code Task 一键启动（可选）

如果你希望从 VS Code 内部启动带调试的 OpenSearch：

1. `Ctrl+Shift+P` → `Tasks: Run Task`
2. 选择 `gradle: run --debug-jvm`
3. 等日志出现 `Listening for transport dt_socket` 后，按 `F5` Attach

---

## 方式二：调试单元测试 / 集成测试

### 2.1 简单单元测试（推荐）

对于普通单元测试，VS Code 的 **Java Test Runner** 会自动识别测试类。

**操作步骤**：

1. 打开测试文件，例如：
   ```
   server/src/test/java/org/opensearch/bootstrap/BootstrapChecksTests.java
   ```

2. 点击测试方法上方的 `Debug Test` 链接：
   ```java
   public void testBootstrapChecks() { } // ← 方法上方会出现 "Debug Test"
   ```

3. 会自动进入调试模式，可直接单步跟踪。

### 2.2 调试 Gradle Fork 的测试进程

OpenSearch 的某些测试任务会**在独立的 JVM 中运行**（Gradle 的 `forkOptions`）。此时 VS Code 的 `Debug Test` 可能无法直接 attach。

**解决方式**：手动指定调试参数运行测试。

在终端执行：

```bash
./gradlew :server:test \
  --tests "org.opensearch.bootstrap.BootstrapChecksTests" \
  -Dtests.jvm.argline="-agentlib:jdwp=transport=dt_socket,server=y,suspend=y,address=*:8000"
```

终端会暂停并等待调试器连接：

```
Listening for transport dt_socket at address: 8000
```

然后在 VS Code 中选择配置 `Debug Gradle Test (attach 8000)` 并按 `F5`。

**提示**：`suspend=y` 表示测试会暂停直到调试器连接。如果你想先启动测试再 attach，可以改为 `suspend=n`。

### 2.3 调试 REST 集成测试

REST 测试通常需要一个运行中的 OpenSearch 集群。推荐**组合使用**方式一和方式二：

1. 终端启动集群：`./gradlew run --debug-jvm`
2. VS Code Attach 到集群
3. 另一个终端运行 REST 测试：`./gradlew :rest-api-spec:integTest --tests "*"`

这样你可以在集群代码中下断点，观察 REST 请求进来后的处理流程。

---

## 方式三：直接启动 OpenSearch（Launch）

如果你只是想快速验证启动流程，而不需要完整集群环境，可以用 VS Code 直接启动主类。

**限制**：
- 不会加载 `modules/` 和 `plugins/`
- 不会走 Gradle `testClusters` 的完整初始化逻辑
- 适合调试 `Bootstrap.java` 或配置解析逻辑

**操作步骤**：

1. 按 `Ctrl+Shift+D` 打开调试面板
2. 选择配置 `Launch OpenSearch (local dev)`
3. 按 `F5`

该配置已预置基础 JVM 参数（G1GC、SecurityManager、module exports 等），但如需模拟生产环境，请使用方式一。

---

## 推荐断点位置

| 文件路径 | 作用 |
|---------|------|
| `server/.../bootstrap/OpenSearch.java:main()` | 程序入口 |
| `server/.../bootstrap/Bootstrap.java:setup()` | 启动初始化 |
| `server/.../node/Node.java:<init>()` | 节点构造 |
| `server/.../rest/RestController.java:dispatchRequest()` | REST 请求分发 |
| `server/.../search/SearchService.java:executeQueryPhase()` | 搜索执行 |
| `server/.../indices/IndicesService.java:createIndex()` | 创建索引 |
| `server/.../cluster/ClusterService.java:doStart()` | 集群服务启动 |

---

## 常见问题

### 1. `JAVA_HOME` 未设置或版本不对

**现象**：Gradle 同步失败，或提示 `Java version mismatch`。

**解决**：

```bash
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
```

或在 VS Code `settings.json` 中：

```json
{
  "java.home": "/usr/lib/jvm/java-17-openjdk-amd64"
}
```

### 2. Attach 后立刻断开

**现象**：连接上 5005 后几秒就断了。

**原因**：OpenSearch 启动时会启动多个临时 JVM（如 keystore 初始化），5005 被第一个临时进程占用，它结束后连接就断了。

**解决**：

- 多按几次 `F5` 自动重连
- 或等日志稳定后，查看主节点实际占用的端口（通常是最后一个出现的 `Listening for transport dt_socket`）

### 3. 断点不生效（显示灰色空心圆）

**现象**：设置的断点没有红点，或显示空心圆。

**原因**：

- 代码和运行的 class 不一致（没重新编译）
- 运行的是不同模块的代码

**解决**：

```bash
./gradlew :server:compileJava
```

然后重新 Attach。

### 4. 调试测试时端口被占用

**现象**：`-Dtests.jvm.argline=address=*:8000` 报错端口已被占用。

**解决**：换一个端口，如 `address=*:8001`，并同步修改 `launch.json` 中的 attach 端口。

### 5. Windows WSL 环境下路径问题

如果你在用 WSL + VS Code Remote：

- 确保在 WSL 终端中启动 `./gradlew run --debug-jvm`
- VS Code 通过 Remote-WSL 连接，Attach 的 `localhost` 就是 WSL 本地，无需额外配置

---

## 配置说明

### `.vscode/launch.json`

```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "java",
            "name": "Attach to OpenSearch (port 5005)",
            "request": "attach",
            "hostName": "localhost",
            "port": 5005
        },
        {
            "type": "java",
            "name": "Debug Gradle Test (attach 8000)",
            "request": "attach",
            "hostName": "localhost",
            "port": 8000
        },
        {
            "type": "java",
            "name": "Launch OpenSearch (local dev)",
            "request": "launch",
            "mainClass": "org.opensearch.bootstrap.OpenSearch",
            "projectName": "server",
            "cwd": "${workspaceFolder}/server",
            "vmArgs": [
                "-Xms1g",
                "-Xmx1g",
                "-XX:+UseG1GC",
                "-XX:G1ReservePercent=25",
                "-XX:InitiatingHeapOccupancyPercent=30",
                "-XX:+HeapDumpOnOutOfMemoryError",
                "-Djava.security.manager=allow",
                "-Djava.util.concurrent.ForkJoinPool.common.threadFactory=org.opensearch.secure_sm.SecuredForkJoinWorkerThreadFactory",
                "--add-modules=jdk.incubator.vector",
                "--add-exports=jdk.compiler/com.sun.tools.javac.api=ALL-UNNAMED",
                "--add-exports=jdk.compiler/com.sun.tools.javac.file=ALL-UNNAMED",
                "--add-exports=jdk.compiler/com.sun.tools.javac.parser=ALL-UNNAMED",
                "--add-exports=jdk.compiler/com.sun.tools.javac.tree=ALL-UNNAMED",
                "--add-exports=jdk.compiler/com.sun.tools.javac.util=ALL-UNNAMED"
            ]
        }
    ]
}
```

### `.vscode/tasks.json`

提供了 `gradle: run --debug-jvm` 等快捷任务，可从 `Ctrl+Shift+P` → `Tasks: Run Task` 中运行。

---

## 快速参考卡

| 我想调试... | 操作命令 |
|------------|---------|
| 运行中的 OpenSearch | `./gradlew run --debug-jvm` → F5 Attach |
| 单个测试类 | 点击 `Debug Test` 链接 |
| Fork 的测试进程 | `./gradlew test --tests "..." -Dtests.jvm.argline="-agentlib:jdwp=...:8000"` → Attach 8000 |
| REST 集成测试 | `./gradlew run --debug-jvm` + `./gradlew :rest-api-spec:integTest` |
| 启动流程 | F5 选择 `Launch OpenSearch (local dev)` |

---

> **提示**：OpenSearch 代码量巨大，调试时善用 **条件断点**（右键断点输入表达式）和 **日志断点**（不断程序只打印日志），可以大幅提升效率。
