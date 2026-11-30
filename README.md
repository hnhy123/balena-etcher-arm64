# balenaEtcher Linux arm64

balena-io/etcher 官方从不发布 Linux arm64 包（arm64 仅 macOS）。本仓库存放自编译的 arm64 deb 供社区使用。

## 来源与修改声明（Apache-2.0 合规）

- 源码：[balena-io/etcher](https://github.com/balena-io/etcher) v2.1.9，协议 [Apache-2.0](./LICENSE)
- 本仓库的 deb 由上游源码在 aarch64 Linux (RK3588/Armbian 26.04) 上构建，**仅做了构建层面的修改，未改动任何功能代码**：
  - `forge.config.ts` 移除 MakerRpm/MakerZIP（只出 deb target）
  - `@yao-pkg/pkg-fetch` 的 expected-shas.json 补充 node-v24.22.1-linux-arm64 哈希条目（构建依赖，不影响应用）
- 使用本仓库产物请遵循 Apache-2.0 协议，上游版权归 balena 所有

## 安装

sudo apt install ./balena-etcher_2.1.9_arm64.deb

依赖常规 GTK/NSS 库，Ubuntu 22.04+ / Debian 12+ arm64 直接可用。
