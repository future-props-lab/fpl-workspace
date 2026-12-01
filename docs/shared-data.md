# 正式桌面与热开发的数据

正式桌面和源码热开发共同使用 `~/Library/Application Support/FPL/`，按稳定应用 ID 分开保存业务数据：

| 工坊 | 子目录 |
| --- | --- |
| 视觉创作 | `dsh-visual-workshop/` |
| 视频剪辑 | `dsh-video-editor/` |
| 演示 | `dsh-presentation-workshop/` |
| 思绪 | `dsh-thought-workshop/` |
| Galgame | `dsh-galgame-workshop/` |
| 录音标注 | `dsh-audio-annotation/` |

每个目录包含项目数据库、`assets/` 原件、`rendering/` 渲染数据及 `embedded-core/` 的账号、模型、集成与公共资源。业务归属不变，不把六工坊数据库合并成一个数据库。

公共桌面运行库的 `state` 入口解析路径。热开发必须找到已有正式目录及正确的内嵌身份；缺失或身份不匹配时停止，不能创建空库替代。`FPL_DESKTOP_STATE_ROOT` 仍支持明确的隔离测试目录，不用于日常复制正式数据。

## 切换运行

正常启动正式桌面或 `node scripts/dev-workshops.mjs <工坊名> --desktop` 即可切换。每个数据目录有仅所有者可读的运行控制记录，切换请求通过本机认证。正在运行的任务结束后才停止旧后端；窗口有未保存编辑时保持打开，保存后重试。Python 后端在初始化、更新身份和创建组件之前持有目录排他锁，直到退出才释放。

开发窗口缓存位于各仓库 `.runtime/hot-dev/electron/`；开发日志、Vite 和桌面外壳也在 `.runtime/hot-dev/`。这些不是业务数据源。正常使用不再创建该目录下的 `state/`。

异常退出留下的控制记录只有在对应 PID 已退出后才能回收；无法核对仍存活的实例时拒绝接管，不强制杀进程。

## 旧副本清理

`scripts/audit_shared_data_files.py` 按提供方迁移回执核对已发布原件的 SHA-256；`scripts/cleanup_shared_data.py` 默认只核验，显式 `--execute` 才删除通过核验的枚举目录。清理期间持有提供方数据锁，数据库检查通过提供方 CLI 或 Core 自有模块执行。未核实文件、缺失记录或身份异常使对应目录保留。

本机详细核验与清理回执位于工作区 `.runtime/shared-data-control/`，包括清理目录、逻辑文件大小、可用空间变化和保留原因；不提交个人数据、凭据与回执。迁移备份采用过 APFS 克隆，逻辑副本总大小不等于实际释放空间。

旧 `DSH-FPL` 是历史服务的来源。已完成桌面迁移后不得再把它作为日常业务数据源，保留的定位文件应明确标记退役，以阻止旧安装器重新建立另一套空库。

## 验证

- `node --test tests/workshops_shared_state.test.mjs tests/workshops_hot_dev.test.mjs`：路径、缺失数据、身份校验、控制鉴权及忙碌/未保存保护。
- `python3 tests/workshops_data_lock.py`：六工坊在初始化前拒绝第二个写入进程，旧定位退役后不能重新初始化。
- `node tests/shared_data_switch.mjs`：隔离数据下，真实正式桌面与源码双向切换，核对两边新增项目保留。
- `node tests/shared_data_real.mjs`：只读打开六个正式桌面及现有项目，核对实际数据路径；证据留本机私有目录。

桌面候选刷新脚本 `scripts/update_shared_data_desktops.py` 保留更新前的代码候选，仅替换本次桌面运行库及后端生命周期入口，然后重新本机签名。它不修改业务数据库，也不发布安装包。

## 本机清理结果（2026-11-27）

正式业务数据根目录为 `/Users/tonghao/Library/Application Support/FPL/`。六工坊正式版和热开发版已核对同一目录；原有项目数量分别为视觉 26、剪辑 35、演示 20、思绪 17、Galgame 1、录音标注 3。

已核验并清理 56 处业务副本，包含六工坊开发空库、仓库旧运行库、旧 DSH 工坊/Core 数据和桌面迁移快照。删除逻辑副本约 1952.68 GiB；清理期间观测到卷可用空间增加约 18.83 GiB（APFS 克隆共享空间，且可用空间也受其他进程影响）。核对已发布原件共 190830 个，SHA-256 均与提供方迁移回执一致。旧 `DSH-FPL/` 和 `FPL/desktop-recovery-20261127/` 根目录均已移除，保留 JSON 核验回执，未复制退役迁移密钥。

下面两处含独有历史内容，保留为离线恢复材料，不参与正式版或热开发版运行：

- `/Users/tonghao/Projects/fpl-workspace/.runtime/history-archive/Future-Props-Lab-local/`：约 2.6 GiB 的内容寻址压缩归档，含六个当前正式库没有的旧项目及不同历史版本；不是可丢弃的重复库。
- `/Users/tonghao/Projects/Future-Props-Lab/.runtime/independent-services/targets/assets/`：上述历史项目引用的旧素材来源。归档说明已记录既有缺失素材，本次未扩大或掩盖该历史缺口。

源码、虚拟环境、安装包、窗口缓存与隔离验收夹具属于开发/运行产物，不是另一套日常业务数据源。本次未提交或推送代码。

## 旧仓库 runtime 清理结果（2026-12-01）

用户明确确认后，清理旧 `Future-Props-Lab/.runtime/` 内 38,417 份迁移导出重复文件、450 份已归档的离线恢复快照与导出记录原文件，以及旧 Vite 缓存。重复文件与保留原件均通过原迁移清单的 SHA-256；快照和记录先压缩归档，再实际解压核对原始 SHA-256，数据库、WAL 与 SHM 一同保存。

删除逻辑副本约 253.77 GiB，另含约 103 MiB 缓存；执行期间观测卷可用空间增加约 37.75 GiB。旧运行目录剩余逻辑占用约 112 GiB，包含旧素材和模型原件、历史内容、部署代码及配置等，并非已经全部核验可删除的重复库。当前六工坊仍只使用 `~/Library/Application Support/FPL/` 这一套正式业务根目录，工作区热开发不另存日常业务库。

本次压缩归档与恢复器位于工作区 `.runtime/history-archive/Future-Props-Lab-runtime/`；逐项清单、执行回执和前后就绪检查位于 `.runtime/shared-data-control/runtime-cleanup-20261201/`。重复导出文件的恢复依赖仍保留的旧素材及模型原件，不能连同这些原件一并当作缓存删除。六工坊清理后均通过 `/ready`，防休眠服务保持运行；正式数据、素材原件、压缩归档及防休眠目录未清理。
