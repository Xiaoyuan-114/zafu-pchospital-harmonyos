# “我的”页面入口与账号卡

## 参考和截图

参考 [我的华为·我的](../../reference/my-huawei/my-account-service-record-entry.jpg) 和 [账号资料面板](../../reference/my-huawei/account-profile-sheet.jpg)。

| 页面 | 模拟器截图 |
| --- | --- |
| 工作人员首屏 | [工作台身份](staff.jpeg) |
| 工作人员资料 | [账号面板](staff-detail.jpeg) |
| 客户首屏 | [客户身份](customer.jpeg) |
| 客户入口区 | [滚动后](customer-lower.jpeg) |
| 客户资料 | [账号面板](customer-detail.jpeg)、[个人信息](customer-edit.jpeg) |

## 修改与检查

点击账号卡的头像与姓名可打开个人资料。工作人员的报修队列入口显示为「报修工作台」，入口文字支持换行。客户可在报修统计卡片点击「刷新」重新读取最近一页报修单。读取失败时，可点击错误面板中的「重试」。

在 Pura 90 模拟器（1320 × 2856）安装 HAP，使用本机课设后端和测试客户、工作人员账号：

- 两种身份均从账号卡进入个人资料；客户进入个人信息后关闭并返回“我的”。
- 客户从账号卡进入“我的报修”并返回；从入口区进入购物订单、我的帖子和站内消息，各页面显示对应标题。
- 客户首屏显示本人最近一页报修统计；入口区保留“维修记录暂未接入”的说明。
- `assembleHap` 构建成功，详见 [构建记录](build.log)。

工作人员资料截图采自入口文字宽度微调前的版本。资料保存、管理员权限组合、其余入口逐项跳转和实体手机验收待覆盖。

## 构建与安装

评审回归使用 DevEco Studio 6.1.1.290、
HarmonyOS SDK 6.1.1.125（API 24）和 Emulator 6.1.1.300。
Pura 90 虚拟设备为 1320 × 2856，镜像版本为 `6.1.0.126(SP1DEVC00E120R4P11)`，运行 API 24。

启动模拟器后，在 `app/` 中执行以下 PowerShell 命令。`$devEco` 指向本机 DevEco Studio 安装目录。

```powershell
$devEco = 'E:/DevEco Studio'
$env:DEVECO_SDK_HOME = "$devEco/sdk"
$env:Path = "$devEco/tools/node;$env:Path"
& "$devEco/tools/node/node.exe" "$devEco/tools/ohpm/bin/pm-cli.js" install
& "$devEco/tools/hvigor/bin/hvigorw.bat" --mode module -p product=default assembleHap
$hdc = "$devEco/sdk/default/openharmony/toolchains/hdc.exe"
& $hdc list targets
& $hdc install entry/build/default/outputs/default/entry-default-unsigned.hap
& $hdc shell aa start -a EntryAbility -b cn.zafu.pchospital.course
```

## 报修统计回归

修改前使用评审提交 `1b4e5bc`。
修改后使用同步 `main`（`afbc865`）并加入本次修复后构建的 HAP。
两次验证均使用同一台 Pura 90 模拟器和本机课设测试客户账号。
由本机代理给 `GET /api/v1/repair-orders` 返回空列表、一条合成待受理报修或 HTTP 503。

| 场景 | 修改前 | 修改后 |
| --- | --- | --- |
| 列表从 0 条变为 1 条 | 「我的报修」显示新单。返回「我的」点击统计卡后，计数仍为 `0 / 0 / 0`。 [截图](stats-before-refresh.jpeg) | 返回「我的」点击「刷新」，报修单、处理中、已完结依次更新为 `1 / 1 / 0`。 [截图](stats-after-refresh.jpeg) |
| HTTP 503 后重试 | 统计显示错误面板。服务恢复后点击「重试」，计数恢复为 `1 / 1 / 0`。 [错误面板](stats-before-error.jpeg) | 点击「刷新」收到 HTTP 503，统计显示错误面板。服务恢复后点击「重试」，计数恢复为 `1 / 1 / 0`。 [错误面板](stats-after-error.jpeg) · [恢复后](stats-after-refresh.jpeg) |
