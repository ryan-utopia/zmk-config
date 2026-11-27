# Caldera ZMK 配置

用于 nice!nano v2 的 Caldera 分体键盘，左右各 30 键，共 60 键。ZMK manifest 和 GitHub Actions 均保持固定在 `v0.3`；此处使用该版本的 `nice_nano_v2` 板名。

## 固件构建与刷写

推送到 GitHub 后，或在 Actions 中手动运行 **Build ZMK firmware**，下载构建产物 `firmware.zip`。流程会将三个构建结果合并为一个下载项，解压后应包含：

| 文件 | 用途 |
| --- | --- |
| `caldera_left-nice_nano_v2-zmk.uf2` | 左手，蓝牙主机（central），连接电脑 |
| `caldera_right-nice_nano_v2-zmk.uf2` | 右手，连接左手（peripheral） |
| `settings_reset-nice_nano_v2-zmk.uf2` | 清除控制器中保存的设置和配对信息 |

将各控制器进入 UF2 bootloader 模式后，把对应左右手文件复制到其磁盘。正常更新直接刷左右手固件。

如需清除旧配对：分别给两侧刷 `settings_reset`，让其启动完成清除，然后分别刷回对应左右手固件；电脑端忘记旧的 Caldera 配对后重新连接。`settings_reset` 不是日常使用固件，会清除保存的设置。

## 已迁移设置

- `boards/shields/caldera/`：Caldera 硬件定义，通过根目录的 `zephyr/module.yml` 加载。左手为 central，右手为 peripheral；使用 `col2row` 二极管方向和可唤醒扫描。
- 行引脚按顺序为 Pro Micro `21, 20, 19, 18, 15`；左手列为 `3, 4, 5, 6, 7, 2`，右手列为 `2, 7, 6, 5, 4, 3`，右手逻辑列偏移为 6。
- `config/caldera.conf`：保留休眠、+8 dBm 蓝牙发射功率、设备名 `Caldera` 和 basic consumer HID report。旧版公共、左右手三个 `.conf` 内容完全相同，合并于此，供左右手共用。
- `config/caldera.keymap`：保留旧版默认层和 Lower 层。按住底行右手第二键进入 Lower：数字行 `1–5` 选择蓝牙槽位，退格位置清除当前槽位配对；括号和方括号等键位沿用旧版。
- `config/caldera.json`：保留 Keymap Editor 布局元数据。

迁移时修正了旧版的三处不一致：矩阵声明为 5 行，但 map 多出不存在的第 6 行；Lower 层只有 48 个 binding，现补齐底行 12 个透明键；编辑器 JSON 的右手列索引从 `7–12` 修正为矩阵实际使用的 `6–11`。默认层 60 个键位不变。

已移除 Corne 模板键位与配置。旧仓库保持不变。硬件和键位来源为旧 `caldera-keyboard/zmk-config-caldera`，保留其 MIT 许可证。

## 本地构建

准备完整的 ZMK v0.3 / Zephyr 工具链与 west 依赖后，在 west 工作区执行（将路径替换为本仓库绝对路径）：

```sh
west build -p always -s zmk/app -d build/caldera_left -b nice_nano_v2 -- -DSHIELD=caldera_left -DZMK_CONFIG=/path/to/zmk-config/config -DZMK_EXTRA_MODULES=/path/to/zmk-config
west build -p always -s zmk/app -d build/caldera_right -b nice_nano_v2 -- -DSHIELD=caldera_right -DZMK_CONFIG=/path/to/zmk-config/config -DZMK_EXTRA_MODULES=/path/to/zmk-config
west build -p always -s zmk/app -d build/settings_reset -b nice_nano_v2 -- -DSHIELD=settings_reset -DZMK_CONFIG=/path/to/zmk-config/config -DZMK_EXTRA_MODULES=/path/to/zmk-config
```

自定义 shield 位于仓库根目录的 `boards/`，所以本地构建需要 `ZMK_EXTRA_MODULES`。GitHub Actions v0.3 的复用工作流会检测 `zephyr/module.yml` 并自动添加该参数。

## 本次验证范围

已通过 YAML 解析、构建矩阵检查、两层各 60 键及 JSON/矩阵坐标一致性检查，并使用本机已有的 ZMK v0.3 源码运行 CMake 配置发现检查，确认三个 shield 可发现、左右手加载正确键位和公共配置、reset 不加载 Caldera 公共配置。

当前本机 west 工作区缺少 Zephyr 依赖，`west build` 扩展不可用，因此尚未完成固件编译或硬件测试；最终 `.uf2` 需由 GitHub Actions 或完整的本地工具链生成并验证。

模块目录采用 ZMK 官方的 [Zephyr module 结构](https://v0-3-branch.zmk.dev/docs/development/module-creation)。
