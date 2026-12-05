# Dsh-Web_hap

## ⛔ 打包铁律（2026-10-16 起，最高优先级）：禁止签名打包

**用户口径：打包不许签名。** 一律遵守，不再讨论：

1. `build-profile.json5` **永远**保持 `"signingConfigs": []`；products 里**不许**出现 `"signingConfig": "default"`。
2. **禁止**在 DevEco 点「自动生成签名」；**禁止**从 `.hvigor\outputs\sync\output.json` 把签名块（certpath / profile / storeFile / 口令）恢复回工程；**禁止**用 `git update-index --skip-worktree` 藏签名配置。
3. 产物固定就是一个：`entry/build/default/outputs/default/entry-default-unsigned.hap`（**未签名**）。
4. 打包命令就是 `hvigorw assembleHap --no-daemon` —— 无签名也能 BUILD SUCCESSFUL（`PackageHap` 跑完，`SignHap` 空过）。
   实测：2026-10-16 15:32，778,567 字节，BUILD SUCCESSFUL。
5. **装机用 HOKIT**（第三方安装器）装未签名包。`hdc install` 装未签名包会报
   `code:9568320 error: no signature file` —— 这是**预期行为，不是故障**，不要为此去补签名。
6. **发版只发未签名包**（签名包里含设备 UDID 白名单等隐私，绝不能上传公开仓库）。
7. 如果历史上不小心补过签名：`git checkout -- build-profile.json5`
   + `git update-index --no-skip-worktree build-profile.json5`，并**删掉** `entry-default-signed.hap`。



**Dsh 鸿蒙版** —— 一个 HarmonyOS（ArkTS + ArkWeb）的 **WebView 多站点壳应用**，
把多个自建 Web 系统装进一个 App 里，快速切换、自动登录、并为折叠屏做了适配。

> 当前版本：**v1.1.26** · `versionCode 1001026`
> 本仓库**只发布未签名包**（用 hokit 安装）。**不预置任何站点** —— 首次打开是空的，
> 请自行添加，或用内置的 WebDAV 备份恢复。
>
> **下载安装包** → [Releases](https://github.com/yushengblog/Dsh-Web_hap/releases)
> （每个版本的 `.hap` 作为附件发布，用 HOKIT 安装）

---

## 功能

### 多站点管理
- 站点分两级：**系统**（如「家里」「公司」）→ **多条地址**
- 每条地址可设**备注名、网址、账号、密码**，可单独**停用**
- 系统名 / 地址可改；系统和地址都支持**排序**（站点页右上角「排序」）
- 每条地址带**连通状态灯**：绿=可打开、橙=打不开、灰=没测过、🔑=已配账号
- 点地址即连接；点不通会给出原因（超时 / 白屏 / SSL / 认证失败），不会卡死
- **不再开机自动探测**：不点的地址没必要探，「点了打不开要能退回来」由白屏兜底负责；
  想看全部状态灯时在站点页手动点「**重新检测**」；**一旦退出站点页立即取消探测**

### 快速切换
- 你的站点配置会**注入到网页左侧栏**（「当前连接情况」那一行），点它弹出**底部切换面板**，
  按系统分组列出所有**未停用**地址，当前项高亮，点一条即切换
- App 会**记住上次进入的站点**，下次打开直接回到那里

### 自动登录
- 地址配了账号密码时，进入登录页会**自动填入并提交**（进入后 1.5s / 3.5s 各尝试一次）
- 凭据只存在**手机本地 preferences**，不写进源码、不写进安装包

### 语音输入（v1.1.24 起有权限，但**还缺 HTTPS**）
> ⚠️ **v1.1.25 实测结论：光有权限仍然录不了音。** 真正的原因不在本 App，
> 而在**访问方式**：DSH 的语音插件要调用 `navigator.mediaDevices.getUserMedia`，
> 而这个 API **只在「安全上下文」里存在**（`https://` 或 `localhost`）。
> 手机通过 `http://192.168.8.6:8443` 打开时，`window.isSecureContext === false`，
> `navigator.mediaDevices` **根本是 undefined**，插件只能报
> 「当前浏览器不支持录音，请使用支持麦克风的浏览器」。
>
> 这个错误在**网页层的安全检查**就抛出了，**根本不会走到 ArkWeb 的权限回调**，
> 所以本 App 里写的授权代码一次都没被执行到。要真正录音，必须让手机走 HTTPS。
> 见下面「已知限制」里的说明。

本 App 这边该做的三处已经全部做好（保留不动，等 HTTPS 打通即生效）：

1. `module.json5` 声明 `ohos.permission.MICROPHONE`（`user_grant`）
2. 首次触发时弹系统授权框，用户点「允许」后记住（见 `ensureMicPermission`）
3. Web 的 `onPermissionRequest` 对 `AUDIO_CAPTURE` 调 `grant()`

只放行**麦克风**；网页若申请摄像头 / 传感器 / MIDI 一律 `deny()`。

### 站点配置入口：「切换站点」面板里的「设置」（v1.1.26 起）
早期版本把「站点」按钮**注入到 DSH 官方设置弹窗**的选项卡条里。这个做法很脆：
官方把设置栏改成 `flex / nowrap / overflow-x: auto` 的**横向滚动单行条**，
并持续新增选项卡（IM机器人 / 状态文案 / WorkBuddy / 技能市场 / 侧边卡片），
「站点」被推到 1335px 宽容器里偏移 607px 的位置（手机可视宽仅 632px），
几乎贴在最右边缘，**必须横向滑动才能看到**，很容易被误认为"菜单项没了"。

v1.1.26 起**彻底放弃**这条路，改在 App 自己的「切换站点」面板里加一个
「**设置**」按钮，紧挨着「关闭」：

- 进入路径更短：点 logo 下方那行地址 → 弹出切换面板 → 点右上「设置」
- **完全不依赖官方 DOM**，官方再怎么改设置栏都不受影响
- 点「设置」会先关掉切换面板，再切到站点配置页（`backToPicker()`）

> 「切换站点」面板从哪来：网页左侧栏「当前连接情况」那一行由注入脚本维护，
> 点它即可打开（见「站点配置注入到网页侧栏」一节）。

### 文件预览：交给官方（v1.1.24 起）
本 App 早期**自带过一个文件查看器**（文本 / Markdown / 带缩放的图片查看器），
起因是 DSH 网页版的文件查看器在 ArkWeb 里提示「文件资源服务不可用」。
官方后来补齐了 Office / 图片 / PDF 预览能力，自建那套已**全部删除**：

- 删除内容：文本与 Markdown 渲染器、图片缩放查看器、Office/PDF 下载后交系统应用打开、
  以及配套的「打开方式」面板（缓存清理 / 大文件阈值）与上下文图片点击拦截
- 代码量：`Index.ets` 由 4020 行 → 3045 行；安装包由 778,567 → 697,548 字节
- 完整旧版存在 git 标签 **`archive-bundled-viewer-20261205`**，随时可回滚：
  `git checkout archive-bundled-viewer-20261205`

### 回车键 = 换行
系统软键盘的回车键声明为 **「换行」**（`enterKeyType: NEWLINE`），
并在**文档开始阶段**注入拦截，把回车从"发送"改成"插入换行"。

- 输入框里按回车 → **插入换行** ✓
- **发送**用界面上的发送按钮（蓝色圆形）—— 与微信 / QQ 在「长按发送键换行」**关闭**时一致
- 带 Shift / Ctrl / Alt / Meta 的回车不受影响

> **「点按发送 + 长按换行」这个组合在 WebView 里做不到**：输入法对点按与长按发出的
> 是**完全相同的回车事件**，页面无从区分。详见「已知限制」。

### WebDAV 备份 / 恢复（推荐开启）
- 站点页底部 →「☁ WebDAV 站点备份 / 恢复」
- 备份目录固定为 **`<你的 WebDAV 根>/DSH/Dsh_zhandian`**，**首次备份自动创建**
- 生成两个文件：
  - `dsh-sites.json` —— 固定名，**可直接在浏览器里下载**
  - `dsh-sites-<时间戳>.json` —— 每次备份留一份历史副本
- 支持**自动备份**：站点有改动时延迟 8 秒自动上传（防抖）；**默认关闭**
- 换机 / 重装后一键「从备份恢复」
- ⚠️ 备份内容**含账号密码**，请确保该目录的访问权限设置正确

### 折叠屏适配
- 按 **Material Design 3 的 Window Size Classes** 做响应式断点：

  | 窗口宽度 | 档位 | 处理 |
  |---|---|---|
  | < 600vp | Compact（外屏） | 单列，内容铺满 |
  | 600–840vp | Medium（内屏展开） | 内容限宽 680vp 居中 |
  | > 840vp | Expanded | 内容限宽 760vp 居中 |

- 展开态下右侧栏是**常驻分栏**，侧滑返回**不会**把它收起来（只有折叠态才收）
- 未使用「平行视界」：那是给原生双栏应用的，WebView 壳硬开会出现两个界面

### 状态栏
- 窗口全屏布局（`setWindowLayoutFullScreen(true)`），状态栏那一条露出的就是**根容器背景**
  —— 即"页面底色自然延伸上去"，**不是单独画的色条**
- 明暗**跟随 DSH 主题**（由网页上报一个布尔值 `setDark`），系统状态栏图标颜色同步切换

### 返回键
按优先级依次：**关网页弹窗 → 收右侧栏（仅折叠态）→ 两段式退出**。

---

## 编译

**环境**：DevEco Studio（HarmonyOS SDK），`compatibleSdkVersion 6.1.1(24)`

```bash
# 在项目根目录
hvigorw assembleHap --no-daemon
# 产物：entry/build/default/outputs/default/entry-default-unsigned.hap
```

**关于签名（⛔ 禁止签名打包）**：`build-profile.json5` 永远保持 `"signingConfigs": []`，
构建产物就是**未签名**的 `entry-default-unsigned.hap`。

**禁止**：在 DevEco 里做「自动签名」、从 `.hvigor\outputs\sync\output.json` 恢复签名块、
用 `skip-worktree` 藏签名配置。**装机**：用 **HOKIT** 装未签名包
（`hdc install` 会报 `no signature file`，这是预期，不要为此补签名）。详见文首【打包铁律】。

> ⚠️ **改注入脚本后请务必先做语法检查**：`injectAll()` 等函数里的注入 JS 是
> 以 ArkTS 字符串拼接的，**编译器不校验其内容** —— JS 语法错了照样编译通过，
> 到设备上才整段脚本解析失败、功能全废。做法见「项目结构」下方的说明。

---

## 项目结构

```
AppScope/                     应用级配置（bundleName、图标、名称、版本号）
entry/src/main/
  ets/pages/Index.ets         全部界面与逻辑（单文件）
  ets/entryability/           入口 Ability
  resources/                  图标、字符串、颜色
```

`Index.ets` 是核心，包含：
- 状态机 `PHASE_PICKER / PHASE_LOADING / PHASE_WEB`
- 站点数据模型 `Group` / `Address`
- 站点页 `PickerPage`、编辑页 `EditPage`、备份页 `BackupPage`、切换面板 `SwitcherSheet`
- WebDAV 客户端（`MKCOL` 用 `@kit.RemoteCommunicationKit` 的 `rcp`，
  因为 `http.RequestMethod` 是封闭枚举、不含 `MKCOL`；`PUT`/`GET`/`DELETE` 仍走 `http` 以保留进度事件）
- 网页增强注入 `injectAll()`（自动登录、状态上报、侧栏插入等）
- **语音输入权限**：`ensureMicPermission()` + `handleWebPermission()`（ArkWeb `onPermissionRequest`）
- **回车=换行**：常量 `ENTER_AS_NEWLINE_JS` + `.javaScriptOnDocumentStart(...)`
- **软键盘回车键声明**：`.onInterceptKeyboardAttach(...)` + `inputMethod.EnterKeyType.NEWLINE`
  （`inputMethod` 来自 `@kit.IMEKit`）

### 改注入脚本后的自检（建议照做）
注入的 JS 是 ArkTS 字符串拼出来的，编译器不校验。改完请：
1. 用脚本把这些 `'...'` 片段按 ArkTS 转义规则**反转义**拼成完整 JS
   （`\\`→`\`、`\'`→`'`、`\uXXXX`→字符）；
2. `node --check` 过一遍语法；
3. 还可以在 IIFE 内部**导出待测函数**（把结尾 `})()` 换成 `;window.__t=mdToHtml;})()`），
   用 Playwright `page.addScriptTag({path})` 注入到电脑浏览器的 DSH 页面里跑真代码。

> 抽取起点要选真正的 `this.js('(function(){…` 那一行，**别用注释标题当起点** ——
> 方法增删后注释位置会变，容易把非 JS 内容也抽进去造成误报。

---

## 已知限制

### 网页版文件查看器在 ArkWeb 里不可用（历史记录）
> **v1.1.24 起本 App 不再自行绕过**，此节仅作为根因记录保留。旧版曾用
> 「同源直调 `POST /api/workspaceFiles/read` 自行渲染」绕开它，
> 该实现已整体删除，完整代码见 git 标签 `archive-bundled-viewer-20261205`。

DSH 的 `file` 资源提供方是**依赖注入式**注册：
「浏览器导出向 `ctx.resources` 注册 `file` 提供方，要求 `resources`、`remote`、
`remote.workspaceFiles` 三者在场」——**缺一个就根本不注册**，
于是 `dsh-resource://file/…` 一律返回 `none`，**且一个请求都不发**。

- 对照证据：`dsh-resource://changes-review/…`（变更审查 / diff）在 ArkWeb 里**正常**，
  说明资源机制本身没坏，**只有 `file` 这一类提供方缺失**
- 同一台手机用 Edge（Chromium）打开同一地址**完全正常** → 属引擎环境差异
- 已逐条实测排除：文件不存在、注入脚本、JS 报错、窄屏、缺新 Web API、UA 平台判断、
  插件未加载、Web 组件属性（9 处）、资源机制整体故障

### 「点按发送 + 长按换行」在 WebView 里无法实现
输入法对**点按**与**长按**发给网页的是**完全相同的普通回车事件** ——
没有不同的 keyCode、没有修饰位、也没有 `repeat`（输入法的长按判定发生在输入法内部，
等它决定好再发事件时，手势已经结束了），**页面无从区分**。

本 App 的做法是声明回车键为「换行」并注入拦截，把回车统一变成换行，
发送改用界面按钮。若目标站点自己提供了"回车发送 / 换行"设置项，可自行切换。

### 其他
- **语音输入必须走 HTTPS**：`navigator.mediaDevices` 只在安全上下文（`https://` 或 `localhost`）
  才存在。通过 `http://<内网IP>:端口` 打开时它恒为 `undefined`，插件报
  「当前浏览器不支持录音」。**这不是本 App 的权限问题**，改 App 代码无效 ——
  必须让访问地址变成 HTTPS（给反向代理加 TLS 证书），或在客户端把该来源
  标记为可信来源。注意 HarmonyOS 的 ArkWeb **没有开放**
  `unsafely-treat-insecure-origin-as-secure` 这类开关（SDK 里无对应 API、
  无命令行参数注入接口、也没有 `chrome://flags`），所以只能从**服务端改 HTTPS**。
- **长按拖拽排序不工作**：ArkWeb 容器里 `List` 的 `onItemDragStart` / `onItemDrop` 实测不触发，
  因此排序统一用「上移 / 下移」按钮
- 网页里的某些引导弹窗无法自动关闭（依赖对方 DOM），需要手动点一次
- 自动登录依赖登录页的 DOM 结构，若目标站点改版可能需要调整注入脚本
- WebDAV 走 **HTTP Basic** 认证；若服务端只允许 Digest / NTLM 则无法使用

---

## 版本记录

| 版本 | 主要变更 |
|---|---|
| v1.1.26 | **去掉设置栏里的「站点」按钮**（官方设置栏是横向滚动条，怎么排都容易被挤出首屏）；改为在「切换站点」面板的「关闭」旁加「**设置**」，点它直接进站点配置页 —— 入口更近，且完全不依赖官方 DOM |
| v1.1.25 | 修复设置里「站点」入口消失：改插到选项卡条首位；同时修掉注入容器选错（`querySelector("[role=dialog]")` 命中屏幕外侧边栏）的 bug；README 更正语音输入结论（缺 HTTPS，非权限问题） |
| v1.1.24 | **新增语音输入权限**（麦克风声明 + 运行时授权 + ArkWeb 放行）；**删除自建文件查看器全套**（文本/Markdown/图片缩放/打开方式/图片拦截） |
| v1.1.23 | 修输入法反复弹出收起（新增 `AUTO_DISMISS_KEYBOARD` 开关，默认关） |
| v1.1.22 | 相对路径兜底（`rbMeta` 反查绝对路径） |
| v1.1.10 | 移除无效的「跨地址 localStorage 同步」；保留回车=换行、图片缩放、Markdown |
| v1.1.9 | **回车 = 换行**：文档开始阶段注入拦截，把回车从"发送"改成插入换行 |
| v1.1.8 | 软键盘回车键声明由 `SEND` 改为 `NEWLINE`（按键标签实测变为「换行」） |
| v1.1.7 | 图片改为**主动接管**（按"面板出现图片"触发），上下文里的图片也能缩放 |
| v1.1.6 | 声明软键盘回车键类型（此版选 `SEND`，后证实不对）；跨地址同步（后移除） |
| v1.1.5 | 文件查看器**支持图片（带缩放）**；非图片二进制交还官方查看器 |
| v1.1.4 | Markdown 渲染；纯文本 / Markdown 模式切换 |
| v1.1.1–v1.1.3 | 自建文件查看器：多候选路径试读、精确关闭出错页签 |

---

## 许可

未指定许可证。如需开源协议请自行添加。
