# E6 工作人员工作台首页

## 页面与参照

| 页面或状态 | 参考 | 模拟器截图 |
| --- | --- | --- |
| 工作台首屏、常用工作 | [我的华为·服务与报修入口](../../../reference/my-huawei/service-my-products-repair-entry.jpg)、[E5 改动前](../../frontend-polish-20261110/E5-staff-repair/workbench-before.jpeg) | [首屏](staff-top.jpeg) |
| 工作摘要、近期备案 | 同上；按电脑医院员工业务调整内容 | [中段](staff-middle.jpeg)、[下段](staff-bottom.jpeg) |
| 工作摘要请求失败 | 同上；工作台内就地反馈 | [错误与重试](summary-error.jpeg) |
| 工作摘要重试恢复 | 同上 | [恢复后](summary-recovered.jpeg) |
| 本人维修备案入口 | [我的华为·服务与报修入口](../../../reference/my-huawei/service-my-products-repair-entry.jpg) | [本人备案列表](record-entry.jpeg) |
| 管理员工作台 | 同上；按管理员权限扩展入口 | [调整前](admin-before.jpeg)、[调整后](admin-final.jpeg) |
| 游客服务页 | [我的华为·服务与报修入口](../../../reference/my-huawei/service-my-products-repair-entry.jpg) | [游客页](service-guest.jpeg) |
| 维修指南错误页 | [我的华为·服务与诊断](../../../reference/my-huawei/service-diagnostics-help.jpg) | [错误页](guide-error.jpeg) |

首屏保留电脑医院自身的报修、备案、活动和知识语义。常用工作采用双列卡片，摘要改为本人备案状态、维修贡献和近期备案三段；知识入口收在后段，避免首屏出现过长说明。

## 改动

- `ServicePage.ets`：工作人员常用工作前置。普通工作人员的“本人维修备案”直达本人列表，可继续新建草稿；入口仍按服务端返回的权限生成。管理员的六个入口组成三行，典型案例库可直达；普通工作人员仍可从知识与帮助区进入案例库。
- `WorkbenchSummary.ets`：读取 `/api/v1/member/dashboard`，展示真实队列、维修贡献和近期备案。统计按双列排列，学期数据未配置时显示“待配置”。刷新先清空旧摘要并显示加载态。当前请求结束后合并补拉一次，迟到响应不覆盖新请求。连接类错误复用项目统一分类，在摘要区显示重试。无成员档案的管理员显示对应说明。
- 游客服务入口及客户原有流程保持可用。

## 审查补改验证

在 Pura 90 模拟器（1320 × 2856）以课设员工账号 `100002` 进入「工作台 → 我的维修工作」。前后使用同一个本机课设 API 与独立实验库，实际摘要为草稿 0、审核中 0、已退回 0。补改前源码为 `dedce7b`（原 PR head 已同步 `main 6d10d5c`），刷新态补改版为 `3c5ca58`。最新构建源码为 `554ebdc`，包含 `main 95a23e5`。

| 状态 | 补改前 | 补改后 |
| --- | --- | --- |
| 摘要已加载 | [原文字色](review-before.jpeg) | [增强文字对比度，最新集成包](review-after.jpeg) |
| 点击刷新，请求进行中 | [清空后的加载态](review-loading-before.jpeg) | [清空后的加载态](review-loading-after.jpeg) |

副标题及空态在白底上的对比度为 5.54:1，指标和队列标签在浅色卡片上为 5.94:1。刷新请求延迟时连续两次打开本人备案并返回，释放响应前只有一个摘要请求。释放后只补拉一次，页面恢复真实摘要。断开摘要请求后出现“工作摘要加载失败，请检查连接”，恢复连接并点击“重试”后摘要恢复。9 项相关回归通过，覆盖合并刷新和组件销毁后的迟到响应。

使用 DevEco SDK 6.1.1（API 24）、Hvigor 6.24.3 先执行 `clean`，再执行 `assembleHap --mode module -p product=default -p buildMode=debug --no-daemon`。源码、实际命令、构建输出和 HAP SHA-256 见[刷新态验证构建](build.log)与[最新主干集成构建](build-integrated.log)。两份 unsigned HAP 均通过 `hdc install -r` 安装并启动 EntryAbility。最新包打开本人维修备案，可见“新建备案”，返回后恢复真实摘要。设备序列号与两份产物的 SHA-256 见[模拟器记录](emulator.log)。

## 首轮验证

环境：Pura 90 模拟器，1320 × 2856；本机课设后端 `http://127.0.0.1:13080`，独立实验库 `pchospital_exp_forum_ui_20261103`；员工账号 `100002`、管理员账号 `100003`。基线已合入 `main 9d75b04`。本模块没有修改后端或数据库结构。

| 操作 | 结果 |
| --- | --- |
| HAP `assembleHap`、安装与启动 | 构建成功，模拟器安装并启动 |
| 员工工作台首屏与滚动 | 四个常用工作卡片为双列；下滚可见本人备案状态、维修贡献、近期备案及知识入口；[首屏](staff-top.jpeg)、[中段](staff-middle.jpeg)、[下段](staff-bottom.jpeg) |
| 真实工作摘要 | `/api/v1/member/dashboard` 显示草稿 0、审核中 2、已退回 0；累计已审核和本月已审核为 0，本学期显示“待配置”；近期有 2 条审核中备案 |
| 备案入口与返回 | “本人维修备案”进入本人备案列表，看到 2 条记录和“新建备案”；“已审核备案库”进入空态“当前范围暂无维修备案”；近期备案可打开真实详情，返回工作台 |
| 报修与案例入口 | “报修工作台”进入真实待处理报修列表；典型案例入口进入案例库；均可返回工作台 |
| 摘要刷新、失败与恢复 | 服务可用时刷新实际统计；停止本机后端后摘要显示“工作摘要加载失败，请检查连接”和“重试”，见[错误截图](summary-error.jpeg)；重新启动后端并点击“重试”，恢复 0/2/0 及原有入口，见[恢复截图](summary-recovered.jpeg) |
| 游客服务与维修指南 | 游客四个服务卡片保持原顺序；指南请求失败时显示页内错误及重试，左上返回服务页；[游客页](service-guest.jpeg)、[指南错误页](guide-error.jpeg) |
| 管理员权限组合 | `100003` 显示备案审核、成员活动、案例库和管理入口；案例库为空态“暂无案例”，管理入口进入活动管理。该账号无成员档案时工作摘要显示“当前账号没有成员档案，维修摘要不可用”；[前后对照](admin-final.jpeg) |

## 本轮未覆盖状态

- dashboard 分区降级。
- 实体手机安装和手势检查。
