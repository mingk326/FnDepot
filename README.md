# FnDepot（mingk326 的应用源）

飞牛 OS 第三方原生 fpk 应用源，结构与 [shuangji66/FnDepot](https://github.com/shuangji66/FnDepot) 一致：`fnpack.json` 描述应用与版本，图标 / 预览图 / 说明放在对应应用目录，安装包通过 GitHub Release 分发。

当前提供：

| 包名 | 显示名 | 说明 | 平台 |
|---|---|---|---|
| `wb2api` | wb2api | WorkBuddy2API：把腾讯 CodeBuddy 账号包装成 OpenAI 兼容 API 的网关，自带 Web 管理面板 | x86 / arm |
| `artex` | ARTEX BaaRai 版 | AI 驱动的自动化安全测试平台（英文界面），PostgreSQL 16.14 由依赖包提供，内置 10 个技能，原生 fpk | x86 / arm |
| `artexcn` | ARTEX RuoJi6 版 | 中文界面的 ARTEX（默认简体中文），含定时任务、代理池、请求重放、案件与 MCP，0.3.31–0.3.36 补齐任务凭据、目标审批门禁与覆盖账本，修复 PATH 与共享目录，并加入同源重定向、DNS 解析器、沙箱清理与 stdio MCP 安全加固，独立数据库可与 BaaRai 版并存 | x86 / arm |
| `artexpg` | ARTEX PostgreSQL | ARTEX BaaRai 版 / RuoJi6 版的数据库依赖包：PostgreSQL 16.14，仅监听 127.0.0.1:55432 | x86 / arm |

## 添加应用源

飞牛 OS → 应用中心 → 设置 → 第三方应用源 → 添加源，填入**仓库地址**：

```
https://github.com/mingk326/FnDepot
```

客户端会自己去拉取默认分支（`main`）根目录下的 `fnpack.json`，无需填清单文件的直链——这也是社区第三方源通用的填写方式（约定：仓库必须公开、仓库名严格叫 `FnDepot`、清单放在默认分支根目录）。

如果客户端版本不接受仓库地址，可改用清单直链（二选一）：

```
https://raw.githubusercontent.com/mingk326/FnDepot/main/fnpack.json
https://cdn.jsdelivr.net/gh/mingk326/FnDepot@main/fnpack.json
```

添加后在应用中心搜索 `wb2api` 即可安装。

## 直接下载

- [wb2api 1.26.1 x86](https://github.com/mingk326/FnDepot/releases/download/wb2api-2026.11.25/wb2api-1.26.1-x86.fpk)
- [wb2api 1.26.1 arm](https://github.com/mingk326/FnDepot/releases/download/wb2api-2026.11.25/wb2api-1.26.1-arm.fpk)

历史版本见 [Releases](https://github.com/mingk326/FnDepot/releases)：1.13.3–1.26.1（每版 x86 / arm）。1.25.2 起账号 `auths/`、`state.json`、`config.json` 存放在「文件管理 → 应用文件 → wb2api」，升级自动迁移。

## 其他应用

- [WorkBuddy Manager 2.13.1 x86](https://github.com/mingk326/FnDepot/releases/download/wbmgr-2026.12.26/wb2mgr-2.13.1-x86.fpk)
- [WorkBuddy Manager 2.13.1 arm](https://github.com/mingk326/FnDepot/releases/download/wbmgr-2026.12.26/wb2mgr-2.13.1-arm.fpk)
- 旧版：[2.12.13 x86](https://github.com/mingk326/FnDepot/releases/download/wbmgr-2026.12.25/wb2mgr-2.12.13-x86.fpk) / [arm](https://github.com/mingk326/FnDepot/releases/download/wbmgr-2026.12.25/wb2mgr-2.12.13-arm.fpk) · [2.12.12 x86](https://github.com/mingk326/FnDepot/releases/download/wbmgr-2026.12.24/wb2mgr-2.12.12-x86.fpk) / [arm](https://github.com/mingk326/FnDepot/releases/download/wbmgr-2026.12.24/wb2mgr-2.12.12-arm.fpk) · [2.12.10 x86](https://github.com/mingk326/FnDepot/releases/download/wbmgr-2026.12.23/wb2mgr-2.12.10-x86.fpk) / [arm](https://github.com/mingk326/FnDepot/releases/download/wbmgr-2026.12.23/wb2mgr-2.12.10-arm.fpk) · [2.12.9 x86](https://github.com/mingk326/FnDepot/releases/download/wbmgr-2026.12.22/wb2mgr-2.12.9-x86.fpk) / [arm](https://github.com/mingk326/FnDepot/releases/download/wbmgr-2026.12.22/wb2mgr-2.12.9-arm.fpk) · [2.12.8 x86](https://github.com/mingk326/FnDepot/releases/download/wbmgr-2026.12.18/wb2mgr-2.12.8-x86.fpk) / [arm](https://github.com/mingk326/FnDepot/releases/download/wbmgr-2026.12.18/wb2mgr-2.12.8-arm.fpk) · [2.12.7 x86](https://github.com/mingk326/FnDepot/releases/download/wbmgr-2026.12.16/wb2mgr-2.12.7-x86.fpk) / [arm](https://github.com/mingk326/FnDepot/releases/download/wbmgr-2026.12.16/wb2mgr-2.12.7-arm.fpk) · [2.12.6 x86](https://github.com/mingk326/FnDepot/releases/download/wbmgr-2026.12.15/wb2mgr-2.12.6-x86.fpk) / [arm](https://github.com/mingk326/FnDepot/releases/download/wbmgr-2026.12.15/wb2mgr-2.12.6-arm.fpk) · [2.12.5 x86](https://github.com/mingk326/FnDepot/releases/download/wbmgr-2026.12.12/wb2mgr-2.12.5-x86.fpk) / [arm](https://github.com/mingk326/FnDepot/releases/download/wbmgr-2026.12.12/wb2mgr-2.12.5-arm.fpk) · [2.12.4 x86](https://github.com/mingk326/FnDepot/releases/download/wbmgr-2026.12.09/wb2mgr-2.12.4-x86.fpk) / [arm](https://github.com/mingk326/FnDepot/releases/download/wbmgr-2026.12.09/wb2mgr-2.12.4-arm.fpk) · [2.12.3 x86](https://github.com/mingk326/FnDepot/releases/download/wbmgr-2026.12.03/wb2mgr-2.12.3-x86.fpk) / [arm](https://github.com/mingk326/FnDepot/releases/download/wbmgr-2026.12.03/wb2mgr-2.12.3-arm.fpk) · [2.12.2 x86](https://github.com/mingk326/FnDepot/releases/download/wbmgr-2026.12.01/wb2mgr-2.12.2-x86.fpk) / [arm](https://github.com/mingk326/FnDepot/releases/download/wbmgr-2026.12.01/wb2mgr-2.12.2-arm.fpk)

WorkBuddy Manager 是 CodeBuddy 账号池管理控制台（内含 OpenAI 兼容反代网关），本包为飞牛原生 fpk，内置 Python 运行时与上游网关，不需要 Docker。默认面板端口 `7864`，自带网关默认仅监听 `127.0.0.1:7865`。2.13.1 同步上游 v2.13.1（按额度排队、图片上下文预算、每分钟请求数限制、企业微信重登提醒、复制邀请链接；修复生图/视频切页、媒体请求日志账号回填、账号保护复核等）；2.12.13 同步上游 v2.12.13（stop 传字符串自动转数组、上游声明不可重试的参数错误直接 400 透传不再轮池报 503 #577）；2.12.12 同步上游 v2.12.12（生图台 / 生视频台与 /v1/images、/v1/videos 媒体接口、不再显示账号保护预警横幅、工具搜索 32MB 请求体上限 #574、媒体 token 用量与视频对账修复）；2.12.10 同步上游 v2.12.10（国际版每日签到、国际版自动初始化与 14017 冷却自愈、桌面端账号切换、批量签到错峰与跳过不可用账号）；2.12.9 同步上游 v2.12.9（账号批量停用/启用/删除 #553、修复「需重登」误报 #546、升级后 304 旧 HTML 修复 #554、整页滚动条 #549）；2.12.8 同步上游 v2.12.8（修复 cn 限定密钥的账号回填恒为空 #542、流式工具调用空 id 覆盖 call_id #547、双容器部署 DB 提示 #538）；2.12.7 同步上游 v2.12.7（新增裸模型名跨域负载均衡 off/merge/cn_first；国际版积分接受单数 credit；systemd 账号回填兼容主机名字段；SQLite WAL 不可用时自动降级 DELETE）；2.12.6 同步上游 v2.12.6（按 key 查询用量明细与日志时间窗；资源点包不再算进积分余额；socks5:// 改本机解析 DNS；新增 device_headers 开关可关设备头）；2.12.5 同步上游 v2.12.5（上游不支持的内容类型如 input_audio 首遇即 400 透传、不再轮完整账号池；账号备注显示到仪表盘/用量/日志；Anthropic 与 Responses 协议补齐；长期未活动账号弱提示）；2.12.4 同步上游 v2.12.4（请求日志账号回填按 completion tokens 对号、HTML 条件请求通配 If-None-Match 返回 304、计费请求补设备指纹、同账号并发刷新串行合并、systemd LogNamespace 日志读取、注入身份句出站清洗）；2.12.3 同步上游 v2.12.3（每日任务面板按版本显示、分组密钥路由隔离修复、非 Docker 不再探测 docker、「只保留面板」不再关闭活跃上报）；2.12.2 同步上游 v2.12.2（请求日志按账号筛选、登录跨 IP 全局限速、首帧等待上限面板可调、代理测活提示细化）；2.12.1 同步上游 v2.12.1（国际版 `/v1/models` 空列表修复、账号列表排序记忆、积分收支折线共用刻度）；2.12.0 同步上游 v2.12.0（代理线路保存后即时生效、流式请求空闲 120 秒自动结束、出站 UA 对齐 `WorkBuddy/5.11.3`、数据库自动维护与手动压缩、账号级「不参与任务」开关）；2.11.24 新增「自带网关监听地址」设置：可在安装向导或应用设置里改为 `0.0.0.0:7865` 供局域网直接调用（需注意网关密钥与防火墙，修改后重启生效）；2.11.22 把账号、密钥、用量数据库与上游配置迁到「文件管理 → 应用文件 → wbmgr」（`data/manager.db`、`upstream/`），升级自动迁移。

安装后面板地址：`http://<NAS-IP>:7863/panel`，模型地址：`http://<NAS-IP>:7863/v1`。面板需**管理员密钥**（安装向导设置的密钥自动为管理员），普通密钥只能调用模型接口。

### ARTEX RuoJi6 版 0.3.36

- [ARTEX RuoJi6 版 0.3.36 x86](https://github.com/mingk326/FnDepot/releases/download/artexcn-2026.12.06/artexcn-0.3.36-x86.fpk)
- [ARTEX RuoJi6 版 0.3.36 arm](https://github.com/mingk326/FnDepot/releases/download/artexcn-2026.12.06/artexcn-0.3.36-arm.fpk)
- 同样依赖 [ARTEX PostgreSQL 16.14.1](https://github.com/mingk326/FnDepot/releases/tag/artexpg-2026.11.19)
- 旧版：[0.3.35 x86](https://github.com/mingk326/FnDepot/releases/download/artexcn-2026.11.19e/artexcn-0.3.35-x86.fpk) / [arm](https://github.com/mingk326/FnDepot/releases/download/artexcn-2026.11.19e/artexcn-0.3.35-arm.fpk) · [0.3.34 x86](https://github.com/mingk326/FnDepot/releases/download/artexcn-2026.11.19d/artexcn-0.3.34-x86.fpk) / [arm](https://github.com/mingk326/FnDepot/releases/download/artexcn-2026.11.19d/artexcn-0.3.34-arm.fpk) · [0.3.33 x86](https://github.com/mingk326/FnDepot/releases/download/artexcn-2026.11.19c/artexcn-0.3.33-x86.fpk) / [arm](https://github.com/mingk326/FnDepot/releases/download/artexcn-2026.11.19c/artexcn-0.3.33-arm.fpk)

默认**简体中文**界面，可在右上角切换英文；首次打开直接设置管理员密码（至少 8 位），**没有初始化令牌**，不用翻日志。默认 Web 端口 `28789`、代理 `127.0.0.1:28790`、独立数据库 `artexcn`，因此可以和上面的 ARTEX BaaRai 版并存。内置 10 个技能（中文版 3 个 + 英文版 7 个）。上游 [RuoJi6/ARTEX](https://github.com/RuoJi6/ARTEX)，AGPL-3.0，**仅限已授权目标使用**。

**登录信息**：用户名固定 `ARTEX`；没有内置默认密码，首次打开时自行设置（至少 8 位），测试/演示环境常用 `admin123456`。忘记密码可在应用目录执行 `reset-password.sh -p '新密码'` 重置，无需重启服务。

**任务文件位置**：`/vol4/@appshare/artexcn/tasks/<任务ID>`，即「文件管理 → 应用文件 → artexcn」，可直接查看和删除；首次升级会自动迁移旧目录的数据。

0.3.31 补齐了 BaaRai 版独有的三组能力（默认关闭）：任务凭据管理、资产目标审批门禁、覆盖账本；0.3.32 把它们全部接入界面；0.3.33 修复日志级别误判；0.3.34 修复 agent 执行命令全部失败（进程无 PATH 导致 bash 找不到）并把任务文件改到应用共享目录；0.3.35 修复「应用文件」看不到 artexcn、共享目录不自动创建（共享目录改为在 `config/resource` 中声明）；0.3.36 为安全加固（模型客户端同源重定向、DNS enrichment 跟随部署解析器、沙箱清理错误上报、沙箱模式拒绝宿主 stdio MCP），基于上游 v0.3.35。升级时数据库增量由启动自动补齐。

### ARTEX BaaRai 版 0.6.3

- [ARTEX 0.6.3 x86](https://github.com/mingk326/FnDepot/releases/download/artex-2026.11.19b/artex-0.6.3-x86.fpk)
- [ARTEX 0.6.3 arm](https://github.com/mingk326/FnDepot/releases/download/artex-2026.11.19b/artex-0.6.3-arm.fpk)
- [ARTEX PostgreSQL 16.14.1 x86](https://github.com/mingk326/FnDepot/releases/download/artexpg-2026.11.19/artexpg-16.14.1-x86.fpk)
- [ARTEX PostgreSQL 16.14.1 arm](https://github.com/mingk326/FnDepot/releases/download/artexpg-2026.11.19/artexpg-16.14.1-arm.fpk)
- 旧版：[ARTEX PostgreSQL 16.14 x86](https://github.com/mingk326/FnDepot/releases/download/artex-2026.11.19/artexpg-16.14-x86.fpk) / [arm](https://github.com/mingk326/FnDepot/releases/download/artex-2026.11.19/artexpg-16.14-arm.fpk)
- 旧版：[ARTEX 0.6.2 x86](https://github.com/mingk326/FnDepot/releases/download/artex-2026.11.19a/artex-0.6.2-x86.fpk) / [arm](https://github.com/mingk326/FnDepot/releases/download/artex-2026.11.19a/artex-0.6.2-arm.fpk) · [0.6.1 x86](https://github.com/mingk326/FnDepot/releases/download/artex-2026.11.19/artex-0.6.1-x86.fpk) / [arm](https://github.com/mingk326/FnDepot/releases/download/artex-2026.11.19/artex-0.6.1-arm.fpk) · [0.6.0 x86](https://github.com/mingk326/FnDepot/releases/download/artex-2026.11.19/artex-0.6.0-x86.fpk) / [arm](https://github.com/mingk326/FnDepot/releases/download/artex-2026.11.19/artex-0.6.0-arm.fpk)

0.6.1 起包含桌面入口：安装后飞牛桌面会直接出现 ARTEX 图标，点击打开 Web 界面（此前 0.6.0 安装后无桌面图标）。

0.6.2 修复了任务里 agent 执行命令全部失败（`exec: "bash": executable file not found in $PATH`，原因是应用中心拉起的进程没有 PATH），并把任务产物改到应用共享目录：文件管理 → 应用文件 → artex → `tasks/<任务ID>`，首次升级自动迁移旧数据。0.6.3 修复「应用文件」看不到 artex、共享目录不自动创建（共享目录改为在 `config/resource` 中声明）。

ARTEX 是 AI 驱动的自动化安全测试平台（上游 [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)，AGPL-3.0），**仅限已获得明确授权的目标使用**。本包为飞牛原生 fpk，PostgreSQL 16.14 由依赖包 `artexpg` 提供（安装时应用中心自动先装，仅监听 `127.0.0.1:55432`），默认端口 `8787`，安装后访问 `http://<NAS-IP>:8787/`。应用中心会自动拉取依赖，也可先手动安装 `artexpg`。artexpg 16.14.1 起数据库数据在「文件管理 → 应用文件 → artexpg → pgdata」，请勿手动修改或删除。

## 目录结构

```
.
├── fnpack.json              # 应用源清单（schema_version 2）
├── README.md
├── artex/
│   ├── ICON.PNG             # 应用图标
│   └── README.md            # 应用详情页说明
├── artexcn/
│   ├── ICON.PNG
│   └── README.md
├── artexpg/
│   ├── ICON.PNG
│   └── README.md
└── wb2api/
    ├── ICON.PNG             # 应用图标
    ├── README.md            # 应用详情页说明
    └── Preview/
        ├── 1.png
        ├── 2.png
        └── 3.png
```

新增应用时：

1. 新建 `<包名>/` 目录，放入 `ICON.PNG`、`README.md`、`Preview/*.png`
2. 在 `fnpack.json` 的 `apps` 下增加条目，填写 `releases.<版本>.packages.<平台>` 的 `download_url`、`sha256`、`size`
3. 把对应 fpk 上传到 GitHub Release，tag 与 `download_url` 中的路径保持一致
4. 提交并推送，飞牛刷新应用源即可看到

## 说明

- `wb2api` 的上游维护者是 [linguo2625469](https://github.com/linguo2625469/workbuddy2api-panel)，本仓库只负责飞牛原生 fpk 的打包与分发
- 本应用源与腾讯 / CodeBuddy 官方无关，使用前请阅读应用详情页中的使用说明与风险提示
