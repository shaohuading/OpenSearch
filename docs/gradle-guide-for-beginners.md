# Gradle 入门指南（针对 OpenSearch 多模块项目）

## 什么是 Gradle

**Gradle** 是一个开源的**自动化构建工具**，主要用于 Java、Kotlin 等 JVM 项目的编译、测试、打包和部署。

你可以把它理解为项目的"**自动化管家**"——你告诉它项目的结构、依赖和构建规则，它就会帮你完成编译代码、下载依赖库、运行测试、生成可执行文件等繁琐工作。

---

## 核心概念

### 1. 与同类工具对比

| 工具 | 特点 | 配置方式 |
|------|------|----------|
| **Gradle** | 灵活、高性能、支持增量构建 | Groovy / Kotlin DSL（代码式配置） |
| Maven | 约定优于配置、生态成熟 | XML（声明式配置） |
| Ant | 最早期的构建工具，已过时 | XML（过程式配置） |

Gradle 结合了 Maven 的**依赖管理**和 Ant 的**灵活性**，是目前大型 Java 项目的首选。

---

### 2. OpenSearch 中的 Gradle 文件

以 OpenSearch 项目为例，关键文件各司其职：

| 文件 | 作用 |
|------|------|
| `build.gradle` | 根项目的构建脚本，定义全局依赖、插件、任务规则 |
| `settings.gradle` | 声明所有子模块（如 `server`、`modules`、`plugins`、`client` 等） |
| `gradlew` / `gradlew.bat` | **Gradle Wrapper**，确保所有人使用相同版本的 Gradle，无需手动安装 |
| `gradle.properties` | 构建参数配置（如 JVM 内存、编译选项） |
| `buildSrc/` | 自定义 Gradle 插件和构建逻辑的代码目录 |
| 各子目录下的 `build.gradle` | 子模块的独立构建配置 |

---

### 3. 什么是"多模块项目"

OpenSearch 是一个典型的**多模块（Multi-Project）**项目：

```text
OpenSearch/                    ← 根项目
├── build.gradle               ← 全局配置
├── settings.gradle            ← 注册所有子模块
├── server/                    ← 核心服务模块
│   └── build.gradle
├── modules/                   ← 内置模块（如 ingest、reindex、lang-expression）
│   ├── lang-expression/
│   │   └── build.gradle
│   └── ...
├── plugins/                   ← 官方插件（如 analysis-icu、discovery-azure）
│   └── ...
├── client/                    ← 客户端库
│   └── ...
└── libs/                      ← 共享库
    └── ...
```

**好处**：
- **模块化**：每个模块独立编译、独立测试
- **依赖隔离**：`server` 模块不会意外依赖 `plugins` 的代码
- **增量构建**：只重新编译修改过的模块，节省时间
- **代码复用**：公共逻辑放在 `libs/` 或 `buildSrc/`

---

### 4. Gradle 的核心语法（Groovy DSL）

看一段 OpenSearch 中常见的 `build.gradle` 片段：

```groovy
plugins {
    id 'java'                    // 应用 Java 插件
    id 'opensearch.opensearch-java' // OpenSearch 自定义插件
}

dependencies {
    implementation project(':libs:opensearch-core')  // 依赖本项目的另一个模块
    implementation 'org.apache.lucene:lucene-core:9.7.0'  // 依赖外部库
    testImplementation 'junit:junit:4.13.2'           // 仅测试时使用
}

tasks.named('test') {
    maxHeapSize = '2g'           // 测试时给 JVM 分配 2GB 内存
}
```

- `implementation`：编译和运行时都需要的依赖
- `testImplementation`：仅测试代码需要
- `project(':server')`：依赖同项目下的另一个模块

---

### 5. 常用 Gradle 命令（在 OpenSearch 中）

```bash
# 编译整个项目
./gradlew build

# 只编译，不运行测试
./gradlew compileJava

# 运行所有测试
./gradlew test

# 运行特定模块的测试
./gradlew :server:test

# 运行特定测试类
./gradlew test --tests "org.opensearch.bootstrap.BootstrapChecksTests"

# 启动 OpenSearch（前台运行）
./gradlew run

# 启动并开启远程调试端口 5005
./gradlew run --debug-jvm

# 清理构建产物
./gradlew clean
```

> **注意**：OpenSearch 强制使用 `./gradlew`（Wrapper）而不是系统全局安装的 `gradle` 命令，以确保构建环境一致。

---

### 6. Gradle 在 VS Code 中的体现

当你安装了 **Gradle for Java** 插件后：
- 左侧会出现 **Gradle** 面板，列出所有可执行任务
- 可以直接双击 `run` 任务来启动 OpenSearch
- VS Code 会自动识别 `build.gradle` 中的依赖，提供代码补全和跳转到定义

---

## 一句话总结

> **Gradle 是 Java 项目的"Makefile"**，而 OpenSearch 这样的大型项目利用 Gradle 的**多模块能力**，将庞大的代码库拆分成多个独立编译、协同工作的模块，方便开发和维护。
