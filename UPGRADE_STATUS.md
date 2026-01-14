# FirstAid 1.21.11 Forge 升级状态

## 已完成的工作

### 1. 构建配置更新 ✅
- **gradle.properties**
  - Minecraft 版本: 1.20.1 → 1.21.11
  - Forge 版本: NeoForge 47.1.70 → Forge 0.0.0 (本地构建版本)
  - Java 版本: 17 → 21
  - 映射: parchment → official
  - 添加了 TLS 配置以解决网络问题

- **build.gradle**
  - Gradle 插件: net.neoforged.gradle → net.minecraftforge.gradle (6.0.46+)
  - 移除了 Mixin 插件（不需要）
  - 移除了 Parchment 插件（使用 official mappings）
  - 添加了 EventBus 注解处理器
  - 更新了 Java toolchain 为 21
  - 添加了 reobf = false（1.20.6+ 新特性）
  - 添加了 mavenLocal 仓库支持

- **settings.gradle**
  - Maven 仓库: NeoForged → MinecraftForge
  - 禁用了 foojay-resolver（避免 TLS 问题）

- **Gradle Wrapper**
  - 版本: 8.1.1 → 8.10.2（支持 Java 21）

### 2. 资源文件更新 ✅
- **mods.toml**
  - loaderVersion: [26,) → [2,)
  - Minecraft 依赖: 1.20.1 → [1.21.11,1.22)
  - 添加了 Forge 依赖: [53,)
  - 保留了 PlayerRevive 可选依赖

- **模组版本**
  - mod_version: 1.20.1-1.1 → 1.21.11-1.0

### 3. 代码检查 ✅
- 所有 Java 文件中没有 `net.neoforged` 包的导入
- 主类 (FirstAid.java) 使用正确的 `net.minecraftforge` 包
- 网络系统使用 `NetworkRegistry.newSimpleChannel`（API 兼容）
- 事件系统使用标准的 Forge 事件

## 需要注意的 API 变更

### 1. ResourceLocation 构造
在 1.21.x 中，`ResourceLocation` 的构造方法可能有变化：
```java
// 旧方式 (1.20.1)
new ResourceLocation(MODID, "channel")

// 新方式 (1.21.x) - 需要验证
ResourceLocation.fromNamespaceAndPath(MODID, "channel")
```

### 2. Capability 系统
1.21.x 的 Capability 系统可能有重大变更。当前代码使用：
- `RegisterCapabilitiesEvent`
- `AttachCapabilitiesEvent<Entity>`
- `ICapabilityProvider`

需要验证这些 API 在 1.21.11 中是否仍然有效。

### 3. 网络系统
当前使用的网络 API：
```java
NetworkRegistry.newSimpleChannel()
NETWORKING.registerMessage()
PacketDistributor.PLAYER.with()
```

需要验证这些方法签名是否有变化。

## 待完成的工作

### 编译前必须完成
1. **解决网络问题**
   - 当前遇到 TLS 握手失败
   - 建议：使用 GitHub Actions 或其他 CI 环境构建
   - 或者：在网络环境良好的机器上下载依赖

2. **验证 Forge 版本号**
   - 当前使用 0.0.0（从源码构建的默认版本）
   - 需要确认 1.21.11 的正式 Forge 版本号
   - 或者：从 MinecraftForge-1.21.11 源码构建并发布到 mavenLocal

### 编译后需要测试
1. **API 兼容性测试**
   - ResourceLocation 构造
   - Capability 系统
   - 网络消息注册和发送
   - 事件处理

2. **功能测试**
   - 伤害系统
   - 治疗系统
   - 网络同步
   - 客户端 UI
   - 配置系统

3. **Access Transformer 更新**
   - 验证所有访问的字段/方法在 1.21.11 中是否存在
   - 更新 SRG 名称（映射可能变更）

## 构建命令

### 使用 Java 21 构建
```bash
set JAVA_HOME=C:\Program Files\Zulu\zulu-21
gradlew build
```

### 或者在 PowerShell 中
```powershell
$env:JAVA_HOME="C:\Program Files\Zulu\zulu-21"
.\gradlew build
```

## 推荐的下一步

1. **上传到 Git 仓库**
   - 提交所有配置更改
   - 使用 GitHub Actions 或 GitLab CI 构建
   - 云端环境通常没有网络问题

2. **或者手动解决依赖**
   - 在网络良好的环境下载所有依赖
   - 复制到本地 Maven 缓存
   - 使用 `--offline` 模式构建

3. **完成代码更新**
   - 根据编译错误逐个修复 API 变更
   - 重点关注 Capability 系统
   - 更新 Access Transformer

## 文件清单

已修改的文件：
- `gradle.properties`
- `build.gradle`
- `settings.gradle`
- `gradle/wrapper/gradle-wrapper.properties`
- `src/main/resources/META-INF/mods.toml`

未修改但可能需要更新的文件：
- `src/main/java/ichttt/mods/firstaid/**/*.java` (所有 Java 源文件)
- `src/main/resources/META-INF/accesstransformer.cfg`
- `src/main/resources/pack.mcmeta`
