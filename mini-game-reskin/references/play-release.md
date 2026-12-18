# Google Play 上架与交付

执行日期以当前用户时区为准。下面是工作步骤和查询入口，不是永久有效的政策快照；发布前打开当前官方资料及本应用 Console 核对，记录检索日期与适用条件。

## 1. 产品差异与素材权利

无原作源码时独立编写实现，保留资料来源、原创资源及生成记录；有自有代码才核实其可复用范围。图像/字体/音效按实际许可使用，不能把“公开可见”当作生产复用授权，也不能承诺“换图标、颜色、名字就肯定能过审”。

对照参考游戏列出用户实际可体验的差异，例如完整主题美术、场景与音效、独立关卡编排、教程/目标呈现或经授权的新机制。相同或高度相似内容的多应用需要依据当前重复内容政策判断；必要时建议合并内容或先做更充分差异，不静默发布批量克隆应用。

官方查询：

- Spam / 重复内容：https://support.google.com/googleplay/android-developer/answer/9899034
- Google Play 政策中心：https://play.google.com/about/developer-content-policy/

## 2. 新应用还是已发布更新

先问/查现有商店记录及实际签名；用户不知道时协助核实，不把“不知道”当成可以替换旧密钥。

| 情况 | 处理 |
| --- | --- |
| 独立新应用 | 确定独立包名、本款服务注册/广告 ID、显示名与签名/上传密钥策略 |
| 已有应用更新 | 保留包名、升级身份及必要的存档兼容，递增实际 versionCode |
| 仅改显示名/图标 | 不顺手更改包名、存档键、Firebase 项目与签名 |
| 团队共享 Firebase 等服务 | 依据明确方案注册本款客户端，核实作用域，不强制每款新开组织账号 |

Android 上传产物按当前要求制作签名 AAB；测试安装可按请求提供 APK。iOS 属于 App Store 的另一条流程，不交 AAB 当 iOS 包。

密钥文件、别名、证书指纹及安全存储位置形成内部交接记录，密码走本机安全输入或团队秘密管理。私钥/密码不进公开仓库、skill、素材 ZIP 或宣传图。

官方查询：

- App Bundle：https://developer.android.com/guide/app-bundle
- 应用签名：https://developer.android.com/studio/publish/app-signing

## 3. 构建前核对

按当前官方要求和 Console 报告检查：

- 引擎及 Android 构建链、目标/最低 API、目标设备、ABI 与原生插件兼容。
- 适用的内存页大小要求、权限和过时/冲突 SDK。
- 版本号、签名、开发调试开关、广告测试状态及本款生产 ID。
- 网络安全、隐私入口、离线可用行为及生产服务地址。
- 屏幕方向、多窗口、长宽比、安全区和实际玩法需要；不要把“全部锁竖屏”或“全部必须旋转”当作所有产品的固定规则。

源文件配置、实际 Manifest/包配置和设备运行结果分别检查。只有真正按请求构建了新包，才能说该改动已包含在交付包里。

官方查询：

- 目标 API：https://support.google.com/googleplay/android-developer/answer/11926878
- 16 KB 兼容：https://developer.android.com/guide/practices/page-sizes
- 质量与设备适配：https://developer.android.com/quality

## 4. 隐私、广告与内容声明

依据本款实际 SDK、预加载行为、日志、远程下载、邮箱支持与保存方式制作数据清单，不从其他游戏照搬账号/云存档/排行榜条款。

需要核实：

- 开发者公开名称、支持邮箱和可公开访问的隐私政策 URL。
- SDK 实际处理的数据、目的、共享、加密、保留/删除方式和用户选择。
- 无登录是否确实无账号；有账号时再查适用的账号删除要求。
- 实际受众、年龄与广告配置；不能为了少做合规步骤把面向儿童的产品勾成成人。
- Data safety、含广告、内容分级、App access、适用的隐私/同意入口。
- 如接远程关卡，只描述实际内容更新能力，不顺手建立未经请求的生产服务或宣称支持任意热更代码。

不因“没有登录”就宣称不处理任何数据。隐私政策网页已部署、游戏内链接已接入、Console 已填写分别留证。

官方查询：

- 用户数据：https://support.google.com/googleplay/android-developer/answer/10144311
- Data safety：https://support.google.com/googleplay/android-developer/answer/10787469
- 目标受众：https://support.google.com/googleplay/android-developer/answer/9285070

## 5. 商店材料

按当日 Console 规格导出并验证：

- 已确认的标题、简短描述、完整描述、版本说明。
- 图标、横向宣传图、手机截图和计划支持设备的素材。
- 支持邮箱、隐私 URL；有官网时保持产品名与视觉一致。
- 中文内部说明：文件用途、上传字段、主管待填项。

实际截图来自可运行版本。AI 示范图/宣传插图单独标记，不冒称实机画面；只展示当前产品实际具备的内容，不保证所有 AI 图片都可作为截图通过审核。涉及截图、宣传图和商店内容政策时核对当前规则。

不要编造上架地址、下载按钮、评分、奖项或用户量。引用游戏内容和广告奖励时与实际配置一致。

官方查询：

- 商店图像素材：https://support.google.com/googleplay/android-developer/answer/9866151
- 元数据要求：https://support.google.com/googleplay/android-developer/answer/9898842

## 6. 测试渠道与发布

依用户当前开发者账号、首次发布状态和 Console 实际资格，检查内测/封闭测试及生产访问要求；不写死所有账号统一需要某个测试人数与天数。

建议先在合适测试渠道验证 Play 分发、签名、启动、广告、离线和升级存档。接了 Google Play 原生评分时，系统是否显示评分由平台控制，不能把没有弹框直接判为登录问题。

官方查询：

- 新个人账号测试要求：https://support.google.com/googleplay/android-developer/answer/14151465
- 测试渠道：https://support.google.com/googleplay/android-developer/answer/9845334
- 评分接口：https://developer.android.com/guide/playcore/in-app-review

打包、上传测试轨道、送审和上线是不同操作。用户让“准备上架”时先完成可审查的工程、包和材料；上传/送审/上线按实际授权执行，已明确授权的步骤不反复确认。遇到真正缺失的发布权限再说明缺口。

## 7. 交付清单

按请求给实际完成的部分，不生成空壳包：

1. 源码/差异与运行入口。
2. 项目确认记录、所选示范图、实际样板截图、资源来源清单。
3. 广告策略、SDK 版本、有效配置与测试结果，生产缺项单列。
4. 设备/性能/存档/可玩性验收及已知限制。
5. 请求构建时的 APK/AAB、SHA-256、版本、包名与签名指纹；密钥单独安全交接。
6. 商店文案、图片、隐私网页材料与中文提交指南。
7. 主管待办：控制台待填、正式 URL、未完成的设备/渠道检查。

交付说明准确区分：代码完成、游戏可运行、设备通过、包已构建、网站已部署、Console 已上传、送审中和已通过。不要只说“把 AAB 给主管就结束了”。
