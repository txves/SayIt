# 自用补丁

编译时先取上游 `crosswk/SayIt` 的指定标签，再按编号依次打上这里的补丁。每个文件是一个独立功能，互不依赖。

| 文件 | 作用 |
| --- | --- |
| `0001-no-auto-update.patch` | 只提示有新版本，不下载官方安装包，避免自编译版被覆盖 |
| `0002-number-conversion.patch` | 二零零五年一月一日 → 2005年1月1日；八一建军节、双十一、十四五规划等原样保留 |

两个补丁已在 `v0.3.1` 上验证。这个版本直接使用上游的本地热词功能。

- **上游出新版**：运行 `gh workflow run build-windows.yml -R txves/SayIt -f ref=v新版本号`。补丁对不上时编译会中断并指出是哪一个，不会产出漏打补丁的安装包。
- **去掉某个功能**：删掉对应的 `.patch` 文件，再编译一次。
- **添加不该转换的说法**：改 `0002` 里的 `KEEP_CHINESE` 名单，需在打好补丁的源码上修改后重新生成：

```sh
git switch -c work v0.3.1 && git am patches/*.patch   # 先从 main 复制出 patches/
# 修改并提交后：
git format-patch --no-encode-email-headers --zero-commit --no-signature --full-index -o 输出目录 v0.3.1..work
```
