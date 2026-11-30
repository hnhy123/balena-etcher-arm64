# balenaEtcher Linux arm64

官方 balena-io/etcher 从不发布 Linux arm64 包（arm64 仅 macOS）。本仓库存放自编译的 arm64 deb。

## 构建
- 源码: balena-io/etcher v2.1.9（Apache-2.0），electron-forge
- 环境: aarch64 (RK3588 Armbian 26.04)、Node 24、npmmirror + ELECTRON_MIRROR
- 补丁: forge.config.ts 去掉 MakerRpm/MakerZIP（仅出 deb）
- 关键: @yao-pkg/pkg-fetch 3.6.6 的 expected-shas.json 缺 node-v24.22.1-linux-arm64 条目，pkg 侧车基座需手工下载 v24.22.1 二进制、补哈希并放入 PKG_CACHE_PATH/v3.6/fetched-v24.22.1-linuxarm64

安装: sudo apt install ./balena-etcher_2.1.9_arm64.deb
