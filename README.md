# Magpie `0.1.7180-cache.3-gif.1` 补丁

本项目保存基于 `yetone/magpie` `v0.1.7180`（基底提交 `06664dc8b6651f8ec449b1d32cd2b250fd36aa30`）的四个 Git 补丁。原 `0002` 中的 Codex 隐藏审批路由（`codex-auto-review`）已由上游 `5dcd4b3a1`（`Provider.servesUnlisted`）原生合入，故本版 `0002` 仅保留上游尚未合入的 Claude 原生续接边界与调用索引部分。

| 补丁 | 原提交 | 内容 |
| --- | --- | --- |
| `0001-cache-stability.patch` | `968804fe1` | 移植缓存稳定性补丁（含 `CLAUDE_CODE_MAX_OUTPUT_TOKENS` 动态上限与 `tap.js` 拦截） |
| `0002-native-resume.patch` | `5876f8178` | 保留 Claude 原生续接边界和调用索引 |
| `0003-restart-retry-resume.patch` | `69ded05e3` | 保留重启后 Claude 重试的续接边界 |
| `0004-image-gif-params.patch` | `a0c82cec8` | 在网关与 `magpie-image` MCP（HTTP/stdio）透传 GPT Image 2.6 的 `output_format`、`frame_count`、`frame_duration_ms` |

## 应用与验证

在上游的干净检出中按文件名前缀的顺序应用补丁。下面的命令从本项目目录运行。

```sh
patch_dir="$PWD/patches"
git clone https://github.com/yetone/magpie.git ../magpie-7180-source
git -C ../magpie-7180-source switch --detach 06664dc8b6651f8ec449b1d32cd2b250fd36aa30
git -C ../magpie-7180-source am "$patch_dir"/*.patch
git -C ../magpie-7180-source rev-parse 'HEAD^{tree}'
```

最后一行应输出 `7255285ee80b87f28c9fa2cce0a60f3d6dd058cb`（仅应用 `0001`–`0003` 时为 `739d878eba51a4403a4b0ffc54ae5d9a7c7f2a8a`）。`git am` 重新生成提交，提交哈希可能不同。
