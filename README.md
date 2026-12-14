<p align="center">
  <img src="app/entry/src/main/resources/base/media/startIcon.png" width="144" height="144" alt="鸿蒙电脑医院应用图标" />
</p>

<h1 align="center">鸿蒙电脑医院 · 校园电脑服务平台</h1>

<p align="center">把电脑报修、设备管理、二手选购与校园交流装进一个 HarmonyOS 应用</p>

<p align="center"><strong>简体中文</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/HarmonyOS-6.1.1%20%2F%20API%2024-0A59F7" alt="HarmonyOS 6.1.1 / API 24" />
  <img src="https://img.shields.io/badge/UI-ArkTS%20%2F%20ArkUI-007DFF" alt="ArkTS / ArkUI" />
  <img src="https://img.shields.io/badge/Backend-Next.js%20%2B%20MySQL-222222" alt="Next.js 与 MySQL 后端" />
</p>

<p align="center">
  <a href="#主要功能">主要功能</a> ·
  <a href="#界面预览">界面预览</a> ·
  <a href="#第一次使用">第一次使用</a> ·
  <a href="#常见问题">常见问题</a> ·
  <a href="#文档导航">文档导航</a>
</p>

鸿蒙电脑医院是一个四人合作的 HarmonyOS 原生课程项目，以“我的华为”为界面参考，围绕校园电脑服务串起报修、维修处理、知识查询、设备权益、选购和社区交流。客户可以提交报修、查看进度、购买二手商品和维修耗材；工作人员通过工作台处理报修、填写维修备案和管理活动现场。

客户端使用 ArkTS / ArkUI，后端使用 Next.js、Prisma 和 MySQL，前后端放在同一仓库。开发与课程演示使用本机后端和独立课设数据库。

代码仓库：[GitHub](https://github.com/Xiaoyuan-114/zafu-pchospital-harmonyos) · [Gitee](https://gitee.com/Xiaoyuan-114/zafu-pchospital-harmonyos)

## 主要功能

| 功能 | 能做什么 |
| --- | --- |
| 电脑报修 | 填写设备、故障描述与联系方式，提交报修后查看本人报修单和进度时间线。工作人员可受理、推进、完成或取消报修。 |
| 维修工作台 | 查看待处理队列，填写维修备案、上传照片并提交审核；管理员按权限审核备案，工作人员处理活动现场的签到与接待。 |
| 知识与 AI 问诊 | 浏览维修指南和典型案例，按关键词搜索；配置模型后可进行带来源引用的问答，打开引用查看依据。已审核备案标记为典型后，可自动整理并回流案例库。 |
| 我的设备与权益 | 绑定和编辑自己的电脑，查看关联报修及保修、延保等服务权益。权益由工作人员登记，客户查看权益内容与有效状态。 |
| 检测与帮助 | 按故障分类回答症状问题，获取排查结果，并将相关设备带入报修流程。 |
| 整机、配件、外设与耗材选购 | 浏览商品、查看图片和库存、发布整机/配件/外设二手商品、下单及管理买卖双方订单。交易采用线下付款取货，App 记录库存、取消和交付完成状态。 |
| 活动与论坛 | 浏览维修活动并报名，发布图文帖子、发表评论、关注作者和加入圈子；关注频道汇总关注作者与已加入圈子的内容。 |
| 打卡与积分 | 每日打卡、查看连续打卡状态和积分流水；维修活动的现场签到与每日打卡分别记录。 |
| 我的与账号 | 游客先浏览，报修、交易和社区写操作按需登录；提供客户注册、工作人员邀请码注册、个人资料、收藏、消息、报名与订单入口。 |

<a id="页面映射与参考图"></a>

客户底栏为 **首页｜活动｜服务｜选购｜我的**；工作人员底栏为 **首页｜活动｜工作台｜选购｜我的**，业务操作按账号权限显示。

## 界面预览

以下图片来自仓库归档的模拟器操作记录，点击可查看原图。

<table>
  <tr>
    <th>首页</th>
    <th>服务与设备</th>
    <th>商品选购</th>
    <th>我的</th>
  </tr>
  <tr>
    <td><a href="docs/verification/issue-85-app/home-customer.jpeg"><img src="docs/verification/issue-85-app/home-customer.jpeg" width="180" alt="客户首页与快捷服务" /></a></td>
    <td><a href="docs/verification/issue-102/01-service-page.jpeg"><img src="docs/verification/issue-102/01-service-page.jpeg" width="180" alt="服务页与设备权益入口" /></a></td>
    <td><a href="docs/verification/issue-85-app/shopping-list.jpeg"><img src="docs/verification/issue-85-app/shopping-list.jpeg" width="180" alt="选购商品列表" /></a></td>
    <td><a href="docs/verification/frontend-polish-profile/customer.jpeg"><img src="docs/verification/frontend-polish-profile/customer.jpeg" width="180" alt="客户账号卡与个人服务" /></a></td>
  </tr>
</table>

社区页面与操作记录见 [关注、圈子和积分](docs/verification/issue-103.md)，界面参考见 [“我的华为”参考图索引](docs/reference/my-huawei/README.md)。

## 运行环境

| 项目 | 要求 |
| --- | --- |
| 客户端 | DevEco Studio，HarmonyOS 6.1.1 / API 24 SDK，HarmonyOS 模拟器或已配置签名的设备 |
| 后端 | Node.js 24、Corepack、本机 MySQL |
| 数据库 | 独立的课设开发库与测试库，由后端通过 Prisma 访问 |
| AI 问诊 | 按需配置模型服务及知识索引，见 [知识问答配置](backend/docs/knowledge-ai.md) |

项目从源码构建运行，DevEco Studio 打开 `app/`。工程放在英文路径下，避免 Hvigor 的中文父目录限制。

## 第一次使用

### 1. 获取源码

```powershell
git clone https://github.com/Xiaoyuan-114/zafu-pchospital-harmonyos.git E:/codes/pchospital-harmonyos
cd E:/codes/pchospital-harmonyos
```

也可以从 [Gitee](https://gitee.com/Xiaoyuan-114/zafu-pchospital-harmonyos) 克隆同一项目。

### 2. 启动本机后端

先启动本机 MySQL，然后在 `backend/` 执行：

```powershell
cd backend
corepack pnpm install --frozen-lockfile
corepack pnpm setup:local
corepack pnpm accounts:prepare
corepack pnpm knowledge:index
corepack pnpm dev --port 13080
```

`setup:local` 交互配置独立课设数据库并生成 `backend/.env`；已有 `.env` 时保留连接与密钥，应用迁移和基础数据。`accounts:prepare` 准备本地演示账号，`knowledge:index` 生成知识索引；未配置向量服务时使用关键词检索。

打开 `http://localhost:13080/api/v1/health`，成功响应应包含 `success: true` 和 `database: reachable`。完整配置见 [后端快速开始](backend/README.md) 和 [本地开发说明](backend/docs/local-development.md)。

### 3. 构建并运行 App

用 DevEco Studio 打开 `app/`，安装工程依赖，选择模拟器并运行 `entry`。命令行构建可在 `app/` 下执行：

```powershell
$devEco = 'D:/DevEco Studio'
$env:DEVECO_SDK_HOME = "$devEco/sdk"
$env:Path = "$devEco/tools/node;$env:Path"
& "$devEco/tools/node/node.exe" "$devEco/tools/ohpm/bin/pm-cli.js" install
& "$devEco/tools/hvigor/bin/hvigorw.bat" --mode module -p product=default assembleHap
```

将 `$devEco` 改为本机安装路径。HAP 产物、模拟器连接与安装命令见 [构建与安装记录](docs/verification/frontend-polish-profile/README.md#构建与安装)。

### 4. 连接服务并登录

App 默认 API 为 `http://10.0.2.2:13080`，供模拟器访问电脑本机后端。在登录页「连接设置」可修改地址；实体手机填写电脑局域网 IP 和端口，例如 `http://192.168.1.20:13080`，并与电脑连接同一网络。

本地账号由 `accounts:prepare` 准备：

| 身份 | 账号 | 密码 |
| --- | --- | --- |
| 客户 | `100001` | `customer123` |
| 工作人员 | `100002` | `staff123` |
| 管理员 | `100003` | `admin123` |

也可以先以游客身份浏览，再从「我的」注册客户账号。工作人员注册使用邀请码。

### 5. 体验常用流程

- **报修**：从「服务」进入报修，填写并提交，在「我的报修」查看进度；工作人员从工作台受理和处理。
- **设备**：进入设备与权益，绑定电脑、查看权益，再选择关联设备提交报修。
- **选购**：浏览商品并下单，从购物订单查看状态；卖家在卖家订单中确认交付完成。本机可在 `backend/` 执行 `node tools/shopping-demo.mjs` 创建整机、配件、外设和耗材四类课设样本及示意图片；重复执行会复用已有样本。
- **社区**：进入活动页浏览帖子、关注作者、加入圈子，或从每日打卡入口查看打卡和积分。

## 数据与服务

- 报修、设备、订单、帖子、活动和积分等业务数据保存在所连接后端的课设数据库中，App 通过 API 读写。
- 数据库连接、模型密钥和上传文件由后端管理，配置放在 `backend/.env`；客户端只保存连接设置和登录会话等本机状态。
- 知识问答与典型案例整理在后端调用所配置的模型服务，配置项与请求流程见 [知识问答说明](backend/docs/knowledge-ai.md) 和 [典型案例说明](backend/docs/knowledge-cases-api.md)。

## 常见问题

**App 提示后端不可达。** 先确认 MySQL 与后端已启动，再检查健康接口和 App 的服务器地址。模拟器使用 `10.0.2.2` 访问电脑；手机使用电脑局域网 IP，并允许应用端口通过本机防火墙。

**登录提示账号不存在。** 在当前连接的后端执行 `corepack pnpm accounts:prepare`，或注册客户账号。不同课设数据库分别保存账号和业务数据。

**AI 问诊提示未配置模型，或搜索没有结果。** 按 [知识问答配置](backend/docs/knowledge-ai.md) 设置模型服务，并运行 `corepack pnpm knowledge:index` 生成索引。

**为什么设备没有保修权益？** 设备绑定用于记录自己的电脑，保修权益由工作人员另行登记；客户在设备详情中查看已登记内容。

**下单后在哪里付款？** 当前采用线下付款取货，与卖家完成交付后由卖家更新订单。App 内没有线上支付和配送入口。

**从“我的”进入客户维修记录时显示未接入。** 当前客户报修通过「我的报修」查询；工作人员维修备案保留在工作台中。

**构建提示 `Invalid project path`，或 OHPM 在 Windows 上反复调用。** 将工程移至英文路径；安装依赖时使用上面的 DevEco Node.js 与 `pm-cli.js` 命令。

## 参与贡献

从 [已有 Issues](https://github.com/Xiaoyuan-114/zafu-pchospital-harmonyos/issues) 选择范围明确的任务，由团队自行认领；一个模块可以分多个 PR 交付。

### 当前模块任务

| 当前任务 | 进度与入口 |
| --- | --- |
| [#101 商城页面还原与交互打磨](https://github.com/Xiaoyuan-114/zafu-pchospital-harmonyos/issues/101) | 基础交易已合入，页面与交互打磨见 [PR #107](https://github.com/Xiaoyuan-114/zafu-pchospital-harmonyos/pull/107) |
| [#102 设备、权益与检测](https://github.com/Xiaoyuan-114/zafu-pchospital-harmonyos/issues/102) | 已关闭，接口与页面记录见 [验证说明](docs/verification/issue-102.md) |
| [#103 关注、圈子、积分与打卡](https://github.com/Xiaoyuan-114/zafu-pchospital-harmonyos/issues/103) | API 和原生页面已合入，继续按 Issue 收尾；见 [页面记录](docs/verification/issue-103.md) 与 [后端补改](docs/verification/pr-109/README.md) |
| [#42 统一还原、联调与课程演示](https://github.com/Xiaoyuan-114/zafu-pchospital-harmonyos/issues/42) | 汇总页面对照、跨模块操作和课程汇报，见 [任务书](docs/tasks/current-goals/04-polish-demo.md) |

修改通过功能分支和 PR，以普通 Merge 合入 `main`。按变更检查相关链接、构建或业务链路，合入前通过 `backend-check`；具体协作约定见 [AGENTS.md](AGENTS.md)。反馈问题时附上复现步骤、预期结果、实际表现，以及相关截图或日志。

## 文档导航

| 想了解什么 | 从这里开始 |
| --- | --- |
| 课程目标与立项材料 | [立项参考 PPT](docs/参考PPT.pptx)、[需求与历史方案](docs/current-goals.md) |
| 页面映射与视觉参考 | [“我的华为”参考图](docs/reference/my-huawei/README.md) |
| 后端启动、数据库与账号 | [后端 README](backend/README.md)、[本地开发](backend/docs/local-development.md) |
| 登录、会话与维修流程 | [原生鉴权](backend/docs/native-client-api.md)、[维修接口](backend/docs/native-repairs-api.md) |
| 商品交易与社区 | [选购流程](docs/verification/issue-84.md)、[论坛接口](backend/docs/forum-api.md)、[关注、圈子与积分](backend/docs/community-forum-api.md) |
| 设备权益与活动现场 | [设备与检测](backend/docs/devices-benefits-api.md)、[活动接口](backend/docs/native-activities-api.md) |
| 知识查询与模型配置 | [知识浏览](backend/docs/knowledge-browse-api.md)、[知识问答](backend/docs/knowledge-ai.md)、[典型案例](backend/docs/knowledge-cases-api.md) |
| 操作截图与验证记录 | [验证记录目录](docs/verification/) |
| 编码、检查与 PR 约定 | [AGENTS.md](AGENTS.md) |

## 仓库结构

```text
app/                         HarmonyOS 原生 App，DevEco Studio 打开此目录
  entry/src/main/ets/core/    会话、网络、导航与公共 UI
  entry/src/main/ets/features/  报修、知识、设备、选购、社区等业务页面
backend/                     Next.js API、Prisma/MySQL、迁移与测试
  docs/                      接口契约与后端开发说明
docs/                        课程材料、功能方案、界面参考与操作记录
AGENTS.md                    团队协作与工程约定
```
