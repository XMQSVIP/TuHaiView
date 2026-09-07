# 图海速览 20260907 发布验证

本版包含 [去重状态文字修复](DEDUP-STATUS.md) 和 [后台状态排查修复](STATUS-AUDIT.md)，程序版本为 20260907，Windows 文件版本为 2026.9.7.0。之前报告中的 20260906 产物及哈希保留为发布前历史证据。

## 验证

- 格式检查、全目标编译检查通过。
- 发布前首次 Release 常规测试 55 通过、1 失败、8 默认忽略：`thumbnail_cache::tests::owner_migrates_legacy_and_clear_rejects_late_old_writes` 在 `src/thumbnail_cache.rs:478` 的 10 秒等待处超时，错误为 `cache owner did not complete work`。未放宽断言或改动缓存实现；单独复跑 0.12 秒通过，随后完整串行复跑 56 通过、0 失败、8 默认忽略。未确定首次超时原因，不声称已修复该偶发问题。
- [完整测试重跑输出](release-tests.txt)。
- [最终版本 DX12 全应用回归](release-ui-tests.txt) 通过：去重开关、快速连续切换、临时图片删除后剩 0/1 张、目录错误退出等待、空目录扫描错误、菜单切换、选择、扫描顺序、搜索和预览。
- [最终版本缓存清理回归](release-clear-tests.txt) 在隔离目录通过，涵盖无目录、已打开目录、重复清理及旧排序竞争。
- 50k 搜索应用 P95：大量匹配 190.63 ms、少量 170.30 ms、零匹配 182.53 ms，含 150 ms 防抖与测试帧泵。离屏 UI 回归与这些数值不代表原生屏幕呈现延迟；完整呈现与长期内存验收仍未完成。

## 发布范围

更新通过 `main` 提交并推送，以 `v20260907` 标记；发布 Windows 10/11 x64 便携 ZIP 和独立 SHA256SUMS.txt。ZIP 只包含 TuHaiView.exe 与仓库 MIT LICENSE，排除缓存、数据库、图片和测试工具。保留上一版 Release。

## 产物核验

`cargo build --release --locked` 通过；PE 字符串版本为 20260907 / 2026.9.7.0。解压读取 ZIP 中全部条目并核对与原始文件的 SHA-256 一致。

| 文件 | 字节数 | SHA-256 |
| --- | ---: | --- |
| TuHaiView.exe | 17,547,264 | `7037BB0EC5AA7029ED97162343A8F9476D368405D7B628EDF6D187BD03838202` |
| TuHaiView-20260907-win-x64.zip | 7,546,662 | `683A4550DD9092B96C6D148737CD81FCA87533AA51F42C0A1B07DF7CE721B867` |

本地包目录：`G:\tuhai-perf-build\publish-20260907-9d527d1c12434a77bf51ca81e2ca9a6f`。程序与包未提交到源码仓库。
