# VoiceTyper 开发进展

## 2026-12-31 SayInput v1.7.0 发布

- 用户授权推送并发布 Release，按惯例从 1.6.0 增加 0.1，同步 Cargo、PE、manifest、客户端标识及 README。包含语义顺滑（enable_ddc）与长文本一次性粘贴上屏。
- scripts/build-rust.ps1 -Lint 与 scripts/build-rust.ps1 均成功，FileVersion 1.7.0.0，EXE SHA-256 6b275b7a734a7e46f82f23f8a45aae7168ef30c37a2e14b84486edbf56261965，已重启且响应正常。ZIP 仅含 SayInput.exe 和 SHA256SUMS.txt，包内 EXE 与部署文件哈希一致，ZIP SHA-256 为 b6729e598272c49afa607bf42570d4ed4d1ffa11ca4912a1119900d10f8072a1。
- 未运行测试。artifacts 未被 Git 跟踪，不提交。Release 地址：https://github.com/cantonadong/SayInput/releases/tag/v1.7.0 。
- 下一步：人工验收长文本一次上屏、剪贴板恢复，以及语义顺滑效果。

## 2026-12-31 长文本改为一次性粘贴上屏

- 用户反馈长内容分批跳动上屏，内容不丢。终稿原本就是一次提交，但以逐字 KEYEVENTF_UNICODE 按键事件发送，目标应用逐字处理并分段重绘，据代码判断这是跳动原因，尚未实测复现。
- rust/src/input.rs：超过 30 个 UTF-16 单元时优先经剪贴板 Ctrl+V 一次上屏，随后恢复原剪贴板；短文本仍逐字发送。传统控制台、mintty、PuTTY 不走粘贴。剪贴板无法打开或无法完整备份时，在未发送任何按键的前提下退回逐字输入，避免重复。临时文本带 ExcludeClipboardContentFromMonitorProcessing 标记，不进入剪贴板历史和云同步。
- 已知风险：粘贴后固定等待 350 ms 即恢复剪贴板，响应更慢的应用（如远程桌面）可能粘贴出旧内容；不支持 Ctrl+V 的应用无法被检测到。两种情况都可用托盘“复制最后文本”找回。
- powershell.exe -NoProfile -ExecutionPolicy Bypass -File scripts/build-rust.ps1 -Lint（fmt --check、Clippy）与 scripts/build-rust.ps1 均成功，部署哈希一致，artifacts/SayInput.exe 大小 1520128 字节，SHA-256 C673DD6FF5D69F3A1E499FEB01155C77F911741924251116E6AF48748F7F7B12，已以 --background 重启且响应正常。未运行测试，版本号未变，未提交。
- 下一步：用户在常用应用中说一段长内容，确认一次上屏、不重复，且原剪贴板内容（文字、图片）恢复。若出现粘贴旧内容，改为更长等待或延迟渲染确认读取。

## 2026-12-13 开启语义顺滑（去口头禅、重复）

- 依据火山引擎大模型流式识别文档（最近更新 2026.08.06），`request.enable_ddc` 为语义顺滑，默认 false，用于删除停顿词、语气词和语义重复词；不处理改口和书面语改写。rust/src/speech.rs 配置帧加入 `"enable_ddc":true`，其余参数不变。
- 调研结论：词库可用 `corpus.context` 热词直传（双向流式上限 100 tokens）或自学习平台表；改口与书面语提炼需另接大模型，留作“文字润色”页后续工作。
- powershell.exe -NoProfile -ExecutionPolicy Bypass -File scripts/build-rust.ps1 成功，部署哈希一致，artifacts/SayInput.exe 大小 1518080 字节，SHA-256 0F92A0D73FEA92010ED40A2913A649296F0FCFA494BE8CA1F17AEAD390B79123，已以 --background 重启。未运行测试、未调用云端。
- 下一步：用户真实录音确认口头禅和重复被去除、有意重复未被误删、终稿延迟无明显增加；若 2.0 二遍链路不支持该参数导致报错，回退此项。

## 2026-12-12 发布核对与本地清理

- 已核对远端 main 和 v1.6.0 均指向 782add4，正式 Release 两个附件摘要与本地一致。
- 确认无构建进程、跟踪文件或重解析点后，仅删除 rust/target 下可重建的 585 个文件，共 287577418 字节。Test-Path 确认目录已移除，Get-FileHash 核对 v1.6.0 EXE 和 ZIP 与校验文件一致。保留历史发布包、便携数据及原有工作区状态。未运行测试或重建，下次构建将重新生成缓存。

## 2026-12-12 SayInput v1.6.0 发布

- 按用户要求从上次发布的 1.5.0 增加 0.1，同步 Cargo、PE、manifest、客户端标识及 README。正常 Windows 用户的 gh auth status 确认 keyring 有效，git fetch origin main 后分支差异 0/0。
- powershell.exe -NoProfile -ExecutionPolicy Bypass -File scripts/build-rust.ps1 成功，FileVersion 1.6.0.0。已核对 ZIP 仅含 SayInput.exe 和 SHA256SUMS.txt，EXE 与部署文件逐字节一致。ZIP SHA-256 为 1bcd5230a4041d52864972184e28654ea64e82a7a9d9fdb8367050af08dd0a8b。
- 未运行测试。发布后核对远端标签和附件摘要，真实转写准确率、终稿延迟和不同 DPI 下的界面仍待人工验收。

## 2026-12-12 SayInput 1.5.6

- 麦克风测试按钮与原生下拉框共用顶部位置，并按下拉框实际像素高度调整，避免 DPI 变化时边框高度不一致。语音识别标题下新增锁定为火山引擎的服务商下拉框。窗口高度增至 624，保留状态和恢复文本空间。
- cargo fmt、powershell.exe -NoProfile -ExecutionPolicy Bypass -File scripts/build-rust.ps1 成功，部署哈希一致。原入口已启动，设置窗口响应正常。未运行测试，下一步人工确认缩放下的麦克风行对齐和服务商显示。

## 2026-12-12 SayInput 1.5.5

- 用户明确保留 480×580 单页居中布局，仅恢复旧版原生按钮、下拉框和输入框。移除设置控件子类与自绘圆角，保留窗口离屏修复。中途整页回退构建已由同版本最终构建覆盖。
- cargo fmt 和 powershell.exe -NoProfile -ExecutionPolicy Bypass -File scripts/build-rust.ps1 成功，最终部署哈希一致，已启动原入口。WaitForInputIdle 返回时窗口尚未就绪，随后确认设置窗口句柄非零且响应正常。未运行测试，下一步人工确认原生控件外观及托盘恢复。

## 2026-12-12 SayInput 1.5.4

- 最小化时不再记录窗口矩形，重建前检查标题栏是否仍在显示器内，恢复现有窗口时处理完全离屏情况。此前可能把最小化后的屏幕外坐标用于重建。
- 移除设置控件硬裁剪和 FrameRgn，复用 GDI+ 圆角路径，以抗锯齿填充外角并描边。未更改悬浮窗样式。
- cargo fmt 与 powershell.exe -NoProfile -ExecutionPolicy Bypass -File scripts/build-rust.ps1 成功，部署哈希一致。原路径启动版本 1.5.4.0，设置窗口句柄非零且响应正常。未运行测试，仍需人工确认标题栏最小化后从托盘恢复、多屏切换和圆角观感。

## 2026-12-12 SayInput 1.5.3

- 保持设置窗口宽高，按系统字体测量并居中品牌标题，居中分区标题、状态和两组等宽操作按钮。按钮、设备下拉框和凭据框共用随 DPI 缩放的圆角区域，沿区域补绘边框以避免裁剪后边角断线。移除默认填写提示，保留错误提示。
- cargo fmt、powershell.exe -NoProfile -ExecutionPolicy Bypass -File scripts/build-rust.ps1 成功，部署哈希一致，已启动原入口，文件版本 1.5.3.0。未运行测试，下一步人工确认不同 DPI 的圆角、焦点边框与下拉展开效果。

## 2026-12-12 SayInput 1.5.2

- 仅调整设置窗口，改为 480×580 单页，增大字号，对齐选项与输入框，用标题显示唯一服务商，移除灰置标签和自绘背景。悬浮窗保持原样。用户决定不引入离线模型。
- 配置确认与转写共用的解码路径直接反序列化所需文本，省去完整 JSON 树与文本克隆。构建前修复 PowerShell 管道导致的新增中文乱码。
- cargo fmt 和 powershell.exe -NoProfile -ExecutionPolicy Bypass -File scripts/build-rust.ps1 成功，部署哈希一致，原路径启动，FileVersion 1.5.2.0。未运行测试。下一步人工核对不同缩放下的英文标签、凭据编辑、恢复文本空间和真实服务响应兼容性。

## 2026-12-12 SayInput 1.5.1

- 流式配置请求整句二遍识别，关闭未消费的分句详情，保留全文、标点与数字转换。压缩直接写入发送帧，磁盘缓冲跨过 6400 字节边界时才通知发送线程，停止与取消仍立即通知。
- 默认脚本策略阻止直接执行。使用 powershell.exe -NoProfile -ExecutionPolicy Bypass -File scripts/build-rust.ps1 构建及部署成功，哈希一致，原入口 artifacts/SayInput.exe 文件版本 1.5.1.0，已启动。构建后仅补充测试代码和记录，未运行测试或调用云端。
- 旧版单次日志停止至输入完成 372 ms，其中尾帧到终稿 316 ms。二遍可能增加等待。下一步用相同中英混读样本核对实时全文、尾字、错误率和终稿延迟，再比较 SenseVoice Small INT8 与 Qwen3-ASR 0.6B 的 CPU 和峰值内存。尚未接入离线模型。

## 2026-11-23：清理项目临时文件

- 删除可重建的 `rust/target` 编译缓存，共 1,083 个文件，逻辑大小 1,163,243,516 字节。清理前确认目录位于项目内、没有重解析点或 Git 跟踪文件，也没有正在运行的 Cargo/Rust 编译进程。
- 清理后通过 `Test-Path` 确认缓存目录已移除，使用 `Get-FileHash` 确认正式 EXE、ZIP 和校验文件与清理前一致。此次无需构建、运行测试或人工验收。下次按原流程构建时，Cargo 会重新生成缓存。

## 2026-10-22：v1.5.0 发布

- 用户授权 push repo、创建 Release，并将版本增加0.1；从1.4.0升至1.5.0。Cargo清单/锁文件、PE资源、manifest、网络客户端标识及README已同步。直接在main提交Rust迁移与本轮界面/会话修正，逐项纳入旧.NET源码和开发文档的已有删除，不暂存历史bin/obj或artifacts变动；保留全部便携数据。
- 正常Windows用户的gh auth status确认现有keyring有效；受限上下文仍401，未重新登录。git fetch后HEAD与origin/main为0/0，无需合并。
- cargo fmt检查与Clippy通过；scripts/build-rust.ps1 Release构建/同路径覆盖退出0，FileVersion=1.5.0.0、ProductVersion=1.5.0 Rust。EXE大小1512448字节，SHA-256为eade290a1e765fa27534dc226e821832e9310bda10160a86b2d06ce7be42c075。
- artifacts/SayInput-1.5.0-win-x64.zip仅含SayInput.exe、SHA256SUMS.txt两个条目，已核对压缩包内EXE哈希与交付一致，不含配置、凭据、录音、日志。ZIP的SHA-256为caeb309a97fcf95a4576e428a9561635246c34288cdce891c9d8a8fc91addb54；外部校验文件为artifacts/SHA256SUMS-1.5.0.txt。
- 按用户要求未运行测试、启动应用或调用云端。Release说明明确真实语音、自动上屏、延迟与像素/DPI对齐仍待人工验收，不将构建视为运行验证。
- Release地址：https://github.com/cantonadong/SayInput/releases/tag/v1.5.0 。发布后需核对远端main/tag提交、公开状态和附件摘要。
- 发布核对完成：发行提交a574884ef2967191fc497f65e8ee84ccfe2e0020已推送main，远端v1.5.0标签指向该提交；Release公开、非草稿、非预发布。远端ZIP为799146字节，GitHub摘要与本地caeb309a97fcf95a4576e428a9561635246c34288cdce891c9d8a8fc91addb54一致，两个附件均已上传。本条发布结果随后以独立文档提交同步main，发行标签保持原源码提交。

## 2026-10-22：修复设置页语音识别 Tab 被背景遮挡

- 用户澄清“语音识别内容空白”是设置页 Tab 内表单空白，不是转写结果。上一轮将反馈误解为云端识别问题；该反馈本身不能证明网络链路有故障。
- 根因：白色 owner-draw 标签页面板与表单控件共用设置窗口父级，创建顺序使面板处于表单上方，WS_CLIPSIBLINGS 将后面的表单裁掉。本轮仅在所有设置控件创建完后，通过 SetWindowPos(HWND_BOTTOM) 将 ID130 背景面板压到同级窗口底部；保留位置、尺寸及白底。窗口重开及 DPI 重建均复用该创建路径。
- 验证：cargo fmt；scripts/build-rust.ps1 -Lint（含 Clippy）退出0；scripts/build-rust.ps1 Release 构建与原 EXE 覆盖退出0。当前 artifacts/SayInput.exe 大小1512448字节，SHA-256为EAC26C5FA0C11F02A6032258F486F68001001F587E0201E28E2441EC5B4BA633，部署脚本已核对构建与交付哈希。
- 按用户要求未运行测试或自动启动应用；未读取凭据、改动识别逻辑或删除现有数据。下一步：用户重新运行同一 EXE，确认语音识别 Tab 中服务商、API Key、Resource ID、编辑与测试连接按钮重新可见；实际界面与 DPI 仍待人工确认。

## 2026-10-22：继续排查识别内容空白

- 用户反馈识别内容全部空白。读取最近会话的安全阶段日志，看到采集停止和归档成功，但没有 final-received/input-start/session-result；读取期间用户开始了新会话，日志已按设计覆盖。因此现有证据指向尚未向协调器交付终稿，不能认定为服务端已返回空文本，也不能仅归因于输入失败。
- 排查发现升级 WebSocket 时传入零上下文，之后才通过通用 attach 设置上下文。新增专用 upgrade 路径，在 WinHttpWebSocketCompleteUpgrade 创建句柄时即传入独立 Notifications 的非零上下文，并保留到 HANDLE_CLOSING；不再依赖后设上下文对 WebSocket 操作生效。保留异步操作结束前缓冲区的生命周期保护。
- 在现有 last-session.log 补充固定网络阶段名：连接开始/成功、配置发送/确认、尾帧发送、接收结束或失败。不记录响应内容或凭据。本轮没有修改识别文本解析、音频内容或界面。
- cargo fmt 与 scripts/build-rust.ps1 -Lint 通过；scripts/build-rust.ps1 Release 构建和原路径覆盖退出0，已终止旧进程。当前 artifacts/SayInput.exe 大小1512448字节，SHA-256为5CB0A153C7876F0388E624598D77E2DB51A84123F3BD7AF347C33F0F47B8F14F，构建与交付哈希一致。
- 未运行测试、启动应用或自行调用真实云端；此修改尚待用户录音验证，不能把代码问题的修正当作识别已经恢复的实测证据。下一步：用户重新运行同一 EXE 完成一次录音；若仍空白，读取新增阶段记录确定卡在连接、配置确认、音频发送还是终稿接收。

## 2026-10-22：处理 Rust 版界面灰底、字体与会话阻塞

- 用户重申四项回归：转写窗和设置页需按旧版样式及 DPI/字号还原、Alt 开始结束变慢、识别后不能自动上屏；特别指出设置元素出现灰底。本轮直接从 HEAD 读取旧 MainWindow.xaml、RecordingOverlay.xaml/代码及会话/输入实现对照，未还原或清理已有删除文件。
- 设置页补 WM_CTLCOLORSTATIC/BTN/EDIT，标签、复选框及编辑控件统一白底；图标绘制先清白底。标签页改为在现有 owner-draw 路径绘制白色内容面板、边框及两个标题，避免原生 Tab 默认内容背景与白色窗口不一致。控件使用 WS_CLIPSIBLINGS 避免面板重绘覆盖相邻控件。
- 字体改为通过 NONCLIENTMETRICS 读取系统消息字体，对齐旧 WPF 继承的字体族，保留12/16/17逻辑字号；标题与选项间距按实际字体测量。悬浮窗不再拿系统 DPI 代替自身 DPI，处理窗口 DPI 变化并重建字体；继续保留480宽、24行高、圆角18、22根波形及三行最新文字等旧版参数。
- 会话连接与麦克风初始化并行。停止时先停止采集并标记磁盘音频已结束，再恢复各输出设备静音，发送结束无需等待静音恢复。终稿通过通道移交时同时保留网络连接所有权，输入后再释放，避免成功结果等待连接析构；归档错误仍报告，但不再阻止非空终稿尝试输入。
- 增加 data/last-session.log，每次新会话覆盖，只记录固定阶段名、相对耗时及固定错误枚举；不记录转写、音频、设备名、窗口标题或凭据。用于区分没有获得终稿、输入失败和清理耗时，不构成已经定位所有上屏故障的证据。
- 验证：cargo fmt；scripts/build-rust.ps1 -Lint（fmt --check、Clippy -- -D warnings）退出0；scripts/build-rust.ps1 Release 构建和原路径覆盖退出0。最终 artifacts/SayInput.exe 大小1507840字节，SHA-256为445ECA81001309C0CC601B80BCCFD040DBFDEF52277386BF12104756A8261313，脚本核对与构建产物一致。首轮 Clippy 发现 GetSysColor 返回值需包装 COLORREF，已修正后重新检查通过。
- 按用户规则未运行测试、启动应用、读取真实会话数据或调用云端；未推送。现阶段只确认源码修正与构建，不能宣称像素100%一致、实际延迟改善或用户遇到的自动上屏问题已经完全解决。下一步：用户用同一 EXE 核对灰底与缩放，完成一次记事本录音；若仍不上屏，结合托盘能否复制本次完整文字及该次 last-session.log 继续定位。

## 2026-10-22：继续核对 Rust 候选并构建

- 当前分支为 main。现有工作区已将入口统一为 artifacts/SayInput.exe，README、构建脚本和人工验收清单均使用该路径；此前记录中的版本目录入口已不是当前交付入口。保留已有源码删除、Rust 文件、便携数据及录音，本轮未进一步清理或提交。
- 当前源码界面语言跟随 GetUserDefaultUILanguage：中文使用简体中文，其余英文。本轮未修改产品源码。
- 执行 scripts/build-rust.ps1 -Lint，fmt --check 与 Clippy --release --locked --offline -- -D warnings 退出码0。执行 scripts/build-rust.ps1，Release 构建和同路径覆盖退出码0，脚本在覆盖前终止 SayInput 进程并等待退出，随后核对构建与交付文件哈希一致。
- 当前 EXE 为 artifacts/SayInput.exe，大小1496064字节，SHA-256为538B6481CC971ABCC148FA4DE543486C1D0F4FE07102BC9A474E6B73793E5A0F。该哈希取代此前候选记录；二进制大小不代表运行内存。
- 按用户要求未运行测试、未启动程序、未调用云端或采样性能。下一步：用户运行当前入口，按 docs/rust-manual-acceptance.md 验收实际麦克风、旧凭据、热键、系统静音恢复、三行文字及最终输入；长录音、界面缩放与实际性能仍待验证。

## 2026-09-16：清理构建产物并确认最终可用程序

- 清理了 `src` 与 `tests` 下 14 个可重新生成的 `bin/obj` 目录，共约 198.89 MB；同时删除了已被正式发布包取代的 `artifacts/hotkey-test`、`artifacts/window-test` 和 `artifacts/voice-test`。保留源码、便携数据、录音、根目录凭据文件及最终发布包。
- 最终实际可用程序确认为 `artifacts/SayInput-1.1.0-win-x64/SayInput.exe`。文件版本为 `1.1.0.0`，SHA-256 为 `AFC36E792BA9544126424DA736CA249C56DBFE4B5C2307E23082E47FA60059FB`，与清理前最新 Release 构建完全一致。
- 运行 `scripts/smoke.ps1 -Exe artifacts/SayInput-1.1.0-win-x64/SayInput.exe -IdleSeconds 20`：设置窗口成功创建，20 秒空闲期间 working set 约 283.24–283.29 MB、private memory 约 213.64–213.73 MB、平均整机 CPU 0%，UI 正常退出且退出码为 0。
- 注意：仓库历史跟踪了大量 `bin/obj` 文件，本次清理会在 Git 状态中显示相应删除；不要把这些删除误认为源码丢失。后续构建会重新生成这些目录。

最后更新：2026-09-16（Pacific/Auckland）

## 继续开发前必读

每次继续开发前，先完整阅读本文档，再检查 `git status` 和相关源码。完成一轮开发后更新本文档，写明实际改动、验证证据、遇到的坑和下一步。不得在本文档记录真实 API Key、Access Token、App ID、私人端点、录音或转写内容。

当前工作区位于 `main`，基线为 `a3fd9fb`（与 `origin/main` 一致），功能预览改动尚未提交。工作区包含大量由仓库历史跟踪的 `bin/obj` 文件，以及 `artifacts/voice-test` 发布产物；不要为了整理状态而擅自删除、还原或批量暂存。

## 当前目标

完成 Windows 10/11 x64 自包含语音输入测试版。用户运行 `artifacts/voice-test/VoiceTyper.App.exe`，配置火山引擎语音服务凭据后，可在其他应用按住右 Alt 录音，松开后等待 final 文本一次性上屏。程序支持设置窗口、托盘待命、启用开关、麦克风音量测试、云端连接测试、开机启动和安全退出。

详细范围见：

- `DEVELOPMENT.md`
- `docs/superpowers/plans/2026-09-14-functional-preview.md`
- `docs/compatibility.md`
- `docs/performance.md`

## 已完成实现

- WASAPI 麦克风枚举、16 kHz PCM 采集、音量计算与可选预热。
- 有界有序音频管线：连接期间保留开头音频，松开后排空尾部；溢出或奇数字节 PCM 会终止会话，避免发送损坏或截断数据。
- 火山引擎 WebSocket 协议、串行发送、单接收循环、压缩/长度校验和错误处理。
- 服务端在音频发送完成前提前返回 terminal 时拒绝截断文本；仅正常完成阶段的 terminal 能成为 final。
- 会话协调器处理重复按键、Starting 阶段松开、取消、空 final、失效目标和连续会话；100 次连续会话测试确认每个 final 只上屏一次。
- 悬浮窗、分段结果显示、录音/完成状态和会话隔离。
- Unicode `SendInput` 批量上屏；部分发送失败时不再改走剪贴板，避免重复文本。
- 剪贴板回退运行于专用 STA 线程，保存并尽力恢复原剪贴板；针对暂时占用增加 5 次、每次间隔 20 ms 的有限重试。
- WPF 设置窗口、DPAPI 凭据、托盘菜单、单实例互斥体和显式退出。
- 退出流程先等待活动的保存和托盘启用切换，再封闭并排空配置写队列，避免点击保存后立即退出时丢失设置。
- 自包含 win-x64 发布脚本、自动启动/空闲/退出冒烟脚本、兼容性清单和性能记录。

## 本轮发现并解决的问题

### DPAPI 测试在文件沙箱内失败

现象：受限环境运行完整测试时，5 个 `DpapiCredentialStoreTests` 抛出 `CryptographicException`，错误提示当前线程可能没有加载用户配置；其余 80 个测试通过。

定位：`APPDATA`、`LOCALAPPDATA` 和 `USERPROFILE` 值正常，异常发生在 `ProtectedData.Protect`。在常规 Windows 用户上下文使用相同代码和测试数据运行后，非硬件测试全部通过。

结论：这是执行沙箱无法访问当前 Windows 用户 DPAPI 密钥配置造成的环境失败，不是代码回归。DPAPI 相关测试必须在正常用户上下文运行，不能通过改用明文、机器级密钥或跳过安全测试来规避。

### 保存后立即退出可能丢配置

原流程先调用 `StopAndDrainAsync()`，再等待设置窗口的活动保存。若保存仍在 `runtime.SuspendAsync(true)` 中、尚未进入配置写队列，写队列会先被标记停止，随后保存被拒绝并被 UI 捕获。

修复：退出顺序改为等待托盘切换、等待活动保存、封闭并排空写队列，然后停止测试、预热和运行时。新增顺序回归测试。

### 剪贴板暂时占用导致回退直接失败

原实现仅在恢复剪贴板时捕获一次 `ExternalException`，读取、设置和手动复制遇到剪贴板占用会立即失败。

修复：对剪贴板读写加入统一的有限重试；连续失败 5 次后仍抛出原异常，避免无限阻塞。新增“第三次成功”和“第五次停止”测试。

### 真实火山引擎实验被本机网络策略阻断

用户授权使用仓库根目录下被 `.gitignore` 排除的 `key.txt` 做真实调用。文件不是纯 key，而是“中文标签＋全角冒号＋末尾 ASCII API Key”；实验工具必须只提取末尾连续可打印 ASCII token，且不得回显、写入日志或文档。正式应用设置界面仍应填写纯 API Key。

2026-09-15 实验结果：`openspeech.bytedance.com` DNS 解析正常，`Test-NetConnection` 对 443 端口成功；临时 .NET 8 WebSocket 最初被 SimpleWall 以 `SocketException 10013` 拒绝。用户放行正式 EXE 并按全局规则完全退出、重启后，应用到达火山引擎。官方四种流式 Resource ID 探测确认：该 API Key 未开通 1.0 小时版和并发版，已开通 `volc.seedasr.sauc.duration`，与用户提供的 LazyTyper“流式识别 2.0”信息一致。配置已通过正式设置界面保存，API Key 由当前 Windows 用户 DPAPI 加密；随后全新进程不读取 `key.txt`、仅使用已保存配置再次连接成功。

## 可复用经验

- Windows DPAPI 的测试结论必须结合用户配置是否真正加载来判断。先用相同命令在正常用户上下文复现，再决定是否改代码。
- 关闭异步应用时，先等待所有可能产生写入的上游任务，再关闭写入入口并排空队列。只等待队列中已有任务无法覆盖“已开始但尚未入队”的操作。
- 剪贴板是共享且易被短暂锁定的系统资源。读取、设置、清空和恢复都应使用相同的短时有限重试，并保留最终失败信号。
- `SendInput` 返回部分成功时，不能自动切换到完整文本的备用注入，否则用户会得到重复或拼接文本；应报告失败并保留可恢复文本。
- 语音服务的 utterance definite 不等于整个会话完成。只有客户端发送音频结束后收到的 terminal 帧才能结算 final。
- 真实硬件、云端和跨应用体验不能用模拟测试替代。自动测试负责协议、边界和生命周期，人工验收负责麦克风、网络、焦点和目标应用兼容性。
- 当前仓库跟踪生成文件，运行测试或发布会产生大量状态变化。提交时应逐项暂存源码、测试、文档、脚本和有意发布的产物，避免 `git add -A`。

## 验证记录

- 2026-09-15：加入本轮回归测试后，在常规 Windows 用户上下文执行 Release 非硬件测试，87/87 通过（Core 14、Volcengine 22、Windows 51）。
- 2026-09-15：修复后重新运行 `scripts/publish.ps1`，成功生成最新 `artifacts/voice-test` 自包含包。
- 2026-09-15：修复后运行 `scripts/smoke.ps1 -IdleSeconds 20` 成功；设置窗口出现，两个内存样本约 298.3 MB working set / 222.4 MB private，平均整机 CPU 0.0032%，UI 退出码 0。
- 2026-09-15：两个新缺陷的定向红绿验证完成。修复前测试因缺少对应行为失败；修复后 3/3 通过。
- 当前源码经过 `git diff --check`，未发现空白错误。敏感信息扫描只命中字段名、文档说明和明确的合成测试值，未发现真实凭据。
- 2026-09-15：使用 `key.txt` 发起真实云端实验；凭据成功安全解析且未回显、未保存，但正式应用的 WebSocket 被本机网络策略阻断，尚未完成云端鉴权与音频验证。
- 2026-09-15：已将“SimpleWall 新放行 EXE 后必须完全退出并重启，规则才对新进程生效”写入 Codex 全局 `C:\Users\Me\.codex\AGENTS.md`。
- 2026-09-15：新增 WebSocket 握手 HTTP 状态收集与固定安全分类。401、403、429、5xx 和网络阻断会显示可操作提示，未知异常不回显服务端内容或凭据。
- 2026-09-15：默认 Resource ID 更新为流式识别 2.0 小时版 `volc.seedasr.sauc.duration`；使用用户授权的 API Key 完成两次真实连接成功验证，其中第二次为重启后仅使用 DPAPI 已保存配置。
- 2026-09-15：最终 Release 非硬件测试 98/98 通过（Core 14、Volcengine 27、Windows 57）；最新自包含包已发布。20 秒冒烟测试窗口正常，working set 约 230.8–231.8 MB、private memory 约 167.3 MB、平均整机 CPU 0%，UI 退出码 0。

## 仍需人工验收

- 使用真实火山引擎语音服务凭据执行“测试连接”和实际语音识别。
- 在记事本及目标常用应用中确认：按住右 Alt 开始、松开完成、开头不丢字、final 只输入一次。
- 记录松开到上屏的实际延迟、首帧和首次发送数据，并更新 `docs/performance.md`。
- 验证应用关闭、目标窗口关闭、修饰键仍按下、剪贴板被其他程序占用等真实桌面情形。

## 下一步

1. 用户使用最新测试包完成真实麦克风和跨应用人工验收：切到记事本输入位置，按住右 Alt 说话，松开后确认 final 只上屏一次且开头不丢字。
2. 将实测兼容性和性能结果补充到 `docs/compatibility.md` 与 `docs/performance.md`。
3. 修复独立审查指出的非阻断小问题：成功会话后清除 `DictationRuntime.LastError`，避免重新打开设置时显示旧错误。
4. 集成前逐项审查并暂存有意文件；不要批量纳入无关 `bin/obj` 变化。
# 2026-09-15：修复“松开右 Alt 后无内容”

- 用户实测发现按住、说话、松开后没有文本输入。排查确认默认 Resource ID 已是“流式识别 2.0”，但默认 WebSocket 仍指向旧双向端点 `/api/v3/sauc/bigmodel`；此前设置页的“测试连接”只握手后中止，没有覆盖音频和终止帧，所以未发现端点与实际识别链路不一致。
- 默认端点已切换到 2.0 优化双向端点 `/api/v3/sauc/bigmodel_async`，新增默认端点回归测试。
- 使用真实 API Key 对新端点完成了握手、1 秒 PCM 发送、终止帧和终稿接收；静音按预期返回空终稿，完整会话约 2.34 秒完成。
- 空终稿过去会被当成成功并静默结束；现改为明确提示“未识别到语音，请检查麦克风音量并按住右 Alt 说话后再松开。”，新增协调器回归测试。
- Release 非硬件测试现为 100/100 通过：Core 15、Volcengine 28、Windows 57。
- 可复用经验：云服务的“连接测试”至少要覆盖配置帧、音频帧、终止帧和最终响应；仅 WebSocket 握手成功不能代表业务协议可用。产品版本和 Resource ID、端点必须作为同一组配置验证。

## 2026-09-15：旧 DPAPI 配置端点迁移

- 用户在切换默认端点后的新版中仍收到“未识别到语音”。进一步追踪发现 DPAPI 凭据 JSON 曾持久化完整 `VolcengineOptions`，其中包含旧 `/api/v3/sauc/bigmodel`；反序列化的旧值覆盖了新代码默认值。
- `ConfigurationService` 现在加载和保存时都会规范化 Provider，强制使用代码内受信任的当前 2.0 优化端点，同时保留用户的 API Key、App ID、Access Token 和 Resource ID。
- 新增旧端点迁移测试并完成红绿验证。Release 非硬件测试 101/101 通过：Core 15、Volcengine 28、Windows 58；重新发布后，正式应用使用已保存 DPAPI 配置完成云端连接测试。
- 可复用经验：版本控制的服务端点不应被旧持久化对象永久冻结。反序列化配置必须有显式迁移或规范化步骤；新增默认值不能迁移 JSON 中已经存在的旧字段。

## 2026-09-15：Realtek 实际工作端点诊断

- LazyTyper 截图确认其选择“跟随系统”，可用设备为“麦克风 (Realtek(R) Audio)”；SayInput 枚举和使用的是同一个系统默认设备，另一项“无效 (Realtek(R) Audio)”在两边均不可用。
- Windows 麦克风端点音量为 100%。默认端点 5 秒诊断得到约 500 个回调、约 160 KB PCM，证明 16 kHz/16-bit/mono 数据速率正确，但峰值接近静音。
- 三个默认角色均指向“麦克风 (Realtek(R) Audio)”。逐个扫描全部活动输入端点后发现，名称异常的“无效 (Realtek(R) Audio)”实际峰值约 0.252，而默认麦克风和立体声混音接近静音；已把当前用户设置切换到这个实际工作的端点并重启。
- 曾基于错误默认端点试加固定增益；确认根因是端点选择后已撤除，避免对正常信号削顶。最终 Release 非硬件测试 101/101 通过：Core 15、Volcengine 28、Windows 58；自包含测试包已重新发布。
- 可复用经验：设备友好名称和 Windows 默认标记都不能证明端点真正有信号，尤其是声卡驱动状态异常时。应逐个活动端点核对数据率和峰值；找到实际工作端点后修正选择，不要用数字增益补偿错误端点的静音。
- 用户完成真实人工验收：切换到实际有信号的“无效 (Realtek(R) Audio)”端点后，右 Alt 按住录音、松开识别与文字输入均恢复正常。最终根因确认为用户输入设备配置错误，不是 API Key、火山引擎服务、热键或文本注入故障。

## 2026-09-15：便携点按录音测试版

- 右 Alt 已改为点按切换：第一次按下播放 `start.wav`、记录所有活动输出端点的静音状态并静音系统输出、开始录音；第二次按下恢复原静音状态、停止录音并播放 `stop.wav`。识别成功和真实失败分别播放 `success.wav`、`error.wav`。
- 空录音或未识别到语音现在作为独立的 `NoSpeech` 结果静默结束，不显示提示、不播放失败音，并立即回到可再次录音的状态。退出、取消和异常路径都会尽力恢复开始录音前的输出静音状态。
- 提示音位于 EXE 同级 `resources/sounds`。程序启动时验证 RIFF/WAVE 头并预加载；文件缺失或无效时禁用该声音，不调用系统提示音替代。
- 设置、DPAPI 凭据和录音改为 EXE 同级便携目录：`data/settings.json`、`data/credentials`、`recordings`。首次运行只在新位置不存在时原子复制旧 LocalAppData 数据，旧文件保留。发布包已完成真实旧配置迁移，API Key 未写入本文档或日志。
- 实际送往识别器的 16 kHz、16-bit、单声道 PCM 同步写入 WAV；空录音不留文件，完成文件通过临时文件原子改名，启动和完成时清理遗留临时文件，只保留按时间排序的最新 20 条。
- 设置窗口最小化后隐藏到系统托盘；录音悬浮窗延迟到首次使用才创建。后台启动约 61.6 MB working set / 15.7 MB private bytes；打开完整 WPF 设置窗口约 277.8 MB / 224.4 MB；隐藏已打开窗口约 284.9 MB / 214.7 MB。WPF 窗口隐藏后视觉树仍驻留，因此后台启动是当前低内存常驻方式。
- 已从 `icon/icon.png` 生成包含 16、24、32、48、64、128、256 像素帧的 `icon/icon.ico`。EXE、设置窗口、悬浮窗和托盘共用该图标；WPF 窗口从输出目录文件安全加载，避免把 Content 文件误当 Pack Resource 导致启动失败。
- 最新自包含包位于 `artifacts/voice-test`。2026-09-15 最终 Release 非硬件测试 113/113 通过（Core 15、Volcengine 28、Windows 70）；手写源码范围 `git diff --check` 通过。完整工作区检查仍会报告仓库已跟踪的 WPF 自动生成 `obj` 文件尾随空格。

### 本轮遇到的坑与可复用经验

- WPF XAML 的 `Icon="resources/icon.ico"` 会按 Pack Resource 解析，而发布配置把图标作为 Content 复制，导致窗口创建时报通用启动错误。运行时用绝对文件路径创建 `BitmapFrame`，并使用 `BitmapCacheOption.OnLoad` 后冻结对象，可同时避免文件锁和资源解析差异。
- 静音必须保存每个 Render 端点原状态，部分静音失败时立即回滚；停止时不能简单“全部取消静音”，否则会破坏用户原有设置。
- 提示音顺序涉及用户可感知的边界。开始音播放完成后再静音，停止时先恢复输出再播放停止音；异步热键回调需要串行门，避免快速连按交叉执行。
- 纯绿色迁移应采用“目标缺失才复制 + 同目录临时文件后原子改名”，防止覆盖便携配置或在中断时留下半文件。

### 下一步人工验收

1. 在目标输入框按一下右 Alt，确认开始音完整播放且其他系统输出随后静音；说话后再按一下，确认输出恢复、停止音播放、成功音播放并且文字只上屏一次。
2. 不说话完成一次录音，确认无提示和错误音，并可立即开始下一次；连续录音超过 20 次后确认 `recordings` 仅保留最新 20 个有效 WAV。
3. 验证真实失败时的错误音、托盘最小化/恢复、退出时静音恢复，并记录一次录音后的内存占用。

## 2026-09-15：修复点按录音的 STA 异常

- 用户首次测试点按右 Alt 时收到“调用线程必须为 STA，因为许多 UI 组件需要”的异常，录音未启动。根因是热键 Hook 位于后台线程，提示音和静音的异步等待又将续体切到线程池；`LazyRecordingOverlay` 随后在该非 STA 线程首次创建 WPF `RecordingOverlay`。
- `LazyRecordingOverlay` 现在捕获应用的 WPF Dispatcher。首次 `Show` 和关闭操作若来自热键或线程池，会同步调度回 UI STA 线程；音量、partial 和状态更新仍由已有窗口自身异步调度。
- 新增真实 STA Dispatcher 回归测试：从线程池调用懒加载 `Show`，断言工厂实际运行在 STA 线程。测试在修复前因缺少 Dispatcher 参数编译失败，修复后定向测试 1/1 通过；完整 Release 非硬件测试 114/114 通过（Core 15、Volcengine 28、Windows 71）。
- 首次发布因正在运行的托盘进程锁定目标 DLL 而失败；完全终止旧进程后重新发布成功，并按 SimpleWall 全局规则启动新进程。当前仅一个新进程运行，启动后约 60.8 MB working set / 15.3 MB private bytes。
- 用户看到的“169k”若来自任务管理器内存列，通常代表约 169,000 KB（约 165 MB working set），不是 169 KB。设置窗口一旦创建，即使隐藏到托盘，WPF 视觉树与运行时仍驻留；后台全新启动且不打开设置时本轮测得约 61 MB。

### 可复用经验

- 懒加载 UI 只延迟分配，不会自动保证线程模型。工厂可能被首次调用者所在的任意线程执行；WPF 对象的创建、显示和销毁必须显式绑定其 Dispatcher。
- 发布到正在运行的 framework-dependent 或 self-contained 目录时，Windows 会锁住已加载 DLL。发布脚本前应先完全停止旧进程，并把“成功生成输出”作为启动新版的前置条件。

### 下一步人工验收

1. 在当前已重启的测试版中点按右 Alt，确认不再出现 STA 异常并正常录音；再次点按确认恢复声音和完成转写。
2. 记录任务管理器中列名及数值单位，并分别观察刚启动、打开设置、完成一次录音后的内存。

## 2026-09-15：悬浮窗精简与 Esc 取消

- 录音悬浮窗移除左上角状态提示，只保留水平居中的 132×28 波形和实时转写。窗口高度随转写从一行增长到最多三行，行高 24，超过三行使用字符省略号；尺寸变化时重新贴近工作区底部。
- 全局键盘状态机新增 Esc 取消边沿，只在会话处于 `Starting` 或 `Recording` 时启用并拦截；非录音状态的 Esc 原样传给当前应用，按住重复不会重复取消。
- Esc 取消通过切换控制器串行执行：请求协调器取消、恢复录音前所有系统输出端点的静音状态、不播放成功或失败音。协调器完成后释放 ASR、麦克风并隐藏悬浮窗，状态回到 Idle，可立即重新录音。
- 取消路径新增 `IAbortableAudioCaptureService`：WASAPI 停止后丢弃本次临时 WAV，避免取消的录音进入最近 20 条；正常第二次右 Alt 停止仍会完成并保存 WAV。
- 新增键盘 Esc 范围、取消顺序和音频中止回归测试。Release 非硬件测试 117/117 通过（Core 16、Volcengine 28、Windows 73）。自包含包重新发布并完全重启，当前单进程后台启动约 58.0 MB working set / 14.5 MB private bytes。
- 发布时 NuGet 漏洞索引因当前网络无法访问产生 `NU1900` 警告；项目使用已还原依赖并成功编译、发布，测试无失败。该警告不影响本次二进制生成，但联网环境下仍应恢复漏洞元数据检查。

### 本轮可复用经验

- 全局取消键必须由运行状态控制拦截范围，否则常驻输入法会吞掉所有应用的 Esc。应分别处理按下、自动重复和释放，保证每次按键只触发一次取消。
- “取消录音”不仅是停止发送，还要区分正常完成和放弃归档；临时文件只能在正常停止时原子提交，取消或启动失败必须删除。
- 自适应悬浮窗若固定贴近屏幕底部，需要在内容高度变化后重新计算 Top，否则增加行数时窗口会向下越界或漂移。

### 下一步人工验收

1. 录音时观察波形水平居中；说长句确认预览从一行增至三行，超过后显示省略号且窗口不越过屏幕底部。
2. 录音中按 Esc，确认立刻恢复系统声音、麦克风释放、悬浮窗隐藏、没有文字上屏且 `recordings` 不新增完成 WAV；随后立刻开始下一次录音。
3. 非录音状态在常用应用按 Esc，确认原应用仍正常收到该键。

## 2026-09-15：录音与处理状态精灵动画

- 用户提供的 `icon/rec.png`（1540×165）和 `icon/process.png`（1875×205）实际都是横向 8 帧精灵图，不是带时间轴的多帧 PNG。保留原文件并随包复制到 EXE 同级 `resources/status`，未转 GIF、未拆成 16 个小文件。
- 新增 `SpriteSheetPlayer`，将图片横向划分为 8 个等宽单元，再从每个单元中央裁出以图片高度为边长的正方形帧，以 110 ms 间隔循环。这样只需 WPF 自带 PNG 解码，不引入 GIF 库，也避免大量散文件。
- 悬浮窗录音阶段显示 48×48 的红色呼吸点动画；第二次右 Alt 后进入 Finalizing 时立即切换为橙色流动点动画；完成、取消、失败或窗口关闭时停止计时器。素材缺失或解码失败时只隐藏状态图标，不影响录音流程。
- 原先基于 `CompositionTarget.Rendering` 的音量波形被状态动画取代。实时转写现在收到 partial 后直接调度到 WPF Dispatcher 更新，不再依赖每帧渲染回调；一至三行和超出省略规则保持不变。
- 新增对两张素材尺寸的 8 帧裁切边界测试，验证每帧为正方形、按序且不越出源图。Release 非硬件测试 119/119 通过（Core 16、Volcengine 28、Windows 75）。自包含包已重新发布并完全重启，两个源 PNG 均存在于发布目录；后台启动约 58.1 MB working set / 14.6 MB private bytes。

### 可复用经验

- 横向精灵图存在非整数单元宽度和帧间留白时，不应假设固定步长；按总宽度除以帧数得到单元，再以图片高度居中裁切，可同时适配这两套素材。
- WPF 没有适合此场景的轻量原生 GIF 动画控件。对固定少量帧，预裁 `CroppedBitmap` 并用 DispatcherTimer 切换 `Image.Source` 更直接，状态切换和停止也更可控。

### 下一步人工验收

1. 开始录音后确认红色动画完整居中且循环自然；结束录音后确认立即切换橙色动画，转写完成时窗口隐藏。
2. 测试 Esc 取消和识别失败，确认动画计时器停止且下一次录音仍从首帧开始。

## 2026-09-15：状态动画改为系统托盘图标

- 用户澄清 `rec.png` 与 `process.png` 应用于系统托盘中的 EXE 状态图标，而不是悬浮窗。已撤销悬浮窗精灵动画，恢复录音音量驱动的居中波形和一至三行实时转写。
- 托盘图标状态映射现为：Idle/Failed 使用原 `icon.ico`；Starting/Recording 使用红色 `rec.png` 动画；Finalizing/Injecting 使用橙色 `process.png` 动画。托盘提示文字同步显示“正在录音”或“正在转写”，完成、取消和失败后恢复待机图标。
- 两张源图只在对应状态首次出现时加载。程序检测每个等宽候选区域内 alpha 大于阈值的真实可见左右边界，以可见内容中心裁出正方形，再缩放为 8 个 32×32 原生 HICON；大尺寸 Bitmap 随即释放，只缓存小图标。
- 旧实现按总宽度平均分格并假定图形位于单元几何中心，素材实际间距有 1–2 像素差异，造成动画左右抖动。新算法实测检测到 `rec` 边界 0–162、195–359、392–556、588–752、785–949、982–1146、1179–1343、1376–1539；`process` 边界 0–203、236–441、472–677、711–916、951–1156、1192–1397、1430–1635、1670–1874。
- 新增托盘状态映射和非均匀透明精灵定位测试。Release 非硬件测试 124/124 通过（Core 16、Volcengine 28、Windows 80）。自包含包已重新发布并完全重启，后台约 58.4 MB working set / 14.7 MB private bytes。

### 本轮可复用经验

- 精灵图的画布分区与可见图形中心是两个概念。状态栏小图标对 1 像素偏移很敏感，应以 alpha 内容包围盒对齐，而不是只按整图宽度或人工估算步长切片。
- 托盘动画需要持有克隆后的 `Icon` 并销毁 `GetHicon` 返回的原生句柄；否则频繁切换会泄漏 GDI 句柄。退出时还要停止 DispatcherTimer 并释放所有缓存帧。

### 下一步人工验收

1. 观察托盘：待机为主图标，录音时红色动画，第二次右 Alt 后橙色动画，完成或 Esc 取消后恢复主图标。
2. 重点观察8帧循环的圆心是否稳定；若 Windows 状态栏缩放仍产生抖动，记录当前显示缩放比例用于像素级复核。

## 2026-09-15：正式版 1.0.0 发布准备

- 用户明确授权推送仓库并发布正式版 1.0.0。应用项目已设置 `Version=1.0.0`、`AssemblyVersion/FileVersion=1.0.0.0` 和固定 `InformationalVersion=1.0.0`；README 更新为正式版使用说明，并明确本地滚动保留20条 WAV。
- 发布前独立审查发现：复用 `artifacts/voice-test` 可能把便携设置、DPAPI 凭据和录音带入公开包；窗口关闭可能早于已排队 Dispatcher 回调；移动到其他用户/电脑的 DPAPI 文件无法解密时会导致启动退出。三项均在发布前处理。
- `scripts/publish.ps1` 默认改用版本化干净目录，拒绝写入任何非空目标，并在发布后扫描 `data`、`recordings` 和 `key.txt`。正式压缩包从全新临时目录构建，不复用本机测试目录。
- 无法解密的便携 DPAPI 凭据现在视为缺失并标记需要重新输入，保留原密文文件；程序可打开设置而不是退出，并通过托盘通知用户重新保存。
- 录音悬浮窗增加关闭生命周期门；所有排队的 Show、partial、Finalizing、ShowError 和 Hide 回调在窗口关闭后直接返回，避免退出阶段操作已关闭 WPF Window。
- 新增跨用户凭据降级和关闭后回调门测试，定向测试 2/2 通过。首次在受限工具上下文运行全量测试时，5项真实 DPAPI 测试因用户配置未加载失败；这是文档已有的环境限制，正式发布验证需在正常 Windows 用户上下文重跑。
- 已从全新临时发布目录生成候选 `artifacts/VoiceTyper-1.0.0-win-x64.zip`；第一次候选含477个公共文件，扫描确认0个 data/recordings/key.txt。版本元数据随后又清除了自动附加的源码修订号，因此最终候选仍需重新生成和校验哈希。

### 1.0.0 最终发布验证

- 正常 Windows 用户上下文最终 Release 非硬件测试 126/126 通过（Core 16、Volcengine 28、Windows 82）。受限上下文的5项 DPAPI 环境失败在正常用户上下文全部通过。
- 最终候选 EXE `FileVersion=1.0.0.0`、`ProductVersion=1.0.0`。压缩包含477个公共文件，隐私扫描确认不含 `data`、`recordings` 或 `key.txt`；SHA-256 为 `0463F29ED55E179EF2DA45A97130AAEB3A55EAC867E85525E297192409A11EE1`。
- Git 暂存区共72个有意文件，排除所有 `bin`、`obj`、`artifacts`、便携数据、录音、快捷方式和 `key.txt`；使用本机 key 的连续 ASCII token 对暂存 diff 做精确比对，命中数为0。

## 2026-09-15：v1.0.0 正式发布完成

- 正式源码提交 `0a7d800` 已直接推送到 `origin/main`，未创建功能分支或发布分支。
- GitHub Release `v1.0.0` 已创建为 latest 正式版本，状态为公开、非草稿、非预发布。附件为 `VoiceTyper-1.0.0-win-x64.zip`（71,367,419 bytes）和 `SHA256SUMS.txt`。
- GitHub 返回的附件 digest 为 `sha256:0463f29ed55e179ef2da45a97130aaeb3a55eac867e85525e297192409a11ee1`，与本地最终候选完全一致。
- Codex 全局规则新增：所有仓库永远直接使用 `main`，禁止创建、切换、推送或使用功能/发布分支，以保持多电脑线性同步。
- GitHub CLI 已执行 `gh auth setup-git`，凭据持久保存在 Windows keyring；`gh auth status` 确认账号 `cantonadong` 活跃，HTTPS Git 协议和 repo/workflow 权限有效。后续发版复用该凭据，不重复启动登录流程。
- Release 页面：https://github.com/cantonadong/SayInput/releases/tag/v1.0.0
# 2026-09-15：可切换录音触发方式

- 设置页新增“录音触发方式”，可选择“按一下开始，再按一下结束”或“按住录音，松开结束”。默认值仍为点按模式，旧版 `settings.json` 缺少字段时会自动使用默认值；保存后立即生效并持久化。
- 热键运行时现在同时接收右 Alt 的按下与松开边沿。点按模式只在按下时切换录音状态；按住模式在按下时开始、松开时结束。两种模式共用原有录音、全局静音、提示音、Esc 取消、转写和滚动保存流程。
- 设置页标题与托盘文字改为通用的“右 Alt 录音”，保存提示会按当前模式说明操作方法。README 已同步说明两种模式。
- 新增触发策略 4 组合测试，并为配置默认值与按住模式往返保存增加回归断言。Release 非硬件测试共 130/130 通过（Core 20、Volcengine 28、Windows 82）；有意修改的源文件通过 `git diff --check`。
- 最新自包含测试版已部署到 `artifacts/voice-test` 并重新启动，程序 EXE、App/Core/Windows DLL 与干净发布目录哈希一致；原 `data/settings.json` 哈希未变，20 条录音均保留。
- 本轮遇到的坑：PowerShell 的 `Copy-Item -LiteralPath` 不展开 `*`，首次合并发布目录实际上没有复制文件。改为 `Get-ChildItem -LiteralPath $publishRoot | Copy-Item ...` 后再逐项校验关键二进制哈希。覆盖资源时 `icon.ico` 可能被系统短暂占用并报非终止错误，因此部署脚本不能只依赖命令退出码，必须核对承载新逻辑的 EXE/DLL 哈希和进程状态。
# 2026-09-15：设置页重构与 SayInput 产品命名

- 设置页顶部只保留“开机启动”“显示实时文字”两个 CheckBox；新配置默认均选中。使用方式改为“按住”“点击”两个 RadioButton，分别映射按住录音/松开结束和点按切换录音。
- 主体改为“文字润色”“语音识别”两个 Tab，默认显示语音识别，文字润色暂时置灰。语音识别页含服务商下拉框（当前只有火山引擎）、API Key、Resource ID，以及保存、编辑、测试连接三个操作。已有配置默认锁定，点“编辑”后开放修改；保存成功后重新锁定。
- 设置窗口底部改为“最小化”“退出”两个按钮。麦克风选择与音量测试从设置页移除，保存时继续保留已有 `MicrophoneDeviceId`，避免覆盖用户已经验证可用的输入端点。
- 产品对外名称统一为 SayInput：发布入口现为 `SayInput.exe`，任务管理器进程名为 `SayInput`；窗口、托盘、通知、单实例互斥体、工作线程名、开机启动项和发布/冒烟脚本已同步。内部项目目录与 C# 命名空间暂时保留原名，不影响用户可见名称。
- 新默认值测试先在旧实现上失败，改动后通过。最终 Release 非硬件测试 130/130 通过（Core 20、Volcengine 28、Windows 82）；自动化冒烟测试成功创建 `SayInput · 设置` 窗口并通过底部“退出”干净退出，退出码 0。
- 最新测试版已部署到 `artifacts/voice-test/SayInput.exe`；旧 `VoiceTyper.App.*` 入口文件数量为 0。部署前后设置文件哈希一致、20 条录音均保留，最终进程 `SayInput` 正常响应。
- 可复用经验：只修改产品显示文字不会改变 Windows 进程名；需要在应用项目显式设置 `AssemblyName`。更换按钮文案后，UI 自动化冒烟脚本的控件定位也必须一起更新，否则产品正常但验收脚本会误报失败。
# 2026-09-15：设置页按原型对齐

- 依据用户提供的原型图重新调整设置窗口的相对布局：窗口改为窄长比例；顶部居中显示应用图标与标题；“设置项、使用方式、麦克风”使用统一的左侧标签列；Tab 和底部按钮位置与原型一致。
- 恢复麦克风下拉框、测试按钮和绿色音量条。下拉框首项为“跟随系统”，其后列出实际输入设备；10 秒测试仅在本机采集并显示音量，不上传音频，完成后释放麦克风。
- 语音识别 Tab 内按原型纵向排列服务商、API Key、Resource ID 和保存/编辑/测试连接按钮。“文字润色”继续置灰，默认选中“语音识别”；测试连接仍显示程序根据真实结果生成的状态文案。
- 凭据保存后保持锁定；点击编辑可修改。顶部复选框、录音方式或麦克风选择发生变化时会重新启用保存按钮，避免凭据锁定后其他设置无法持久化。
- 使用系统 UI 自动化截取并检查实际窗口，确认布局为 430×700 逻辑像素（当前 150% 缩放下为 645×1050 物理像素），各区域的相对顺序和对齐与原型一致。
- 最终 Release 非硬件测试 130/130 通过；源码空白检查通过。自包含测试版已重新部署到 `artifacts/voice-test/SayInput.exe`，设置与20条录音保持不变；自动化冒烟测试成功创建窗口并干净退出，随后已启动最终 `SayInput` 进程。
# 2026-09-15：设置页图标与反馈精简

- 设置页顶部品牌图改为直接加载并发布 `icon/icon.png`，窗口标题栏和托盘仍使用多尺寸 `icon.ico`。PNG 通过 `BitmapCacheOption.OnLoad` 完整载入并冻结，避免原文件锁定；解决将 ICO 小帧放大到 42×42 后发虚的问题。
- 麦克风测试按钮在采集期间从“测试”切换为“结束”，保持可点击；再次点击会取消测试、停止并释放麦克风，然后恢复“测试”。UI 自动化已实际验证完整状态流为“测试→结束→测试”。
- 保存成功后的状态文字精简为“已保存”。设置页不再订阅或显示会话性能测量，底部“尚无语音会话测量”已移除；运行时内部性能统计不受影响。
- 最终 Release 非硬件测试 130/130 通过。最新自包含测试版已部署并启动；`resources/icon.png` 存在，设置文件哈希和20条录音均保持不变。
# 2026-09-15：修复开机启动项未创建

- 用户发现设置页已勾选“开机启动”，但 Windows 任务管理器的启动应用中没有 SayInput。检查确认便携配置为 `StartWithWindows: true`，而当前用户 `HKCU\\Software\\Microsoft\\Windows\\CurrentVersion\\Run` 中不存在 `SayInput`。
- 根因是保存逻辑只在新旧配置值不同时操作注册表。新默认值已经是 `true`，首次保存时新旧值相同，因此错误地跳过了启动项创建。
- 启动项操作已封装为 `IStartupRegistration`，正式实现每次保存都会按目标状态校准注册表：启用时写入当前 `SayInput.exe --background`，关闭时删除 SayInput，并清理旧 VoiceTyper 项。测试使用替身，不改真实用户注册表。
- 新增“配置值未变化也必须校准启动项”回归测试，修复前编译失败、修复后通过。最终 Release 非硬件测试 131/131 通过（Core 20、Volcengine 28、Windows 83）。
- 最新测试版已部署，并通过设置页实际执行“编辑→保存”。当前用户 Run 项已核对为带引号的便携 `SayInput.exe` 完整路径加 `--background`；保存状态为“已保存”，20条录音保持不变，SayInput 进程正常运行。
- 可复用经验：布尔配置值只能表示用户意图，不能证明外部系统状态已经存在。注册表、计划任务、服务等集成点保存时应做幂等校准，不能只依赖内存中的新旧值比较。
# 2026-09-15：凭据保存与全局保存分离

- 语音识别区域移除独立的固定“保存”按钮，原“编辑”改为状态按钮：点击“编辑”后解锁服务商、API Key 和 Resource ID，同时按钮变为“保存”；保存成功后锁定凭据并恢复“编辑”。
- 原保存按钮移动到窗口底部、位于“最小化”左侧。底部“保存、最小化、退出”三个按钮作为一个整体水平居中并保持同一基线。
- 底部保存是全局入口，统一持久化开机启动、实时文字、录音触发方式、麦克风和凭据。修改任一普通设置会启用全局保存；若凭据正处于编辑状态，通过全局保存也会保存凭据并恢复为锁定状态。
- 新增凭据按钮文案状态测试。最终 Release 非硬件测试 133/133 通过（Core 20、Volcengine 28、Windows 85），源码空白检查通过。
- UI 自动化实际验证“编辑→保存→编辑”凭据流程和底部全局保存均成功；三个底部按钮的 Y 坐标完全一致，X 坐标按等间距从左到右排列。首次验收脚本曾把 Button 内部的 Text 子元素也计为同名按钮，改为同时匹配 Name 与 `ControlType.Button` 后验证通过。
- 最新自包含测试版已部署，SayInput 进程正常运行。

# 2026-09-15：SayInput v1.1.0 发布准备

- 版本号提升至 1.1.0，便携发行目录与脚本统一为 `artifacts/SayInput-1.1.0-win-x64`，入口为 `SayInput.exe`。
- 发布前代码审查修复了四项问题：按住模式在缺少凭据时松开 Alt 不再误启动会话；麦克风测试和连接测试期间锁定会影响保存的设置控件；保存 API Key/Resource ID 时保留旧版 AppId/AccessToken；应用启动时主动校准开机启动注册表并清理旧 VoiceTyper 项。
- 发布前完整 Release 非硬件测试 134/134 通过（Core 20、Volcengine 28、Windows 86）；独立发行副本的设置窗口成功创建并正常退出，退出码 0。
- 干净候选目录包含 477 个文件，`SayInput.exe` FileVersion 为 1.1.0.0、ProductVersion 为 1.1.0。候选目录和 ZIP 内均未包含 `data`、`recordings` 或 `key.txt`。
- 发布包 `SayInput-1.1.0-win-x64.zip` 大小 71,427,727 字节，SHA-256：`307ede90c518b55fcbe3b06ec6205eff5af1ffe14b7bfa276eccbaa56a061b45`。

## 本轮遇到的坑

- 直接运行便携发行候选会在其同级目录创建配置和 DPAPI 凭据，导致候选包被用户数据污染。隐私扫描正确拦截了第一次候选；删除后重新发布，并改用一次性副本做冒烟测试。
- `scripts/smoke.ps1` 会将参数与仓库根目录拼接，因此不能直接传入另一个盘符的绝对路径。本次在仓库 `artifacts` 下创建临时副本，测试结束后精确删除。
- 仓库历史上跟踪了大量 `bin/obj` 文件，完整工作区的 `git diff --check` 会报告生成代码空白。发布提交必须显式暂存源码清单，再只检查暂存差异。

## 可复用经验

- 便携软件的正式候选目录在生成后必须保持只读思维：所有启动和 UI 测试都对完整复制的一次性目录执行，测试完成后再次扫描原候选。
- 外部状态（注册表启动项等）应在加载和保存时按目标配置做幂等校准，不能只在布尔值变化时更新。
- 发布前隐私门禁应同时检查目录和最终压缩包，并禁止出现凭据文件、便携配置目录和录音目录。
## v1.1.0 正式发布结果

- GitHub Release：<https://github.com/cantonadong/SayInput/releases/tag/v1.1.0>
- 发行提交与标签目标：`f6451991115ce7ee4662282a7398bb35f0d33d06`。
- Release 状态为正式版（非草稿、非预发布），远端 ZIP 大小为 71,427,727 字节。
- GitHub 返回的 ZIP 摘要为 `sha256:307ede90c518b55fcbe3b06ec6205eff5af1ffe14b7bfa276eccbaa56a061b45`，与本地校验一致。
- `main`、`origin/main` 和 `v1.1.0` 标签在发布时均指向同一发行提交。

# 2026-09-15：重写仓库 README

- 将 README 从早期逐 Task 开发日志重写为面向用户和贡献者的项目首页，突出 SayInput 的用途、v1.1.0 下载、配置、两种录音模式、便携数据、隐私、常见问题和开发命令。
- 删除已经失效的测试版入口、未实现声明和阶段性验证记录；详细开发历史继续保留在本开发进展文档中。
- README 中固定版本号、发行包名称和 SHA-256 均与 GitHub v1.1.0 Release 一致，没有写入真实凭据。
- 可复用经验：README 应描述当前可用产品状态；阶段任务、排错过程和内部验收记录应留在开发进展文档，避免首页随开发历史增长而失去重点。

# 2026-09-20：实时转写悬浮窗保持最新三行可见

- 悬浮窗将原先超过三行就显示省略号的转写文本改为三行高的滚动区域。每次收到实时转写更新后刷新布局并滚到末尾，新会话开始时重置到顶部；错误消息也滚到末尾。
- 验证：`dotnet test VoiceTyper.sln -c Release --no-restore --filter 'Category!=Hardware'` 通过，134/134（Core 20、Volcengine 28、Windows 86）；悬浮窗 XAML 随应用项目编译成功。
- 仍需在真实录音中人工确认：连续说话超过三行时末行持续显示最新内容，窗口高度不超过三行文本；本轮没有改动或部署已发布的便携程序。
- 下一步：用新构建的程序进行真实语音悬浮窗验收，再决定是否更新便携测试版。

## 2026-09-20：实时转写测试包

- 用户要求打包以便自行测试。重新运行 Release 非硬件测试，134/134 通过；随后运行 `scripts/publish.ps1 -Output artifacts/SayInput-1.1.0-live-transcript-win-x64`，生成独立的自包含 Windows x64 目录，保留已有正式发行目录。
- 打包为 `artifacts/SayInput-1.1.0-live-transcript-win-x64.zip`，共 477 个文件、71,465,019 字节，SHA-256：`3CEAD4CC9C0DEFADB58E38E9FA9A885E9C79AEEF07B5691504CF09538B26A7F1`。EXE 文件版本为 1.1.0.0；目录及 ZIP 均已扫描，未包含 `data`、`recordings`、`key.txt`。
- 包尚待用户在真实录音环境验证：连续说话超过三行时，悬浮窗底部始终显示最新转写。

## 2026-09-20：v1.2.0 发布准备

- 按用户要求将产品版本从 1.1.0 提升到 1.2.0，并更新发布、冒烟脚本默认路径与 README 下载和校验信息。纳入本轮尚未提交的录音触发控制器调整：先成功启动采集，再播放开始提示音与静音；对应测试已更新。
- Release 非硬件测试 134/134 通过。`scripts/publish.ps1` 生成自包含 Windows x64 发行目录；ZIP 含 477 个文件、71,449,764 字节，SHA-256 为 `f559138e3c2bfcae8aed40528a795e5f5a2f86b2af96bca43c6f68e53487f961`，EXE FileVersion 为 1.2.0.0。ZIP 与目录均无 `data`、`recordings` 或 `key.txt`；发行 DLL 与本轮构建产物哈希一致。
- GitHub CLI 原存储令牌返回 HTTP 401；已完成网页认证，并通过 `gh auth setup-git` 保存 Git 凭据，`gh auth status` 确认 keyring 中账号 `cantonadong` 已恢复有效。
- 发布后仍需用户真实录音验收最新三行自动滚动；软件发布无法替代该人工检查。

## 2026-09-20：v1.2.0 正式发布结果

- 有意修改的九个源码、测试、脚本和文档文件已直接提交并推送到 `main`，发行提交为 `13ea74d229a78307e47c6612c3f7297359d4508b`；未暂存仓库历史遗留的生成产物和旧发行目录变动。
- GitHub Release：<https://github.com/cantonadong/SayInput/releases/tag/v1.2.0>，公开、非草稿、非预发布。远端 `main` 和 `v1.2.0` 标签均指向发行提交。
- Release ZIP 附件大小为 71,449,764 字节，远端摘要 `sha256:f559138e3c2bfcae8aed40528a795e5f5a2f86b2af96bca43c6f68e53487f961`，与本地一致；同时上传 `SHA256SUMS-1.2.0.txt`。
- 在受限执行上下文中 `gh` 无法读取 Windows keyring 并返回 HTTP 401；在正常 Windows 用户上下文执行认证及 Release 命令成功。后续涉及 GitHub API 的写入操作应使用该用户上下文。
- 下一步：用户安装并实测长段实时转写，确认悬浮窗始终显示最新三行。

## 2026-10-06：替换应用与托盘状态图标

- 使用用户更新的 `icon/icon.png`（200×200）作为主图，并运行 `scripts/generate-icon.ps1` 重新生成多尺寸 `icon/icon.ico`，供 EXE、窗口和待机托盘使用。
- 新的 `icon/rec.png` 与 `icon/process.png` 均为 100×100 单张图片。托盘加载器对正方形图片按单帧完整加载，单帧不启动动画计时器；原有横向八帧素材的加载方式保留。
- 完全终止旧 SayInput 进程后，将自包含 Release 构建覆盖至原目录 `artifacts/SayInput-1.2.0-win-x64/SayInput.exe`，未创建额外测试 EXE，也未删除已有便携数据。
- 验证：`scripts/generate-icon.ps1` 成功；正常 Windows 用户环境下 `dotnet publish src/VoiceTyper.App/VoiceTyper.App.csproj -c Release -r win-x64 --self-contained true -o artifacts/SayInput-1.2.0-win-x64 -p:DebugType=None -p:DebugSymbols=false` 成功。发布目录中四个图标文件 SHA-256 均与源文件一致；修改的 C# 文件 `git diff --check` 通过。
- 环境问题：受限环境无法终止正常用户进程，且 `--no-restore` 构建缺少运行时包；改用获批的正常用户执行并还原依赖后构建成功。
- 按用户偏好未运行自动测试或启动应用验收。下一步：用户运行上述 EXE，确认主图标、录音托盘图标、处理托盘图标及完成后的待机恢复。

## 2026-10-06：托盘复制最后文本

- 托盘右键菜单新增“复制最后文本”，打开菜单时根据是否有文本启用或置灰。点击后复用现有 STA 剪贴板复制与有限重试，失败时显示可重试的托盘通知。
- 协调器在获得非空完整终稿、确认未取消后，将最近文本保存在受锁保护的内存字段；自动输入失败仍可复制。空录音、取消或未获得终稿的识别失败保留上一份文本，退出后不持久化。
- 已终止旧 SayInput 进程，并使用 `D:/Program/dotnet/dotnet.exe publish src/VoiceTyper.App/VoiceTyper.App.csproj -c Release -r win-x64 --self-contained true -o artifacts/SayInput-1.2.0-win-x64 -p:DebugType=None -p:DebugSymbols=false` 覆盖原目录，构建退出码 0。App/Core 发布 DLL 与构建 DLL 的 SHA-256 一致；三份修改源码的 `git diff --check` 通过。
- 环境问题：PATH 中的 dotnet 只有运行时，SDK 位于项目脚本指定的 `D:/Program/dotnet`；受限环境 NuGet 还原出现 NU1301，切换获批正常用户环境后还原和发布成功。
- 按用户规则未运行测试或启动应用验收；保留现有便携数据与其他工作区改动。下一步：用户启动原 EXE，确认初始菜单置灰，完成识别后能复制完整文本，后续识别更新文本，空录音或取消保留上一份，重启后重新置灰。

## 2026-10-09：v1.3.0 发布

- 按用户要求将版本从 1.2.0 提升为 1.3.0，更新项目版本、发布/冒烟脚本默认路径及 README 下载和校验信息；包含此前未提交的主图标、静态托盘状态图标与“复制最后文本”功能。
- 构建：正常 Windows 用户环境执行 D:/Program/dotnet/dotnet.exe publish src/VoiceTyper.App/VoiceTyper.App.csproj -c Release -r win-x64 --self-contained true -o artifacts/SayInput-1.3.0-win-x64 -p:DebugType=None -p:DebugSymbols=false，退出码 0；EXE FileVersion=1.3.0.0、ProductVersion=1.3.0。
- 初次 scripts/publish.ps1 因临时 NuGet 缓存中 NAudio.Wasapi 缺失 nuspec（NU5037）失败；改用正常用户默认依赖缓存后成功，未删除旧缓存或现有产物。
- ZIP 包含 477 个文件、70734027 字节，SHA-256 为 f039a9b0b0cd544abe8213c8ea6638c3cc410b457866ff703276bc2d3beee3f7；目录与 ZIP 扫描均未发现 data、recordings 或 key.txt。校验文件为 artifacts/SHA256SUMS-1.3.0.txt。
- 复用正常 Windows 用户 keyring 中现有有效 GitHub 凭据；受限执行环境返回 401，未重新登录。仅逐项暂存源码、图标、脚本和文档；保留旧产物、bin/obj 和快捷方式的本地状态。
- 按用户规则未运行测试或启动应用验收。下一步：用户实测图标状态切换、复制最后文本及长段实时转写。
- 正式 Release 地址：https://github.com/cantonadong/SayInput/releases/tag/v1.3.0 。

## 2026-10-20：核实说话期间自动中断

- 本轮仅排查，未改应用源码、未构建、未运行测试或重启现有进程；保留全部已有工作区改动。
- 正常 Windows 用户下 `Get-Process SayInput` 确认仍运行 `artifacts/SayInput-1.2.0-win-x64/SayInput.exe`；该目录与 1.3.0 目录的 Core DLL SHA-256 相同，因此此次调查的核心会话逻辑适用于运行版本。
- `AudioPipeline` 待发送队列限制为 500 块或 320000 字节（16 kHz PCM16 mono 下约 10 秒）；队列满、字节超限或奇数字节 PCM 共用“音频发送积压，已停止本次识别，请重试。”异常，主动取消管线并结束会话，不会自动续录。仅凭该文案不能区分这三个条件，更不能确定网络积压的具体起因。
- `DictationCoordinator` 从启动起设整个会话两分钟硬超时，覆盖录音、连接及完成；超时与手动取消均归类 NoSpeech，丢弃临时录音且不结算终稿。这是独立的长录音截断风险，不符合带错误弹窗的典型路径。
- 正常用户 `Get-CimInstance Win32_LogicalDisk` 查询显示 C 盘约 6.28 GiB、录音所在 D 盘约 414.5 GiB 可用，不支持当前磁盘已满的判断；历史瞬时故障无法据此绝对排除。
- 未找到应用持久化会话错误日志；错误只存运行时 LastError，下一次正常完成会清除。悬浮错误与托盘通知均请求显示约 4 秒。仅检查 WAV 大小和时间，未读取录音内容；最近存在正常提交的 WAV，但文件元数据不能证明某次识别是否成功。
- 下一步：取得发生时完整错误文案或尚未被覆盖的设置页错误；若继续修复，优先增加不含音频、文本和凭据的故障分类及队列统计，再分别处理上传积压和两分钟静默取消，避免盲目扩大缓冲区。

## 2026-10-20：取消积压限制并支持十分钟录音

- 按用户要求移除 AudioPipeline 的 500 块／320000 字节待发送上限，改为无块数限制的有序队列；保留奇数字节 PCM 格式检查，并使用独立文案。
- 移除整个会话两分钟静默取消。成功启动采集后计时，十分钟自动 Release，按正常停止路径保存 WAV、排空队列并获取终稿；十二分钟仍未完成则明确报告上传或识别超时。原连接十秒、发送结束后终稿十五秒超时保持不变。
- 当前 PCM16、16 kHz、单声道数据率为 32000 字节／秒，十分钟约 19.2 MB 原始音频，不需要预留或分配 1 GB。队列还有对象开销，实际内存高于纯音频大小。
- 按用户规则未运行测试。正常用户执行 `D:/Program/dotnet/dotnet.exe publish src/VoiceTyper.App/VoiceTyper.App.csproj -c Release -r win-x64 --self-contained true -o artifacts/SayInput-1.2.0-win-x64 -p:DebugType=None -p:DebugSymbols=false` 成功，退出码 0；先终止原进程，覆盖原 EXE，未新建测试 EXE或启动应用。发布与构建 Core DLL SHA-256 一致；修改源码空白检查通过。
- 仍需人工确认：超过原十秒积压阈值后继续采集和恢复上传；超过原两分钟可继续录音；十分钟自动停止、完成转写并恢复系统输出；Esc 与提前停止正常。客户端时长放宽不代表已验证云端十分钟会话能力。
- 下一步：用户启动原路径 EXE 手动验收上述行为，尤其关注十分钟自动停止后上传期间的静音恢复时机。

## 2026-10-20：v1.4.0 发布

- 用户授权推送 main、创建 Release 并将版本从 1.3.0 升至 1.4.0；更新项目版本、发布与冒烟脚本路径、README 下载及 SHA-256。包含此前取消积压上限与十分钟录音改动，继承 1.3.0 全部功能。
- 正常用户 dotnet publish 自包含 win-x64 构建成功，退出码 0；产物位于 artifacts/SayInput-1.4.0-win-x64。按用户要求未运行测试或启动候选程序。
- 目录及 ZIP 隐私扫描通过，不含 data、recordings、key.txt；ZIP 共 477 个文件、70734318 字节，SHA-256 为 0a26c4b39986f2d65086554c57203d48af9566ce931022f6e50cc8d7a2148adf；校验文件 artifacts/SHA256SUMS-1.4.0.txt。
- 复用正常 Windows 用户 keyring 凭据，gh auth status 有效；fetch 后 HEAD 与 origin/main 无差异。仅暂存七个有意源码、脚本和文档，保留所有无关生成产物及用户数据。
- Release 目标地址：https://github.com/cantonadong/SayInput/releases/tag/v1.4.0 。下一步：核对远端发布状态、main/tag 提交和附件摘要；长录音及网络积压仍待用户人工验收。

## 2026-10-21：Rust 原生重写设计

- 用户要求移除 .NET/WPF/WinForms，以 Rust 重写，保留英文与简体中文、现有功能，优化内存与 CPU。已对照当前设置、凭据存储、便携路径、README 和历史记录梳理迁移范围。
- 新增 docs/superpowers/specs/2026-10-21-rust-native-design.md，包含 Win32 原生界面方案、功能兼容清单、DPAPI 字节兼容、事件驱动生命周期、磁盘承接音频积压及性能目标。当前为待审阅设计，尚未修改产品源码或替换 EXE。
- 未构建、未运行测试、未启动或终止现有程序；保留现有工作区变更及产物。性能指标为目标，不是实测结果。
- 下一步：用户审阅规格后编写实现计划，再进入迁移。

## 2026-10-21：Rust 重写规格批准与实现计划

- 用户已批准 Rust 原生重写规格。新增 docs/superpowers/plans/2026-10-21-rust-native.md，按存储兼容、音频、协议、桌面集成、会话组装和最终交付分六阶段，明确模块接口及人工验收。
- 已确认当前分支 main，rustc/cargo 均为 1.99.0；本轮未安装依赖、未修改产品源码、未构建或运行测试。计划中的性能数字仍为目标。
- 计划明确保持旧 DPAPI entropy/文件名兼容、数值枚举、资源嵌入、静态 CRT、磁盘承接积压、同路径 EXE 覆盖及原 EXE 的 .bak 备份。保留已有产物和用户数据。
- 验证：对设计、实现计划和进展记录执行限定范围 git diff --check；下一步等待用户审阅计划并选择本会话直接执行或子代理方式。

## 2026-10-21：Rust 原生重写候选交付

- 用户批准直接执行实现计划。新增 rust 工程，以原生 Win32/Common Controls 替换 WPF/WinForms；系统 WASAPI 转换为 16 kHz PCM16 mono，WinHTTP 异步 WebSocket 使用系统 TLS，图标与四种提示音内嵌，界面仅英文和简体中文。
- 迁移会话控制、右 Alt 点按/按住、Esc 取消、逐端点静音恢复、三行实时文字、托盘状态/启用/复制、麦克风与业务连接测试、凭据编辑/全局保存、启动项校准、单实例、录音归档及输入失败恢复。保留旧 JSON 字段、数值枚举、未知字段和 DPAPI SHA-256 entropy/文件名格式；未读取真实凭据进行开发验证。
- 性能实现采用阻塞消息/事件等待、录音线程按需启动、200ms 发包、共享磁盘 WAV 承接网络积压、音量/partial 更新限频、关闭设置释放控件/GDI、会话结束释放网络/音频资源。保持600秒正常停止、720秒兜底及15秒终稿等待。实际内存/CPU降幅尚未测量。
- 运行一次独立只读源码审查，修复 WinHTTP 跨方向错误导致缓冲提前释放、关闭通知丢唤醒、托盘嵌套消息丢失、剪贴板 NULL owner 和事务竞态、取消后仍可能注入、云端失败丢正常录音、WASAPI 尾部未排空等问题；实际磁盘错误类型也保留。短录音在握手前完成时，发送读取路径与归档改名同步，避免找不到音频文件。
- 环境裁决：本机无 MSVC，PATH 中 link.exe 属于 Git。使用已安装 GNU Rust 与已有 LLVM-MinGW/LLD，系统 msvcrt.dll 无需额外分发。新增脚本支持 ToolchainPath；未修改其他仓库或系统 PATH 持久设置。旧 C# 源码保留作为行为参考。
- 最终验证：cargo fmt 完成；scripts/build-rust.ps1 -Lint（fmt --check、Clippy -- -D warnings）退出0；正常用户运行 scripts/build-rust.ps1，Release 编译及部署退出0。首轮受限环境覆盖因正常用户进程仍占用入口失败，获批正常用户执行后成功；脚本现等待旧进程实际退出再覆盖。
- 交付入口仍为 artifacts/SayInput-1.2.0-win-x64/SayInput.exe，ProductVersion=1.4.0 Rust，大小1,412,096字节，SHA-256=38B2B894917C8E9EB97F8B3A7E307DE3EE8EAB42362C64C6598063CC91E8D291。原EXE保存为同目录 SayInput.exe.pre-rust.bak，未移除 data、recordings、旧 DLL 或其他工作区产物。
- PE 静态导入仅为 Windows 系统 DLL，不含 .NET/CLR、浏览器或需另行分发的运行库；构建与交付哈希一致。PowerShell 脚本解析通过；限定范围源码/文档空白检查通过。按用户规则未运行测试、未启动程序、未开展云端或性能采样；无推送/新 Release。
- 详细状态与审查修复见 docs/rust-migration-checklist.md，人工验收见 docs/rust-manual-acceptance.md。下一步：用户运行原入口，首先核对旧配置/凭据、实际麦克风、两种热键模式、静音恢复、三行最新文字和最终输入，再核对长录音/网络积压及内存CPU样本；未做人工验收前不宣称完整运行兼容或量化性能收益。
