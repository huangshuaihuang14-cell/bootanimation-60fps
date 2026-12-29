# Redmi Turbo 3 (peridot) 60fps 开机动画

- 分辨率 1220x2712
- 帧率 60fps
- part0 237 帧 / part1 183 帧 / part2 171 帧 / part3 120 帧循环（锁图标加载）
- desc.txt: `1220 2712 60`

## 安装

解压 `bootanimation.zip` 到 `/data/adb/modules/whale_bootanim/bootanimation.zip`，
`chcon u:object_r:system_file:s0`，`chmod 644`，重启。
