# Magpie `0.1.6275-cache.3-gif.1` 补丁

本项目保存基于 `yetone/magpie` `0.1.6275`（基底提交 `331d091c528219f4093484511416185ec605a5c2`）的四个 Git 补丁。

| 补丁 | 原提交 | 内容 |
| --- | --- | --- |
| `0001-cache-stability.patch` | `968804fe1` | 移植缓存稳定性补丁 |
| `0002-native-resume-and-review-routing.patch` | `5876f8178` | 保留 Claude 原生续接边界和调用索引，恢复 Codex 隐藏审批路由 |
| `0003-restart-retry-resume.patch` | `69ded05e3` | 保留重启后 Claude 重试的续接边界 |
| `0004-image-gif-params.patch` | `a0c82cec8` | 在网关与 `magpie-image` MCP（HTTP/stdio）透传 GPT Image 2.6 的 `output_format`、`frame_count`、`frame_duration_ms` |

## 应用与验证

在上游的干净检出中按文件名前缀的顺序应用补丁。下面的命令从本项目目录运行。

```sh
patch_dir="$PWD/patches"
git clone https://github.com/yetone/magpie.git ../magpie-6275-source
git -C ../magpie-6275-source switch --detach 331d091c528219f4093484511416185ec605a5c2
git -C ../magpie-6275-source am "$patch_dir"/*.patch
git -C ../magpie-6275-source rev-parse 'HEAD^{tree}'
```

最后一行应输出 `775539fcd25197880bd17c91de386e01fd04b4fd`（仅应用 `0001`–`0003` 时为 `0962a18f8371ed0dea95713857e0ec98bcf9593f`）。`git am` 重新生成提交，提交哈希可能不同。
