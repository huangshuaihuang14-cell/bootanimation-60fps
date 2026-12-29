# Redmi Turbo 3 (peridot) 60fps 开机动画

**本项目由「shenzhi」自制** —— 包括动画帧、KSU 模块脚本和打包，全部是自己做的，不是从网上抄的。

- 分辨率 1220×2712
- 帧率 60fps
- desc.txt: `1220 2712 60`
- part0 237 帧 / part1 183 帧 / part2 171 帧 / part3 120 帧循环（锁图标加载，弹跳+旋转，一直转到桌面起来）
- 内容：REDMI 第 1 屏 → 粒子漩涡 → Xiaomi HyperOS → 锁屏壁纸 + 锁图标加载动画

## 两种用法

### 一、直接用我们的 KSU 模块（推荐）

下载 `whale_bootanim-module.zip`，在 KernelSU / SukiSU / APatch 管理器里刷入，重启即可。

模块自带：

- `module.prop` — 模块信息
- `post-fs-data.sh` — 开机时用 NoMount 规则把 `/product/media/bootanimation.zip` 指向模块里的 zip
- `uninstall.sh` — 卸载时删掉这条 NoMount 规则

不修改系统分区，卸载即还原。

### 二、如果你不用我们的模块

把 `bootanimation.zip` 放到**你自己模块的目录**里（例如 `/data/adb/modules/<你的模块>/bootanimation.zip`），然后在你的 `post-fs-data.sh` 里加一条 NoMount 规则：

```sh
#!/system/bin/sh
MODDIR=${0%/*}
ZIP="$MODDIR/bootanimation.zip"
NM=/data/adb/modules/nomount/bin/nm
[ -f "$ZIP" ] && [ -x "$NM" ] || exit 0
if ! "$NM" rule list | grep -q "bootanimation.zip -> $ZIP"; then
    "$NM" rule add /product/media/bootanimation.zip "$ZIP" 2>/dev/null
fi
```

然后重启生效。

> 注意：`/system/media` 是 `/product/media` 的软链接，两条路径是同一个 inode，**只需要一条 NoMount 规则**，不用写两条。
>
> 另外源文件在 `/data` 下默认 SELinux 上下文是 `adb_data_file`，`bootanim` 域读不了（会 avc denied read、黑屏没动画）。所以刷入后要手动执行一次：
>
> ```sh
> chcon u:object_r:system_file:s0 /data/adb/modules/<你的模块>/bootanimation.zip
> chmod 644 /data/adb/modules/<你的模块>/bootanimation.zip
> ```
>
> 或者在我们的模块里由 `post-fs-data.sh` 之外的步骤处理（本模块已处理好，不用你操心）。

## 文件说明

| 文件 | 说明 |
|---|---|
| `bootanimation.zip` | 60fps 动画包本体，1220×2712 |
| `module.prop` | KSU 模块信息 |
| `post-fs-data.sh` | 开机挂载脚本（NoMount 规则） |
| `uninstall.sh` | 卸载清理脚本 |
