# CHANGELOG

## [Unreleased]

### Added

- `apps/qtcloud-devops` 发布链路共修七处缺陷：预发布版本自动带 `--prerelease`、CHANGELOG 空版本段拦截并回填、版本一致性判断忽略构建号（pubspec `0.1.0+4` 不再误报冲突）、新版本段不再追加到文件末尾、Release 正文为空拦截、自动生成内容不混入别的 scope、Unreleased 手写条目搬进版本段
- `docs/gallery` 新增 `release/contract.md` 发布契约（版本号归一化、三份事实源一致、三阶段发布、回滚与预检七项），新开发布阶段，指针至 `1bced7e`

### Changed

- `docs/gallery` `code/init/provider.md` 路由规则改为禁带 `/api/v1` 一类前缀（不带版本段与应用段，路径直接以资源开头），工作流示例同步；指针至 `19eeb8d`
- 上述七处缺陷的根因改到工具箱 `packages/quanttide-devops-toolkit`（`quanttide-devops` 0.5.0）：`append_entry` 落位与空段回填、新增 `unreleased_body` / `normalize_generated_content`、`collect_git_log` 支持按路径收提交、`check_version_consistency` 改用 `versions_equal`；`apps/qtcloud-devops` 删掉对应的壳函数，只留编排与调 LLM，并新增多 scope 夹具仓的验收测试
- `docs/gallery` `code/init/provider.md` 新增「特殊文件」节：CONTRIBUTING（仓根）必写三条数据纪律（必须用 OSS、禁 `tmp/`、禁依赖 profile 等仓作事实源）、README 两份分工四段、AGENTS 四段，指针至 `1c3732d`
- 16 个子模块仓改名，用领域全名 `devops-engineering` 取代缩写 `devops`（对齐 `domains/README.md` 领域清单与其他领域的 `-of-` 命名）：essay、brochure、journal、report、roadmap、handbook、tutorial、history、bylaw、specification、context、gallery、intention、insight、archive、profile
- flutter.md（Service Worker 缓存种子数据）由 `data/profile` 迁往 `docs/gallery` 的 `deploy/`，随迁登记 gallery README 目录与 CHANGELOG；`data/profile` 指针至 `64a6ee9`、`docs/gallery` 指针至 `488e48a`
- 生命周期「开发」阶段名由 `code` 改为 `develop`，与 `quanttide-code`（软件工程）区分：手册 `stage/code.md` 更名为 `stage/develop.md`，生命周期索引、站内链接、`myst.yml` 目录与意图仓的阶段表同步
- 命令改名 `code` → `develop` 未随本次实施，单独排期：已在 `qtcloud-devops` 的 `src/cli/ROADMAP.md` 立项（`[0.13.0]`，破坏性），当前命令仍为 `code`
- 顺带更新 `apps/qtcloud-devops` 指针至 `37171ee`（含远端两项 `rustfmt` 与测试去环境依赖的提交）

## [0.2.3] - 2026-07-07

### Added

- 新增 data/intention 子模块，用于工作意图管理  
- 新增 code-review skill，支持 qtcloud-code review  

### Changed

- 更新多个子模块（qtcloud-devops、docs/handbook、tutorial、journal、qtcloud-code、toolkit）至最新版本，优化路线图、计划文档及审计工具  
- 重构 plan edit 为 plan doctor，并更新相关技能文档  
- 从 CLI 和 toolkit 路线图中移除 unwrap 检查
## [0.2.2] - 2026-07-06

### Added

1. 新增 `qtcloud-code` 子模块，纳入应用层管理。  
2. 增加 `devops`、`devops-build`、`devops-code` 等多个 SKILL 文件，完善 CLI 生命周期、评审标准及架构原则。  
3. 在文档中新增 `report/` 原则和自我引导规范。

### Changed

1. 更新多个子模块（`qtcloud-devops`、`toolkit`、`qtadmin`、`lab`、`data/report` 等）至较新版本，同步指针并移除冗余内容。  
2. 重写并调整 `devops` 技能文档：整合命令路由与评审标准，调整流程顺序（`doctor`→`clean`），区分 `status` 与 `audit`。  
3. 统一文档标题：将“工具箱”重命名为“第二大脑”，`toolkit` 重命名为“工具箱”。  
4. 重构 `AGENTS.md`：移动子模块列表到 `CONTRIBUTING`，重写自举规则，替换命令列表为帮助提示。  
5. 将 CLI 技能同步至 v0.10.0-beta.2（`doctor`→`source`，新增 `audit`、`clean`，`doctor`→`edit`）。

### Fixed

1. 修复 `qtcloud-devops` 子模块的 CI 编译错误。  
2. 修复 `qtcloud-devops` 子模块的 registry 依赖问题。  
3. 修复 `qtcloud-devops` 子模块中 `python.rs` 的相关错误。  
4. 修正 `AGENTS.md` 中 `report/` 的描述。

### Removed

1. 移除 `ROADMAP.md` 及依赖真实 ROADMAP 的集成测试。  
2. 清理 `qtcloud-devops` 子模块中的热点文档（hotspots）。  
3. 移除已推进到平台的重复代码（如 `examples/default` 中的 `detect` 等）。
## [0.2.1] - 2026-07-05

### Added
- 新增多项实验与功能：git2 vs gix 对比实验、覆盖率工具性能对比、Docker proxy 支持、test run 容器执行、项目类型检测与 SKILL 规则对齐、ROADMAP.md 和 plan-command 蓝图、source::changelog 模块等。
- 新增多个子模块：quanttide-context-of-devops、docs/gallery（quanttide-gallery-of-devops）、data/history、data/bylaw 等。
- 新增多项文档：Docker 容器测试与代理指南、版本规则原则（AI 做判断，人类做决定）、devops-release 技能参考、devops-test 技能等。

### Changed
- 重构：toolkit 子模块路径变动（packages/toolkit → packages/quanttide-devops-toolkit）、model.rs 拆分为独立模块、devops-release 技能重写为 Agent 决策框架。
- 大量更新子模块引用至最新版本（涉及 qtcloud-devops、handbook、tutorial、lab、roadmap、by-law、specification、essay、report 等多个子模块）。
- 文档体系更新：AGENTS.md 同步文档树与子模块清单；发布流程改为先 `--dry-run` 预览再审议。
- 标准规范更新：契约文件规范重写（四维架构）、版本号格式标准化（统一去掉 v 前缀）。

### Fixed
- 修复 check_ci workflow 约定及 number 解析问题。
- 修复 pyproject.toml 版本同步、contract.yaml 移至仓库根目录、build status 保持只读等配置问题。
- 修复代码缺陷：python.rs 修复、P0 缺陷修复、覆盖率阈值解析修复（直接解析 LCOV）、CI 工作流修复等。

### Removed
- 移除冗余代理参数、删除代理配置章节、删除脚本和资源限制章节。
- 删除多余的预发布章节及复杂恢复流程（publish 幂等后无需复杂恢复）。
- 移除 git2 依赖，全部替换为 git CLI（子模块）。
- 删除 test run，改用手动执行各语言测试命令。

## [0.2.0] - 2026-05-25

### Added
- 新增 quanttide-report-of-devops 子模块（docs/report）
- 新增 quanttide-brochure-of-devops 子模块（docs/brochure）
- 新增 quanttide-journal-of-devops 子模块（docs/journal）

### Changed
- 重命名 examples/default 子模块为 quanttide-laboratory-of-devops
- 移除 examples/code 子模块

### Docs
- 更新 README 子模块列表

## [0.1.4] - 2026-05-24

### Added
- 添加 quanttide-report-of-devops 子模块（docs/report）

## [0.1.3] - 2026-05-24

### Added
- 添加 quanttide-essay-of-devops 子模块（docs/essay）

## [0.1.2] - 2026-05-23

### Added
- 添加 quanttide-example-of-devops 子模块（examples/default）

## [0.1.1] - 2026-05-23

### Added
- 添加 quanttide-roadmap-of-devops 子模块

### Docs
- 添加 release 子命令设计文档
- 添加 release 生命周期管理蓝图

## [0.1.0] - 2026-05-22

### Added
- 项目初始化
- 添加 qtcloud-devops 应用子模块
- 添加 devops-toolkit 工具包子模块
