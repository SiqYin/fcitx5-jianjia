<div align="center">
    <img width="200" height="200" alt="蒹葭西安话输入法" src="brand/readme-hero.png">
    <h1>蒹葭西安话输入法 Jianjia Xi'an Keyboard</h1>
    <p><b>把 Rime 输入引擎与西安话两套方言方案打进一个 APK，装完即用。</b></p>
</div>

**蒹葭西安话输入法**（Jianjia Xi'an Keyboard）是从原小鸢输入法中独立出来的西安话专用安卓发行版，基于 [fcitx5-android](https://github.com/fcitx5-android/fcitx5-android)（小企鹅输入法）：把 Rime 输入引擎与西安话两套方案直接打进**一个 APK**，词库在构建机上预编译好随包分发，安装激活后**开箱即用**——不再需要装插件 APK，也不再需要手动「部署」。

> 吴语方案见 [小鸢吴语输入法Android版（SiqYin/fcitx5-iris）](https://github.com/SiqYin/fcitx5-iris) 与 [小鸢吴语输入法Apple版（SiqYin/hamster-iris）](https://github.com/SiqYin/hamster-iris)。

## 内置方案

| 方案 | schema | 说明 |
|---|---|---|
| 西安话·南郊音 | `nanjiao` | **默认方案**，反引号 `` ` `` 普通话拼音反查、全量搜狗词表 |
| 西安话·城区音 | `chengqyu` | 与南郊音并行，城区音体系，反引号 `` ` `` 普通话拼音反查、全量搜狗词表 |

输入法只有两个：**Rime（中州韵）** 与 **English**，其中 Rime 是默认输入法。方案菜单在键盘上按 `Ctrl+`` 或 F4 切换。

方案来源：

- 西安话两方案：[SiqYin/android-xinganhua](https://github.com/SiqYin/android-xinganhua)（城区/南郊两套，词音数据源自 osfans/MCPDict 及逐字人工裁定）
- 引擎与界面：上游 [fcitx5-android](https://github.com/fcitx5-android/fcitx5-android) 及 librime 全家

## 下载

见 [Releases](https://github.com/SiqYin/fcitx5-jianjia/releases)（版本号自 `1.0.5` 起）。每个 Release 提供 **4 个 APK**，对应 4 个 ABI，一般手机选 **arm64-v8a**。

安装后打开应用，按引导在系统设置中启用「蒹葭西安话输入法」并切换为默认输入法，即可直接打字。

## 更新提醒

调出键盘时会在后台查一次新版：有更新就弹一条**系统通知**，点通知里的「更新」前往下载页。同一版本只提醒一次——无论点了更新、划掉了通知、还是没理会，只要版本没再升高就不会重复打扰。

## 与旧直装包的关系

本仓库整合了 [SiqYin/android-xinganhua](https://github.com/SiqYin/android-xinganhua)（西安话）的两个方案。包名独立（`io.github.siqyin.jianjia`），可与旧包并存安装。

## 开箱即用的原理

- 构建时（CI）在 Ubuntu 上用与安卓包**同版本的 librime**（1.16.1，取自 `lib/fcitx5/src/main/cpp/prebuilt` 子模块）编译 `rime_deployer`，把 2 个西安话方案与全量搜狗词表编译成 `table/prism/reverse` 产物，连同 `buildinfo.txt` 版本戳打进 APK 的 `assets/usr/share/rime-data/build/`；
- 应用首次启动时（`Fcitx.prepareRimePrebuiltDeployment` / `RimePreset`）对比 `.jianjia_buildinfo` 并预写 `user.yaml`（`var/last_build_time` 与 `var/previously_selected_schema: nanjiao`），实现**开箱秒级可用**。

## 构建

```bash
git clone --recurse-submodules https://github.com/SiqYin/fcitx5-jianjia.git
cd fcitx5-jianjia
./gradlew :app:assembleRelease
```

## 许可证

遵循上游 `fcitx5-android` 与 `fcitx5-rime` 的 LGPL-2.1-or-later 许可协议。
