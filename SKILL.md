---
name: macos-cache-cleanup
description: 一键清理 macOS 系统缓存、应用残留、旧版本安装包等，释放磁盘空间。适用于 M1 MacBook Air 等存储空间有限的设备。
---

# macOS 缓存/垃圾清理

## 适用场景

用户说"帮我清理缓存"或"磁盘空间不够了"时使用。

## 步骤

### 1. 先检查磁盘状态和缓存分布

```bash
df -h /
du -sh ~/Library/Caches/*/ 2>/dev/null | sort -rh | head -20
du -sh ~/.Trash/ 2>/dev/null
```

### 2. 安全可删的缓存

| 目录 | 说明 |
|------|------|
| `~/Library/Caches/dotslash/` | 工具下载缓存，可安全删除 |
| `~/Library/Caches/Homebrew/` | 用 `brew cleanup --prune=all` 清理 |
| `~/Library/Caches/pip/` | pip 下载缓存 |
| `~/Library/Caches/pnpm/` | pnpm 缓存 |
| `~/Library/Caches/node-gyp/` | node-gyp 编译缓存 |
| `~/.npm/_cacache` | npm 缓存 |
| `~/Library/Caches/cherrystudio-updater/` | 更新器缓存 |

### 3. 应用级清理（需先问用户）

常见大户：

| 路径 | 类型 | 典型大小 |
|------|------|----------|
| `~/Library/Android/` | Android SDK 模拟器镜像 | 5-8G |
| `~/Library/Containers/com.tencent.xinWeChat/` | 微信 - 清 MessageTemp/Cache/storage | 3-5G |
| `~/Library/Containers/com.goodnotesapp.x/` | GoodNotes 笔记附件 | 5-7G |
| `~/Library/Application Support/Quark/` | 夸克浏览器缓存/视频 | 2G+ |
| `~/Library/Application Support/Microsoft/EdgeUpdater/` | Edge 旧版本安装包残留 | 2G+ |
| `~/Library/Application Support/TRAE SOLO CN/` | TRAE IDE 支持文件 + VM 镜像 | 2-3G |
| `/Applications/TRAE SOLO CN.app` | TRAE 应用本身 | ~500M |
| `~/Library/Mobile Documents/` | iCloud Drive 同步 | 1-2G |

### 4. WeChat 缓存清理命令

```bash
WEIXIN_DIR=~/Library/Containers/com.tencent.xinWeChat/Data/Library/Application\ Support/com.tencent.xinWeChat
VERSION_DIR=$(ls "$WEIXIN_DIR/" 2>/dev/null | grep "^2\." | head -1)
if [ -n "$VERSION_DIR" ]; then
  rm -rf "$WEIXIN_DIR/$VERSION_DIR/Message/MessageTemp/"*
  rm -rf "$WEIXIN_DIR/$VERSION_DIR/Cache/"*
  rm -rf "$WEIXIN_DIR/$VERSION_DIR/storage/"*
fi
```

### 5. 删除应用完整流程

```bash
# 删除 App
rm -rf "/Applications/XXX.app"
# 删除支持文件
rm -rf ~/Library/Application\ Support/XXX/
# 删除缓存
rm -rf ~/Library/Caches/XXX/
# 删除偏好设置
rm -rf ~/Library/Preferences/com.xxx.*
rm -rf ~/Library/Saved\ Application\ State/com.xxx*/
```

### 6. 最终确认释放空间

```bash
df -h /
df -h /System/Volumes/Data
```

## 注意事项

- 清理微信时 **不要删除** `Message/` 目录本身，只删 `MessageTemp/`（那是图片/视频缓存），聊天记录数据库在别处
- 删除应用前务必用 `clarify` 工具询问用户确认
- Android SDK 和 iCloud Drive 清理前需确认用户是否还在使用
- TRAE 是 Trae IDE，删除前确认用户不再使用
- Edge 如果没有在 /Applications 里安装，只删 EdgeUpdater 缓存即可