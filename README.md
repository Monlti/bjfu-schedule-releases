<div align="center">
  <img src="assets/logo.png" width="96" alt="BJFU 课表图标">

  # BJFU 课表

  **轻量 · 原生** 的北京林业大学校园课表助手<br>
  Rust + NSH · Android 8.0+ (arm64-v8a)

  <p>
    <a href="https://yunpan.bjfu.edu.cn/link/AA53CE6AE1AC2F4E4EBDC3B14111791083"><img src="https://img.shields.io/badge/下载-北林云盘-2EA44F?style=for-the-badge" alt="北林云盘下载"></a>
    <a href="https://github.com/Monlti/bjfu-schedule-releases/releases"><img src="https://img.shields.io/github/v/release/Monlti/bjfu-schedule-releases?style=for-the-badge&amp;label=%E7%89%88%E6%9C%AC&amp;color=0969DA&amp;logo=github&amp;logoColor=white" alt="最新版本"></a>
    <a href="latest.json"><img src="https://img.shields.io/badge/更新源-latest.json-F97316?style=for-the-badge" alt="更新清单"></a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Rust-2024-000000?style=flat&amp;logo=rust&amp;logoColor=white" alt="Rust 2024">
    <img src="https://img.shields.io/badge/NSH-0.8.0-237a55?style=flat" alt="NSH 0.8.0">
    <img src="https://img.shields.io/badge/Android-8.0%2B%20%7C%20arm64--v8a-007EC6?style=flat&amp;logo=android&amp;logoColor=white" alt="Android 8.0+ | arm64-v8a">
  </p>
</div>

![BJFU 课表主界面：周课表、校园工具、我的、课程详情](screenshots/showcase-main.png)

![BJFU 课表校园查询：成绩查询、空教室、学积分与排名、教学计划](screenshots/showcase-tools.png)

## 核心功能

- **多源课表与自定义安排**：默认智慧学伴（免 VPN），可切换数字北林（支持历史学期）与新教务；支持今日课程胶囊、当前时间红线标尺、双击空白切周末、同节冲突 `+N` 切换，以及多周/多日/自定义时段的个人课程增删改；按「学号 + 数据源 + 学期」本地隔离缓存，断网可看。
- **成绩查询与学积分排名**：默认可信成绩单，也可切新教务成绩，支持按学年/学期/课名检索与分数分级标色；独立排名页汇总总学分积、GPA、班级/专业排名、15 项所得学分分类与各学年排名，并自动合并英语四六级成绩。
- **空教室实时检索**：支持今/明/后天与自定义日期、教学楼筛选及「全天无课 / 上午 / 下午 / 晚间 / 1–13 节自选」，结果按楼栋分组分页，直观显示座位数与每节空闲状态。
- **教学计划与智慧课堂**：折叠查看教学执行计划的课程数、总学分与总学时，支持搜索和分组筛选；智慧课堂支持按学期搜课与原生录播播放（进度拖动、±15 秒、0.75x–2x 五档倍速、多机位按课堂时间对齐切换、横屏全屏）。
- **校园卡付款码与余额**：工具页顶部可一键同刷校园卡余额（元）、网费余额、校园网流量（3 位小数占比条）及级联绑定的宿舍电量（度）；付款码支持「启动直达」与系统级 `FLAG_SECURE` 防截屏，离页、退后台、断网或过期立即销毁。
- **云盘共享与实用链接**：本地管理多个北林云盘公开分享入口，支持多层目录面包屑与行内下载；内置校历、时间表（支持原生双指缩放预览）与综素/二课堂平台入口。
- **内置进程内校园 VPN**：集成 EasyConnect SOCKS5 通道，无需系统 VPN 权限，也不接管整机流量；仅新教务、可信成绩单与校园网流量走隧道，其余请求全部直连。
- **外观材质与多账号**：明暗模式 + 6 套配色（默认「缤纷马卡龙」），纯实色 / 柔和模糊 / 全局液态玻璃（三档强度）覆盖底栏、弹窗与抽屉；支持悬浮胶囊或经典贴底底栏、长按拖动切换、轻触振动、多账号安全隔离与每日静默检查更新。

## 下载与使用

从 [北林云盘](https://yunpan.bjfu.edu.cn/link/AA53CE6AE1AC2F4E4EBDC3B14111791083) 获取最新 `arm64-v8a` 安装包，也可在 [GitHub Releases](https://github.com/Monlti/bjfu-schedule-releases/releases) 查看各版本更新说明，或直接在应用内「我的 → 检查更新」检测新版。

- **运行环境**：Android 8.0+（API 26–35），仅支持 `arm64-v8a` 架构，原生库与安装包已按 **16 KB 内存页**对齐。
- **凭据与 VPN**：首次登录输入学号和**数字北林密码**即可直连查本学期课表、历史课表、空教室、余额、付款码、录播与云盘；查**可信成绩单、校园网流量**需在「我的 → 校园 VPN」开启内置 VPN；访问**新教务**（成绩、排名、教学计划）还需在「我的 → 数据源与凭据」单独配置**教务系统密码**。

<details>
<summary>查看各功能 VPN 与密码对照表</summary>

| 功能 | 数据来源 | 内置 VPN | 所需密码 |
| --- | --- | --- | --- |
| 本学期课表、空教室 | 智慧学伴 | 免 VPN（直连） | 数字北林密码 |
| 历史学期课表 | 数字北林 | 免 VPN（直连） | 数字北林密码 |
| 校园卡余额、付款码、网费、宿舍电量 | 校园卡 / 缴费平台 | 免 VPN（直连） | 数字北林密码 |
| 智慧课堂录播、北林云盘下载、检查更新 | 智慧课堂 / 云盘 / 清单源 | 免 VPN（直连） | 数字北林密码（云盘/更新免密） |
| 成绩列表（默认） | 可信成绩单 | **需要** | 数字北林密码 |
| 新教务课表、新教务成绩、学积分排名、教学计划 | 新教务系统 | **需要** | 数字北林密码 + 教务系统密码 |
| 校园网剩余流量 | Dr.COM 自助服务 | **需要** | 数字北林密码 |

</details>

## 隐私与安全

BJFU 课表是直连学校系统的本地客户端，**没有项目方自建的账号或数据中转服务器**：

- **数据仅留本机**：课表、成绩、教学计划、余额快照与自定义课程仅存于应用私有 SQLite 数据库；声明 `android:allowBackup="false"` 不进入系统云备份，无任何第三方统计或广告 SDK。
- **硬件级凭据加密**：密码经遮掩弹窗提交后立即清空输入状态，交由 Rust `SecretString` 与 **Android Keystore 不可导出 AES-256-GCM 密钥**加密写入独立 `secrets.enc`，不落业务库、不进日志。
- **最小权限与防截屏**：仅声明 `INTERNET` 与 `ACCESS_NETWORK_STATE`；全局禁用明文 HTTP（仅放行本地回环 `127.0.0.1` 供进程内 VPN 与本地媒体代理使用）；付款码页面强制启用 `FLAG_SECURE`。

## 声明与致谢

- 内置进程内校园 VPN 基于 [Mythologyli/zju-connect](https://github.com/Mythologyli/zju-connect)（基线提交 `8576e7a16076c4175d6dbe276573a353cf7260be`）按 **GNU AGPL v3** 许可修改适配，针对 Android 宿主会话隔离、连接关闭清理、DNS 回退与 16 KB ELF 对齐进行了工程适配。
- 本项目为面向北京林业大学同学的第三方校园工具，与北京林业大学官方无隶属关系。

<p align="center">
  <a href="https://yunpan.bjfu.edu.cn/link/AA53CE6AE1AC2F4E4EBDC3B14111791083"><img src="https://img.shields.io/badge/北林云盘下载-237a55?style=flat&amp;logo=android&amp;logoColor=white" alt="北林云盘下载" height="24"></a>
  <a href="https://github.com/Monlti/bjfu-schedule-releases/releases"><img src="https://img.shields.io/badge/版本发布记录-237a55?style=flat&amp;logo=github&amp;logoColor=white" alt="版本发布记录" height="24"></a>
  <a href="latest.json"><img src="https://img.shields.io/badge/更新清单-237a55?style=flat&amp;logo=readthedocs&amp;logoColor=white" alt="更新清单" height="24"></a>
</p>
