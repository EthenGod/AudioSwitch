# 声间 / AudioSwitch 项目协作约定

适用范围：本目录及其子目录。与用户沟通尽量用大白话，先说结果，再说明影响和验证情况。不要把“编译通过”说成“实际插拔已经验证”。

## 一次改动怎么做

简单改动直接做，完成后说明检查结果。跨模块、改变用户行为或涉及真实设备写入的任务，按下面的流程做。单次任务在对话里记录即可；跨阶段时，把下一阶段需要的决定和待验项留在现有交接或验收文档中。

1. **明确目标。** 写清谁在什么情况下遇到什么问题、希望看到什么结果、本次改到哪里。修复故障时，先区分已经复现的现象和推测的原因。
2. **先定验收办法。** 从下方代码地图找到实际入口，再列出涉及的模块、必须保留的行为和验证方法。例如改输出自动切换，要能验证新输出生效；关闭“同时切换通话设备”时，还要检查通话角色没有被写入。
3. **小步实现。** 每次改动围绕一项可验证的结果。修复逻辑故障时，先用失败用例复现，再用同一用例验证修复。只能在实机复现的问题，把条件和预期结果写入 [手动测试](MANUAL-TESTS.md)。
4. **按影响验证。** 后台改动走下方“构建与验证”。React 改动在 `frontend/` 运行 `npm run typecheck` 和 `npm test`，界面改动还要查看实际画面。涉及桌面权限的改动要从桌面窗口触发对应操作。需要改变本机音频状态时，按实机测试约定执行；条件不足就列为待验。
5. **对照目标审查和交付。** 查看最终差异，逐项核对验收条件。涉及设备写入、配置替换或更新安装时，重点检查中途失败能否恢复。交付时列出已验证的行为、依据和待验项。用户要求打包时，按[发行约定](releases/README.md)核对实际附件；上传和发布需单独授权。
6. **用反馈改进下一次。** 用户反馈问题时，记录版本、触发步骤、预期和实际结果。能稳定复现的故障补回归测试；跨任务仍适用的限制或解决办法更新到 [HANDOFF.MD](HANDOFF.MD)。只记录复现所需的信息，省略本机设备标识等敏感内容。

流程参考 [Anthropic 的 AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook)。

## 文件安全

- **禁止批量删除文件或目录。** 不使用 `del /s`、`rd /s`、`rmdir /s`、`Remove-Item -Recurse`、`rm -rf`，也不能用循环或脚本绕过限制。
- 确实需要删除时，只能一次删除一个明确路径的文件，例如 `Remove-Item -LiteralPath 'C:\path\to\file.txt'`。需要批量清理时停止清理，请用户手动删除。
- 不清空用户配置、备份、日志或 Dolby 设置来“解决”问题。不要改 `.codex/`、其他项目、无关进程或系统驱动文件。
- 先检查已有改动；保留用户工作。`bin/`、`staging/`、`artifacts/` 为构建／验证输出，不作为源码提交。不要擅自初始化、提交或重置 Git 历史。

## 产品目标与技术边界

- 当前版本为 **v0.13.0 正式版**。附件放在 `releases/v0.13.0/`，包括单 EXE 便捷展开版和完整 Desktop ZIP。构建和验证放在 `staging/`。保留旧版附件，不自动提交、打标签、上传或发布。

- Windows x64 音频设备管理工具。`refactor/ui` 重构采用 React / TypeScript / Tailwind / shadcn 前端，后续使用 Tauri 2 / WebView2；现有 C# 音频后台保留。保持轻量，不引入 Electron 或新的常驻服务；关闭界面后释放对应界面进程。
- 现有后台使用 Windows 自带的 .NET Framework C# 编译器，保持 **C# 5** 语法和现有 .NET Framework 兼容性。入口为 `src/Program.cs`；后台没有 SDK 风格项目或 NuGet 恢复步骤。新增 `frontend/` 独立使用 Node 构建，不把前端构建依赖加入后台。
- UI 重构按独立阶段验收，每阶段完成后先汇报并等待用户确认，不自动进入下一阶段、不自动提交或合并。当前桌面版已连接真实后台；仅开发预览和离线 HTML 使用模拟数据。历史第一阶段的边界不再适用于完整桌面包。
- 默认进程是托盘后台；`--ui` 是面板，`--prompt` 是右下角提示，`--dolby-worker` 是短时辅助进程。关闭界面必须释放对应进程，不能只是隐藏。
- 用户显式开启“保持浏览器端口开放”时，允许无窗口的浏览器服务随后台保留。默认关闭；关闭开关后恢复按需退出，退出后台时必须释放端口及服务进程。
- 空闲后台依靠 Core Audio 事件，不轮询设备或 Dolby。事件合并约 150 ms，游戏模式保持相同响应速度，从首条事件起算，连续事件不能无限推迟处理。
- 现有 WinForms 中文界面沿用 `Palette` / `FlatAction`；新前端使用独立主题与组件。提示要说明可执行的操作。不要把调试协议、RPC 编号或内部实现细节放到普通使用流程里。

## 项目目录树

从仓库根目录运行 `git ls-tree -d -r --name-only HEAD` 可核对当前提交的目录。下图只展开到有助定位的层级，文件入口见下方代码地图。

```text
.
├── assets/                    Windows 应用图标
├── docs/                      用户指南
│   ├── zh-CN/
│   ├── en/
│   └── ja/
├── frontend/                  前端工程、桌面构建脚本和验收记录
│   ├── licenses/              前端及桌面组件的第三方许可
│   ├── public/                网页静态资源
│   ├── scripts/               预览构建、语言检查和桌面验证脚本
│   ├── src/                   React 面板、提示窗口及同目录的组件测试
│   │   ├── appearance/        风格定义和外观过渡
│   │   ├── components/       页面组件
│   │   │   └── ui/           按钮、选择框等基础控件
│   │   ├── data/             桌面、浏览器和模拟数据接口
│   │   ├── i18n/             前端语言匹配与切换
│   │   ├── lib/              共用工具函数
│   │   └── test/             测试环境、后台样例及权限检查
│   └── src-tauri/             Tauri 桌面工程
│       ├── capabilities/      各窗口获准使用的命令
│       ├── permissions/       命令权限定义
│       └── src/               Rust 窗口、浏览器服务及后台通信
├── locales/                   共用语言清单、词条和翻译贡献指南
├── releases/                  发行约定、说明模板、各版说明和交付记录
├── src/                       C# 托盘后台、音频控制及原生窗口
├── tests/                     C# 回归测试与验证用宿主
└── vendor/
    └── svcl/                  随程序分发的 SVCL 工具和说明
```

## 代码地图

| 要找的功能 | 从哪里看 |
| --- | --- |
| 后台启动与托盘 | [Program.cs](src/Program.cs) 按启动参数进入托盘、原生窗口或辅助进程。[TrayHost.cs](src/TrayHost.cs) 接收 IPC 请求和音频事件，协调自动应用与提示。 |
| 后台通信与状态 | [Ipc.cs](src/Ipc.cs) 管理当前用户及会话的命名管道。[Models.cs](src/Models.cs) 定义请求、回复、偏好和设备变化跟踪器。 |
| 设备接入与默认选择 | [DeviceAutomation.cs](src/DeviceAutomation.cs) 处理白名单接入规则，[DevicePriority.cs](src/DevicePriority.cs) 计算输入和输出优先级，[DeviceEventBatch.cs](src/DeviceEventBatch.cs) 合并设备事件。 |
| 切换设备与应用预设 | [DeviceSelection.cs](src/DeviceSelection.cs) 按角色切换默认设备，[DeviceProfiles.cs](src/DeviceProfiles.cs) 应用预设并处理失败恢复。底层设备操作见 [AudioInterop.cs](src/AudioInterop.cs)，Windows 空间音效见 [SpatialAudio.cs](src/SpatialAudio.cs)。 |
| Dolby | [DolbyProfiles.cs](src/DolbyProfiles.cs) 校验、捕获、应用和恢复参数。[DolbyWorker.cs](src/DolbyWorker.cs) 管理队列、取消及辅助进程，[DolbyNative.cs](src/DolbyNative.cs) 对接固定版本的 DAX 组件。 |
| 配置与设备名称 | [PreferenceStore.cs](src/PreferenceStore.cs) 负责配置校验、保存与备份，格式见 [配置说明](CONFIGURATION.md)。[DeviceAliasCache.cs](src/DeviceAliasCache.cs) 单独保存本机设备名补全历史。 |
| 托盘菜单与游戏模式 | [TrayPopup.cs](src/TrayPopup.cs) 管理快捷窗口及界面线程，[TrayMenuModel.cs](src/TrayMenuModel.cs) 生成菜单命令，[TrayArt.cs](src/TrayArt.cs) 绘制图标。[GameModeMenu.cs](src/GameModeMenu.cs) 定义开关，[GameModeScheduling.cs](src/GameModeScheduling.cs) 调整后台调度。 |
| WinForms 界面 | [Dashboard.cs](src/Dashboard.cs) 和 [DevicePrompt.cs](src/DevicePrompt.cs) 是原生面板和提示。设备设置、排序及 Dolby 编辑分别见 [DeviceSettingsDialog.cs](src/DeviceSettingsDialog.cs)、[DevicePriorityDialog.cs](src/DevicePriorityDialog.cs) 和 [DolbyEditor.cs](src/DolbyEditor.cs)。原生提示与配色见 [NoticeDialog.cs](src/NoticeDialog.cs)、[MessageForm.cs](src/MessageForm.cs) 和 [PopupTheme.cs](src/PopupTheme.cs)。 |
| 桌面面板与设备提示 | [FrontendWindows.cs](src/FrontendWindows.cs) 选择并管理界面进程。[main.tsx](frontend/src/main.tsx) 按运行环境选择数据接口，挂载[主面板](frontend/src/App.tsx)或[提示窗口](frontend/src/PromptApp.tsx)。提示窗口固定底边的缩放见 [prompt_layout.rs](frontend/src-tauri/src/prompt_layout.rs)。 |
| 桌面命令与权限 | 从 [desktop.ts](frontend/src/data/desktop.ts) 跟到 [main.rs](frontend/src-tauri/src/main.rs) 注册的命令，再经 [pipe.rs](frontend/src-tauri/src/pipe.rs) 与后台通信。新增命令同时核对 [build.rs](frontend/src-tauri/build.rs) 的命令清单、[命令权限](frontend/src-tauri/permissions/)和[窗口授权](frontend/src-tauri/capabilities/)。 |
| 浏览器面板与离线预览 | [BrowserPanel.tsx](frontend/src/BrowserPanel.tsx) 使用 [browser.ts](frontend/src/data/browser.ts) 连接[本机浏览器服务](frontend/src-tauri/src/browser.rs)。单文件 HTML 由 [build-preview.mjs](frontend/scripts/build-preview.mjs) 构建，[preview.tsx](frontend/src/preview.tsx) 使用模拟数据。 |
| 面板外观与滚动 | [useAppearance.ts](frontend/src/useAppearance.ts) 结合[风格定义与过渡](frontend/src/appearance/)应用外观，页面样式见 [styles.css](frontend/src/styles.css)。[ScrollSurface.tsx](frontend/src/components/ScrollSurface.tsx) 提供滚动容器，[UpgradeScroll.tsx](frontend/src/components/UpgradeScroll.tsx) 将其用于抽屉内容。 |
| 翻译与用户指南 | 从[翻译贡献指南](locales/CONTRIBUTING.md)维护共用词条，三端实现见 [React](frontend/src/i18n/)、[C#](src/Localization.cs) 和 [Rust](frontend/src-tauri/src/localization.rs)。[locales.mjs](frontend/scripts/locales.mjs) 检查词条与占位符，[LocalizationTests.cs](tests/LocalizationTests.cs) 覆盖原生翻译和配置。用户入口为[中文](README.md)、[英文](README.en.md)和[日文](README.ja.md) README，详细指南在 [docs/](docs/)。 |
| 构建与测试 | [build.ps1](build.ps1) 编译 C# 后台，加 `-Test` 时运行 [Tests.cs](tests/Tests.cs) 的测试入口。[RuntimeEfficiencyTests.cs](tests/RuntimeEfficiencyTests.cs) 覆盖通信大小、事件合并及只读性能对照。前端构建、类型检查与测试命令见 [package.json](frontend/package.json)。 |
| 发行打包 | [release.ps1](release.ps1) 调用 [desktop-release.ps1](frontend/desktop-release.ps1) 准备发行附件，单 EXE 便捷展开版的入口是 [DesktopBootstrap.cs](src/DesktopBootstrap.cs)。打包步骤与附件要求见[发行约定](releases/README.md)。 |

## 必须保留的行为

- 输出与麦克风分别处理；角色 0 为控制台、1 为多媒体、2 为通话。“同时切换通话设备”关闭时，不写角色 2。
- 设备按 Windows 端点 ID 匹配，不按显示名称强行匹配。离线设备保留排序和预设；同名设备不能套用彼此配置。
- 优先级默认开启，关闭后保留原系统默认选择逻辑。普通手动切换不能被后续重复通知立即改回。
- 白名单先于普通优先级和弹窗判断。`AcceptSystem` 接受 Windows 结果，不改音量／Windows 空间音效；`SwitchOnConnect` 接入后主动应用并切换。输入和输出免打扰互不影响。
- 用户显式开启的 Dolby 方案独立跟随多媒体默认输出，包含白名单、启动、断开回退及系统外部切换。只有通话角色变化时不应用 Dolby。未配置 Dolby 的设备不主动重置驱动全局效果。
- 音量／Windows 空间音效在路由前应用，Dolby 在路由后应用。真实应用必须检查结果；失败时恢复**已尝试写入**的设置，不能因写调用抛异常就假定没有变化。恢复也要核验，恢复失败不能说“已恢复”。
- “仅保存”和导入不启动新的音频写入；实际应用时再检查驱动支持情况。暂时读取失败不能导致保存原预设时清空字段。
- Dolby 队列串行执行，只保留最新待处理任务。切换、取消、导入、关闭后台需要让在途任务停止继续写入，不能只忽略回调。取消后仅在原设备仍是当前输出时恢复已写入值。
- 白名单下可跳过不支持的空间效果并保留配置；Dolby 失败在面板显示可关闭说明，不启动提示界面。真实路由失败仍要说明原因。
- 提示已处理完后应退出，历史错误不能让空提示常驻。关闭面板提示条后，不应被相同的后台快照立即重新显示。

## 配置与 Dolby 约束

- 唯一活动配置为 `%LOCALAPPDATA%\AudioSwitch\settings.json`。日常保存、导出、导入走 `PreferenceStore`，格式以 `CONFIGURATION.md` 为准；`AudioSwitch.exe.config` 只是运行时配置。
- 配置需严格校验类型、范围、版本和大小，最多 1 MiB；先写临时文件再替换。导入替换前保存可恢复的完整备份；不自动清理备份。不支持的设备／效果仍保留配置。
- 新增配置字段同时考虑旧配置加载、IPC 序列化、导入导出、编辑器保存和回归测试。`null` 的“保持不变”含义不能与关闭、零值混用。
- Dolby 是已验证本机组件的版本固定适配，不是公开通用 SDK。未知组件校验值应停止操作并说明，不得为了兼容随便移除校验或猜测协议偏移。
- 辅助进程 JSON 标准输入／输出统一 UTF-8；不要依赖控制台默认代码页，否则中文错误可能乱码。取消信号与错误文本应有真实跨进程测试。
- `InitializeEx` 接受某个 GUID 不代表设备支持 DAX；必须先用 `IsDaxEndpoint` 验证。DAX 使用 MMDevice ID 最后一个带花括号的 GUID。
- 不读取或修改 Dolby 授权／激活信息，不直接编辑其 Runtime XML，不复制分发其 DLL，不重置用户自定义槽位。通过独立进程隔离原生调用，保留超时和写前设备检查。
- 配置里的均衡器仍是 20 个驱动单位整数，原始编辑器不能直接标为 dB。`DolbyEqualizer` 提供已用本机 Access 曲线核对的 10 点 dB 换算，详见 `DOLBY-EQ.md`；不要按相邻两段复制／平均。查看或切换编辑视图不能重新生成原曲线，只有用户修改 10 点时才转换。强度可能被驱动按档位取整。未验证的模式或功能不要伪装成已支持。
- 保留 `vendor/svcl` 的版本校验、许可与 `THIRD_PARTY.md`。不要未经验证替换系统音效辅助组件。

## 构建与验证

在项目根目录执行，优先使用 `staging` 避免覆盖正在运行的程序：

```powershell
.\build.ps1 -Test -OutputDirectory staging
.\staging\AudioSwitch.Tests.exe --render
```

- 普通测试包含纯逻辑、临时测试配置及真实设备的只读枚举，不改变真实音频设置。`--render` 额外渲染界面至 `artifacts/`；界面修改后查看相应图片，检查裁切、遮挡及按钮可用性。
- `--worker-cancel` 运行带预先触发取消信号的辅助进程，验证跨进程取消及中文错误编码；在进入 Dolby 原生读写之前退出，不更改真实音频设置。
- 修复逻辑问题时补能够复现故障的测试，重点检查重复通知、快速切换、部分写入失败、恢复失败、取消、空设备和旧配置。不要写只重复实现细节的测试。
- 以下是**可选的有副作用测试**，先理解其条件和恢复逻辑，再根据当前任务授权决定是否执行；不要把它们默认绑到每次构建：
  - `--lifecycle` 会运行真实后台及已开启的启动优先级，验证界面退出、重新加载和 IPC。
  - `--settings-smoke` 会把非默认设备当前音量／空间音效原值写回。
  - `--dolby-smoke` 会临时保存并应用电影方案，再恢复配置和原 Dolby 参数；要求受支持的当前输出和一致的三个输出角色。
- 生命周期／Dolby 实机测试前确认没有已有后台，避免测试连接到用户正在使用的实例。涉及停止进程时按可执行文件完整路径及 PID 限定，只处理本项目实例。
- .NET Framework 反射诊断使用 `powershell.exe`；PowerShell 7 加载 `System.Web` 序列化可能失败。检查原生命令的退出码，不要让管道尾部命令掩盖失败。
- 实机修改前保留原设置，`finally` 中恢复并独立读回。不要删除用户配置来换取测试通过；无法恢复要明确报告。
- 通过所需测试后再更新 `bin`。更新已运行程序时保留旧可执行文件，核对新构建后重启；确认空闲时只有托盘后台、没有遗留界面或辅助进程。
- 蓝牙／USB 实际插拔、睡眠唤醒、跨 DPI 等人工项目见 `MANUAL-TESTS.md`。自动模拟不代替实机验收。

## 交付说明

交付时说明用户会看到什么变化、做过哪些检查、还有什么待验。根目录 README 面向用户。只有现有的下载、安装、使用或兼容性说明需要修正时，才更新对应段落。配置细节写入 `CONFIGURATION.md`，版本变化写入发行说明，测试步骤和审查记录放在对应开发文档。

### Release 发行说明

- 以后沿用 `releases/RELEASE-NOTES-TEMPLATE.md`，具体规则见 `releases/README.md`。
- 尽量简洁、用大白话，只写用户能感知到的更新和修复，少写专业术语；测试数字、底层实现和开发过程放在交付／验证记录，不堆进公开发行说明。
- 固定包含“更新内容”“修复内容”；仅在有实际问题或影响使用的限制时加入“已知问题”。不编造修复，也不把未验证说成已通过。
- 顶部用图形化下载按钮优先引导普通用户下载 `AudioSwitch.exe`，保留普通文字备用链接，目标固定到本版标签，不使用 latest 链接。
- 必须按附件真实能力说明使用方法。若单 EXE 只是过渡版、不包含新面板，紧邻按钮说明，并提供完整界面包入口；不能误导用户认为单 EXE 已包含新界面。
- 说明和模板放在版本附件目录外，不改变已验证的发布包，不自动提交、推送或发布。
