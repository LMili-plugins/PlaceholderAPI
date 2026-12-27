# PlaceholderAPI — LMili 适配版

- 原仓：https://github.com/PlaceholderAPI/PlaceholderAPI （克隆时版本
  `2.12.4-DEV`，manifest 写的 2.11.6 已过期，本适配版版本号定为
  `2.12.4-lmili.1`）
- 协议：GPL-3.0，保留原仓 `LICENSE` 与署名
- LMili 插件 id：`lmili.placeholderapi`

## 改动

- 新增 `src/main/resources/lmili.json`（进 jar 根）：id
  `lmili.placeholderapi`，通用插件声明
  `mainClass: me.clip.placeholderapi.PlaceholderAPIPlugin`，trust `LOCAL`。
- `plugin.yml`：已有 `folia-supported: true`，新增 `mili-supported: true`。
- 调度：上游已有完整的 Folia 调度实现（`scheduler/folia/FoliaScheduler`，
  Global/Region/Entity/Async scheduler）。LMili 基于 Folia、同样提供这套
  Folia scheduler，因此走 Folia 路径：在 `UniversalScheduler` 加 LMili
  检测（`fun.bm.mili.api.Mili` 类存在），命中时明确选 `FoliaScheduler`，
  不落到 Paper/Bukkit 调度。未引入 lmili-api 依赖（无代码引用
  `Mili.scheduler()`）。
- 版本号 `2.12.4-DEV-<BUILD_NUMBER>` 改为 `2.12.4-lmili.1`（原写法本地
  构建 jar 名会带 `DEV-null`）。
- 新增 CI `.github/workflows/build-release.yml`（删上游 workflow）：
  `bash gradlew --no-daemon shadowJar -x test`，发
  `build/libs/PlaceholderAPI-*.jar`。

## 已知限制（未改，如实记录）

- eCloud 扩展下载仍用自建线程池：`CloudExpansionManager` 的
  `Executors.newCachedThreadPool`（`placeholderapi-io-*`），以及
  `CommandDump` / `LocalExpansionManager` 的
  `CompletableFuture.supplyAsync`（common pool）。这些是文件/网络 IO，
  未改走统一调度，不假装合规。
- 内嵌 bStats 自带线程，未改。
- 扩展（expansion）本身的线程行为不在本适配范围内。

## 验证

- 本地未跑构建（按流程用 CI 试错）：只做了静态核查——`lmili.json` 位置与
  内容、`mainClass` 为真实主类、workflow YAML 语法、调度调用点 grep 复核。
- CI：`.github/workflows/build-release.yml`，JDK 25，push `main` 与
  `workflow_dispatch` 均用 softprops 发 release jar
  （tag 为 dispatch 输入或 `build-<run_number>`）。
- 未做 LMili 实机运行验证。
