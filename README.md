# AUTO-MAS Repository Manager

为 AUTO-MAS 组织新建的插件仓库设置协作选项和 PyPI 发布环境。初始化由[官方插件模板](https://github.com/AUTO-MAS-Project/AUTO-MAS-Plugin-Template)发起。管理工作流只接收仓库数字 ID，不检出插件代码，不扫描已有仓库。

## 新建插件

在组织内使用模板创建公开仓库，名称采用 `auto-mas-plugin-<类别>-<名称>`。类别为 `game`、`script`、`tool` 或 `suite`，名称使用小写字母、数字和单个连字符，例如 `auto-mas-plugin-tool-example`。

在[初始化记录](https://github.com/AUTO-MAS-Project/AUTO-MAS-Repository-Manager/actions/workflows/initialize.yml)中核对结果。管理端会核实组织 ID、模板 ID、仓库名称、公开状态和创建时间。非模板来源、已归档仓库、Fork 和创建超过 24 小时的仓库不做修改。

| 初始化内容 | 结果 |
| --- | --- |
| 协作功能 | 关闭 Issues、Wiki、Projects 和 Discussions |
| 合并方式 | 只允许 Squash，合并后自动删除来源分支 |
| Actions 变量 | 按实际数字 ID 写入 `PUBLISH_OWNER_ID` 和 `PUBLISH_REPOSITORY_ID` |
| 发布环境 | 创建缺失的 `pypi` 环境，保留已有保护规则 |
| 完成标记 | 设置回读通过后写入 `REPOSITORY_INITIALIZED=true`，重复请求保留现有设置 |
| 清理工作流 | 在新插件的默认分支提交一次删除，只移除与官方模板内容一致的 `.github/workflows/init.yml` |

模板仓库始终保留 `init.yml`。目标文件不存在时跳过，文件已改动时保留并提示维护者。创建后 24 小时内，未完成设置时可在插件默认分支手动运行 `init.yml`。已写入完成标记但清理失败时，在管理仓库重跑对应的初始化记录即可。分支保护拒绝写入时，由维护者按仓库规则提交删除。

初始化不能代替 PyPI 可信发布者配置。维护者仍需按插件仓库的发布说明，核对 PyPI 项目、发布标签保护和审批要求。

## 组织维护者配置

1. 保护本仓 `main`，限制写入者。创建 `management` Environment，部署分支规则只允许分支 `main`，不允许同名标签。工作流只在本仓默认分支运行。
2. 在组织中注册专用 GitHub App，关闭 Webhook。设置仓库需要 Administration 和 Variables 读写，删除工作流需要 Contents 和 Workflows 读写，保留默认 Metadata 读取。App 需能访问目标插件仓库。安装到全部仓库可覆盖未来新仓，也会扩大私钥权限范围。每次运行只为核实过的单个目标仓库签发短期令牌。
3. 在本仓 `management` 环境内创建变量 `APP_CLIENT_ID` 和密钥 `APP_PRIVATE_KEY`，分别填 GitHub App 的 Client ID 和完整 PEM。请勿将私钥放入组织级密钥或插件仓库。
4. 另建一份只允许访问本管理仓库的细粒度触发令牌，授予 Actions 读写和默认 Metadata 读取。将它保存为组织 Actions Secret `REPOSITORY_INIT_TOKEN`。能向获授权仓库写入工作流的人可以取得该令牌，并管理本仓 Actions，包括取消运行。按此信任范围选择仓库，不得授予代码写入或仓库管理权限。到期前轮换。

若请求失败，先确认令牌可访问本仓且未到期，再检查 `management` 环境和 App 安装范围。工作流遇到冲突变量时停止，保留已有值。修复后可重试。存量仓库由维护者手动处理。

## 许可证

[GNU Affero General Public License v3.0 或更高版本](LICENSE)（`AGPL-3.0-or-later`）。
