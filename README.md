# douyu-cli

斗鱼直播间命令行播放器：一条 `douyu <房间号>` 直接用 mpv 硬解播放，绕开网页端的高占用，也不用装官方客户端。

单个 bash 脚本，零仓库依赖——Python 部分（`requests` + `pyexecjs`）由 `uv` 临时拉起，不污染系统环境。

## 依赖

| 工具 | 用途 |
|---|---|
| `mpv` | 播放器（硬解） |
| `uv` + `python3` | 临时环境跑取流逻辑；`requests`、`pyexecjs` 由 `uv run --with` 即时提供 |
| `node` | `pyexecjs` 需要一个 JS 运行时来执行斗鱼的签名脚本 |
| `curl` | 走 `getH5Play` 接口（见「原理」） |

macOS / Linux 均可。用法输出使用 `sed -E`，BSD 与 GNU sed 都兼容。

## 安装

```bash
git clone git@github.com:1yx/douyu-cli.git ~/Repositories/douyu-cli
ln -s ~/Repositories/douyu-cli/douyu ~/.local/bin/douyu
```

脚本在仓库里已带可执行位；若是复制而非符号链接，记得 `chmod +x`。

## 用法

```
douyu <房间号> [--cookie 文件] [--rate N | --rates]
  --rates    列出画质档位，不播放
  --rate N   指定画质；默认原画(最高档, rate=0)
  --cookie F 指定 cookie 文件(Netscape 格式)；默认 ~/.config/douyu/cookies.txt
```

```bash
douyu 9999                      # 匿名，默认原画档
douyu 9999 --rates              # 只看 CDN 和画质档位
douyu 9999 --rate 8             # 指定蓝光8M
douyu 9999 --cookie ~/c.txt     # 显式指定 cookie 文件
douyu 9999 ~/c.txt              # 第二个位置参数同样当 cookie 文件
```

无参数运行会打印上面的用法。

## Cookie（登录态）

不带 cookie 时斗鱼会把请求当未登录处理，**画质被压到高清（960×540）**，`--rate` 不生效。要看 2K60 / 蓝光档位需要提供登录 cookie。

### 获取

浏览器登录斗鱼后用 cookie 导出扩展（如 "Get cookies.txt LOCALLY"）导出 **Netscape 格式**（文件首行为 `# Netscape HTTP Cookie File`），保存为：

```
~/.config/douyu/cookies.txt      # 建议 chmod 600
```

文件存在即自动加载，无需传参；也可用 `--cookie` 或第二个位置参数覆盖。

### 它影响什么

- 注入到请求里作为登录态
- 从中取 `acf_did` / `dy_did` 作为设备号 `did`，参与签名
- 脚本会检查 `acf_auth` 的过期时间，**过期会打印警告**（不阻断，但画质会被压档）

### 有效期

实测 `acf_auth` / `acf_uid` 自导出起约 **2 天**即过期（`dy_did` / `acf_did` 等设备类 cookie 可到一年以上）。看到过期警告就重新导出覆盖文件。

> cookie 文件含登录凭据，只放 `~/.config/douyu/`，**不要**放进仓库。

## 原理

```
betard/<rid>            → 真实房间号、开播状态
swf_api/homeH5Enc       → 取回斗鱼的签名 JS，用 pyexecjs(Node) 执行，得到签名参数
lapi/live/getH5Play     → 全画质取流（这条走 curl，见下）
        ↓ 失败
lapi/live/hlsH5Preview  → 免签名预览流（单档）兜底
        ↓
mpv --title="斗鱼 <rid>" <url>
```

几个设计取舍：

- **`getH5Play` 走 curl**：该接口对 python-requests 的 TLS 指纹一律返回 `error -9`，curl 的指纹则可以通过；其余请求仍走 python。
- **签名盐动态提取**：`homeH5Enc` 返回的脚本里内嵌当天日期的盐，脚本每次运行时从中正则提取，跨天不会失效。
- **CDN 选择**：优先非 `scdn` 前缀的节点（避开 P2P），没有再退回列表首个。
- **自动降级**：斗鱼改动签名 JS 时，`getH5Play` 路径会挂掉，脚本自动回退到预览流——表现为"画质变低"而不是"报错不能用"。

## 注意事项

- 连续快速调用会触发斗鱼的软风控（几秒到几分钟自愈），正常看直播每次一两条流碰不到。
- 签名 JS 被斗鱼改版是唯一真实薄弱点；届时 yt-dlp / real-url 之类工具通常一起挂，等上游修了同步签名逻辑即可。
- 命令行工具与浏览器共用系统 DNS：若本机对 `douyu.com` 做过 `/etc/resolver` 级别的屏蔽，脚本同样打不开。

## 背景

2026-08-22 ～ 08-27 期间由 pi 会话生成并迭代，原先裸放在 `~/.local/bin/douyu`，2026-12-09 纳入本仓库，`~/.local/bin/douyu` 改为符号链接。
