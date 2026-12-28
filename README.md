<p align="center">
  <img src="images/icon.png" width="88" height="88" alt="练记应用图标">
</p>

<h1 align="center">练记 · LianJi</h1>

<p align="center">
  <strong>记下每组训练和每餐摄入，按天回看进度。</strong><br>
  Android 8.0 及以上 · 离线使用 · 无需账号 · 中英文界面
</p>

<p align="center">
  <a href="https://github.com/Jiangshr-mjl/LianJi/releases/download/v1.4.1/LianJi-v1.4.1.apk"><strong>下载 Android 安装包 · v1.4.1</strong></a>
  &nbsp; · &nbsp; <a href="https://github.com/Jiangshr-mjl/LianJi/releases/tag/v1.4.1">更新说明</a>
  &nbsp; · &nbsp; <a href="https://github.com/Jiangshr-mjl/LianJi/releases">所有版本</a>
  &nbsp; · &nbsp; <a href="#english">English</a>
</p>

## 饮食记录

**又吃了一根香蕉？** 在「摄入明细」点香蕉右侧的 **＋**，就能按当前时间再记一根。要找几天前吃过的食物，点「从历史导入」，输入名称，点选一条即可。误点后可立即撤销。

<p align="center">
  <a href="images/zh-nutrition.png"><img src="images/zh-nutrition.png" width="31%" alt="饮食记录，查看当天摄入量、目标进度和每一笔饮食"></a>
  <a href="images/zh-history.png"><img src="images/zh-history.png" width="31%" alt="历史饮食，搜索食物并点选一条再次添加"></a>
  <a href="images/zh-goals.png"><img src="images/zh-goals.png" width="31%" alt="摄入目标，分别设置热量、碳水、蛋白质和脂肪"></a>
</p>

- **记录一餐**　点「记录饮食」，填写热量（kcal）、碳水、蛋白质和脂肪（g）中的任意一项或多项。餐名可以留空，时间可以修改。每日累计只计算已填的数值，留空的热量不会自动推算。
- **复用单条记录**　v1.4.1 支持从今天和过去的记录中选取一份，添加到所选日期。食物名称和营养数值相同的记录在历史列表中只展示最近一次，分量不同的分别列出。每一笔都独立计入当天的总量，点开明细可单独编辑或删除。
- **设定每日目标**　每天默认不设目标。可以只填想跟踪的项目，也可以一键「沿用昨天的目标」。修改一天的目标不会影响其他日期。
- **查看或补记**　点日期打开月历，圆点表示当天有饮食记录。饮食记录和训练打卡分别统计。

## 训练记录

<p align="center">
  <a href="images/zh-today.png"><img src="images/zh-today.png" width="31%" alt="今日训练，记录两组上斜哑铃卧推和 20 分钟跑步"></a>
  <a href="images/zh-calendar.png"><img src="images/zh-calendar.png" width="31%" alt="训练日历，查看打卡日期和选中日期的训练明细"></a>
  <a href="images/zh-summary.png"><img src="images/zh-summary.png" width="31%" alt="动作汇总，按部位查看最近一次训练的最重组"></a>
</p>

在「今日训练」点「新建训练动作」。已有动作时，点「添加训练动作」→「新建动作」。输入名称，选择训练类型，部位和器械可以留空。

| 训练类型 | 记录内容 | 示例 |
| --- | --- | --- |
| 阻力训练 | 每组重量和次数，自重可填 0 kg | 上斜哑铃卧推 22.5 kg × 8 次 |
| 耐力训练 | 时长必填，强度和速度可留空 | 平板支撑 45 秒，或跑步 20 分钟、强度中等、速度 8.5 km/h |

- **今日训练**　保存第一笔训练后自动打卡。点「添加一组」可沿用上组的重量和次数，点「添加记录」可继续记录下一段耐力训练。再次练同一动作时，可以对照或复制上次的记录。
- **训练日历**　绿色日期表示过去的打卡日，今天始终是深绿圆底配白字，完成打卡后下方会出现圆点。点选日期可查看明细、补记训练或单独补签。
- **动作汇总**　按部位或器械分组，也可直接搜索名称。阻力训练显示最近一次训练日的最重组，耐力训练显示最近一次训练日的累计时长。点开动作可以查看全部历史。
- **拖动排序**　长按动作，等它浮起后上下拖动，松手保存。「今日训练」和「训练日历」共用同一天的顺序。「动作汇总」在分类内排序，按部位和按器械分别保存顺序。

<details>
<summary>修改、归档与删除</summary>

| 想做什么 | 在哪里操作 |
| --- | --- |
| 修改或删除一条记录 | 点已保存的记录，修改后保存或选择删除。 |
| 只删某天一个动作的全部记录 | 点动作右上角的垃圾桶。其他日期的记录和手动打卡都会保留。 |
| 更换训练类型 | 没有记录的动作可在「动作汇总」中编辑类型。已有记录时，请新建不同名称的动作。 |
| 暂时隐藏动作 | 在动作详情页选「归档动作」。从「动作汇总」右上角的更多菜单进入「已归档动作」可以恢复。 |
| 永久删除动作 | 在动作详情页选「删除动作」，确认后会一并删除该动作所有日期的记录。 |
| 删除分类 | 在「动作汇总」打开更多菜单 →「管理分类」，点部位或器械并选「删除分类」。关联动作移至「未分类」，记录保留。 |

删除会要求确认，确认后无法撤销。

</details>

## 安装与更新

用安卓手机[下载 LianJi-v1.4.1.apk](https://github.com/Jiangshr-mjl/LianJi/releases/download/v1.4.1/LianJi-v1.4.1.apk)，打开文件并按系统提示安装。也可以在[发布页](https://github.com/Jiangshr-mjl/LianJi/releases/tag/v1.4.1)的 **Assets** 中选择 `.apk` 文件。GitHub 自动生成的压缩包不能用于安装。

**升级前建议先导出备份，再直接安装新版，不要卸载旧版。** 练记没有联网权限，记录保存在本机，不提供云同步。卸载应用或清除应用数据会删除本机记录。

默认使用简体中文和深色模式。点「今日训练」右上角的齿轮可切换语言和外观。自定义名称会保留原文。本页截图均使用示例数据，点图可查看原图。

<details>
<summary>核对安装包的 SHA-256</summary>

`LianJi-v1.4.1.apk`

```text
dfaba2f00b6436d2cb0907c8a73f721550b49993601662c8d8fdaa7cc1b24e8f
```

</details>

## 本地备份与恢复

1. 打开「今日训练」右上角的设置，点「导出备份」，将 JSON 文件保存到手机的「下载」或「文档」文件夹。备份是明文文件，请妥善保管。
2. 换机时，把文件复制到新手机，在练记设置中点「导入恢复」，选择这份文件。
3. 核对备份时间、记录数量和替换范围，再点「替换并恢复」。**恢复会替换相应数据，不会合并。** 如需保留现有记录，请先另存一份备份。

| 导入的备份 | 在 v1.4.1 中恢复的范围 |
| --- | --- |
| v1.3.0 至 v1.3.4 | 替换训练数据，保留手机上已有的饮食记录和每日目标。 |
| v1.4.0 和 v1.4.1 | 替换训练、打卡、分类、动作排序、饮食记录和每日目标。即使备份中没有饮食记录，也会替换本机饮食数据。 |

## English

LianJi is an offline workout and food log for Android 8.0 and later. [Download v1.4.1](https://github.com/Jiangshr-mjl/LianJi/releases/download/v1.4.1/LianJi-v1.4.1.apk) and open the APK. No account is required. To switch languages, go to **今日训练 → ⚙ → English → Done**.

<details>
<summary>English screenshots in light mode · 英文浅色界面</summary>

<p align="center">
  <a href="images/en-nutrition.png"><img src="images/en-nutrition.png" width="31%" alt="Nutrition with daily totals, goals and a log of individual foods"></a>
  <a href="images/en-history.png"><img src="images/en-history.png" width="31%" alt="Food history with search and one-tap logging"></a>
  <a href="images/en-goals.png"><img src="images/en-goals.png" width="31%" alt="Daily goals for calories, carbs, protein and fat"></a>
</p>

<p align="center">
  <a href="images/en-today.png"><img src="images/en-today.png" width="31%" alt="Today with two sets of incline presses and a 20-minute run"></a>
  <a href="images/en-calendar.png"><img src="images/en-calendar.png" width="31%" alt="Calendar showing check-ins and the workout on the selected day"></a>
  <a href="images/en-summary.png"><img src="images/en-summary.png" width="31%" alt="Exercises grouped by body part with the latest working weights"></a>
</p>

</details>

- **Nutrition** — Log calories in kcal and carbs, protein and fat in grams. Enter at least one amount. Daily goals are optional. Set them separately or tap **Use yesterday’s goals**.
- **Log another serving** — Tap **+** beside a food, or use **From history** to search today's and earlier entries. Tap one result to add a separate entry to the selected day at the current time. Tap **Undo** if you added it by mistake.
- **Today** — Use Resistance for weight and reps or Endurance for duration. For a plank, enter just the seconds. Intensity and speed are optional. Saving a workout checks you in.
- **Calendar and Exercises** — Review a past workout or add a missed entry. Search exercises to see the heaviest sets or total duration from your latest session. Press and hold to reorder exercises within a day or a category.
- **Backups** — Open **Today → Settings → Export backup**. Keep the unencrypted JSON file private. **Restore from file** replaces local data. Backups from v1.3.x only replace workouts and related settings, preserving food entries and goals. Backups from v1.4.0 and v1.4.1 replace both training and nutrition data.

Install updates over the existing app. Uninstalling or clearing app data erases your local records.
