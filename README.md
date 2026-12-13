# douyu-cli

斗鱼直播间命令行播放器：一条 `douyu <房间号>` 直接用 mpv 硬解播放，绕开网页端的高占用，也不用装官方客户端。

单个 bash 脚本，零仓库依赖——Python 部分（`requests` + `pyexecjs`）由 `uv` 临时拉起。

## 依赖

| 工具 | 用途 |
|---|---|
| `mpv` | 播放器（硬解） |
| `uv` + `python3` | 临时环境跑取流逻辑；`requests`、`pyexecjs` 由 `uv run --with` 即时提供 |
| `node` | `pyexecjs` 需要一个 JS 运行时来执行斗鱼的签名脚本 |
| `curl` | 走 `getH5Play` 接口（见「原理」） |

## 安装

```bash
git clone git@github.com:1yx/douyu-cli.git
ln -s "$PWD/douyu" ~/.local/bin/douyu
```
## 用法

```
douyu <房间号> [--cookie 文件] [--rate N | --rates] [--daemon] [--truncate]
  --rates    列出画质档位，不播放
  --rate N   指定画质；默认原画
  --cookie F 指定 Netscape 格式 cookie 文件；默认 ~/.config/douyu/cookies.txt
  --daemon   mpv 后台运行，关闭终端不中断；mpv 日志追加到 ~/.config/douyu/mpv-<房间号>.log
  --truncate 配合 --daemon，启动前清空该房间的旧日志（默认追加）
```

```bash
douyu 9999                      # 匿名，默认原画档
douyu 9999 --rates              # 只读 CDN 和画质档位
douyu 9999 --rate 8             # 指定蓝光8M
douyu 9999 --cookie ~/c.txt     # 显式指定 cookie 文件
douyu 9999 --daemon             # 后台播放，关掉终端也不中断
douyu 9999 --daemon --truncate  # 后台播放，日志从空文件开始
```

## Cookie（登录态）

不带 cookie 时，斗鱼会把请求当未登录处理，**画质被压到高清（960×540）**，`--rate` 不生效。

### 获取

浏览器登录斗鱼后用 cookie 导出扩展（如 "Get cookies.txt LOCALLY"）导出 **Netscape 格式**

### 有效期

`acf_auth` / `acf_uid` 自导出起约 **2 天**即过期。
`dy_did` / `acf_did` 等设备类 cookie 可到一年以上。

## 工作原理

```
betard/<rid>            → 真实房间号、开播状态
swf_api/homeH5Enc       → 取回斗鱼的签名 JS，用 pyexecjs(Node) 执行，得到签名参数
lapi/live/getH5Play     → 全画质取流（这条走 curl，见下）
        ↓ 失败
lapi/live/hlsH5Preview  → 免签名预览流（单档）兜底
        ↓
mpv --title="斗鱼 <rid>" <url>
```

