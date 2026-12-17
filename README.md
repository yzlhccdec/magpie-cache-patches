# Magpie `0.1.6275-cache.3` 补丁

本项目保存 `feature/cache-port-6275` 的三个 Git 补丁。上游仓库为 `yetone/magpie`，基底提交是 `331d091c528219f4093484511416185ec605a5c2`。

| 补丁 | 原提交 | 内容 |
| --- | --- | --- |
| `0001-cache-stability.patch` | `968804fe1` | 移植缓存稳定性补丁 |
| `0002-native-resume-and-review-routing.patch` | `5876f8178` | 保留 Claude 原生续接边界和调用索引，恢复 Codex 隐藏审批路由 |
| `0003-restart-retry-resume.patch` | `69ded05e3` | 保留重启后 Claude 重试的续接边界 |

## 应用与验证

在上游的干净检出中按文件名前缀的顺序应用补丁。下面的命令从本项目目录运行。

```sh
patch_dir="$PWD/patches"
git clone https://github.com/yetone/magpie.git ../magpie-6275-source
git -C ../magpie-6275-source switch --detach 331d091c528219f4093484511416185ec605a5c2
git -C ../magpie-6275-source am "$patch_dir"/*.patch
git -C ../magpie-6275-source rev-parse 'HEAD^{tree}'
```

最后一行应输出 `0962a18f8371ed0dea95713857e0ec98bcf9593f`，与原分支头提交 `69ded05e3b3b33ed9fed1a92eb48a2cbd285ff2b` 的源码树一致。`git am` 重新生成提交，提交哈希可能不同。
