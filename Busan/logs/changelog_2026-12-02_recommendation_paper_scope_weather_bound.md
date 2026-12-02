# 釜山 AI 旅行助手 · 2026-12-02 推荐主线校准日志

- 日期：2026-12-02
- 范围：论文评审口径对齐；天气分区间校准；回归断言补充
- 未发新版本安装包：本轮未重建 APK / iOS 包，未改动界面版本号与 PWA 缓存名

## 一、本轮变更

### 1. 天气分区间与评审口径对齐

`android/assets/mix.js` 中 `weatherScore()` 原实现的上限为 `+28`，与评审表和论文表 2 的 `−26 ～ +26` 口径不一致。现统一为：

```text
Math.max(-26, Math.min(26, (fit - 62) * 0.8))
```

天气适宜度仍由 `BusanWeather.fitOf()` 提供 0–100 输入；本次只校准截断区间，不改变天气画像、时段分、距离分和评分分量。

### 2. 补充区间回归断言

`apk_build/test_v28.js` 新增天气分边界断言：

- 模拟 `fitOf=100` 时，天气分不得高于 `+26`；
- 模拟 `fitOf=0` 时，天气分不得低于 `−26`；
- 断言结束后恢复原始 `fitOf`，避免污染后续排序探针。

## 二、测试结果

| 脚本 | 结果 |
| --- | --- |
| `apk_build/test_v28.js` | **104 / 0** |
| `apk_build/test_v31.js` | **81 / 0** |

v2.8 新增的 1 项断言为天气分区间校验；v3.1 脚本未改动，结果保持 81 项通过、0 失败。

## 三、事实边界

1. 本轮没有实现 User Intent 或 Time Budget 进入综合排序；二者仍为候选改进项。
2. 排序权重仍为手工设定，四维评分仍由开发者给定，不是学习模型或众包评分。
3. 距离仍为直线 haversine 距离，不等同于道路距离、公交时间或步行时间。
4. Android 拒绝定位授权、真实网络恢复、地图 Intent 拉起三项实机验证仍未完成；无头/脚本结果不能替代实机结论。
5. Study 1 尚未招募参与者，稿件中不报告用户测试结果、问卷中位数或访谈结论。

## 四、关联交付

- 论文重构稿：`Busan_Travel_Assistant_HCI2027_ZH_v34.docx`
- 英文重构稿：`Busan_Travel_Assistant_HCI2027_EN_v34.docx`
- 修订对照清单：`论文修订对照清单_v34.md`
- 项目仓库：https://github.com/luohaisheng814/AI_Project_2026_2

## 五、提交记录

- 提交：`696f132` `fix(mix): align weather score bounds to ±26`；`ee71aa9` `docs: record 696f132 in recommendation scope changelog`；`568ecbe` `docs: record v3.4 manuscript deliverables in scope changelog`
- 分支：`main`
- 推送：`origin/main` 已同步
