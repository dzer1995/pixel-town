# 场景搭建路线摘录（nb3-pixel-scene-craft Mode A 灰盒法）

2026-12-20 摘自已装 skill `~/workspace/custom-skills/nb3-pixel-scene-craft/`（SKILL.md + references/v62-studio-production-gates.md + mode-greybox-prompts.md），按我们项目（HTML5 + Three.js、两镇首版、C0 画风已定版）裁剪。

## 画风定版（zer D 已验收）

Project Zero 绘本柔光（树木无边缘、色块团簇、配色鲜艳柔和）+ Cayden Skill 骨架（2:1 等距、建筑 1px 深色边缘、冷灰地面）。建筑两层、房间可直接进入、造型独特不复制盒子楼。母版：`C0样张/C0-日韩街区两层楼-v2.webp`。

## 路线总览

Three.js 灰盒建模锁布局 → 结构审计 → C0 种子块精绘验收（已过）→ 多米诺分块扩绘整街 → 拼合审计修缝 → 叠树/角色/水体 → HTML5 运行时（Canvas2D/Three.js）。

## Stage 0 灰盒建模（Three.js）

- 用 skill 自带 `scripts/threejs_7pass_template.html` 在 Three.js 里搭灰盒：建筑体块、街道、门窗洞口、楼梯阳台、道具占位，全部简单几何体，不上材质细节。
- 相机锁死：正交投影，方位角 45°、俯角 30°（精确 2:1 等距），比例 32 ortho-px/m。
- 树不进灰盒：只留圆形石边空树坑，树冠后期用 1:1 手绘像素精灵叠加（我们画风里树无边缘，正好单独做）。
- 7-pass 导出：颜色图、硬遮罩、深度图（Depth16）、可行走/导航图等 5-7 张对齐图层，供精绘和运行时遮挡/寻路用。
- 强制结构审计（精绘前）：查建筑穿插、招牌路灯碰撞、屋檐重叠、门窗被切半、挡墙误标可行走。审计不过不许精绘。

## Stage 1 色块稿（可跳）

灰盒是纯灰时先跑 Template 1 出中性晨光+冷灰地面的色块稿，验证对齐（shift +0,+0）。

## Stage 2 C0 种子块（已完成画风验收）

- 整图切 256×144 逻辑块，C0 块以 5.25× 精绘成 1344×756，300% 放大验收：描边粗细、地面色、角色比例。
- 我们的 C0 v2 已过 zer D 验收，后续所有块以它为风格母版（Image 2 参考）。

## Stage 3 多米诺扩绘

- 从 C0 向外逐块扩：640×360 小场景 9 块起步，960×540 为 24 块，1280×720 为 42 块；两镇各一张图，后期多区拼接。
- 每块用 Template 3：Image 1=多米诺引导图（带已绘邻块重叠区），Image 2=C0 母版，生成后用 `atomic_domino.py commit --max-shift 3` 提交，验 shift=(+0,+0)、无纯黑、重叠区误差达标。
- 地面保持冷灰（R-B≤18），禁止在提示词里写 warm/golden/amber 防逐块偏色；暖光氛围留给引擎实时光照（白天/傍晚/夜晚切换）。
- 生成通道：内置生图工具逐块（1 并发），或 Antigravity NB3 零 API 通道批量；JPEG 来源提交时加 `--extract median` 去块边界噪点。

## Stage 4 拼合审计

- `domino_v52.py restitch` 动态规划拼合整图。
- `audit_map_completeness.py` 全图审计：接缝、偏色、灰盒道具缺失/残影。问题块用 bridge-guide/bridge-apply 修缝，局部瑕疵用 Template 7 手术补丁（200×200→1000×1000），不整图重喂。
- 审计 overall_pass 才算完成。

## Stage 5 锁定与叠加

- 主图只读锁定+SHA-256 清单。
- 叠 1:1 像素树精灵进空树坑（Y 排序遮挡），叠角色精灵验比例（nb3-pixel-character-craft）。
- 交 pixel-water-and-25d-layers：像素水体、可行走/高程导航、实时光照、2.5D 遮挡，导出 Web Canvas2D 运行时。

## 我们项目的执行顺序

1. 日韩街区 640×360 灰盒（两层建筑群+抓娃娃/抽卡区+市场板+公寓入口）→ 审计 → 按 C0 v2 母版扩绘 9 块 → 拼合审计。
2. 欧式童话小镇同流程（料理店+家具工坊+花园）。
3. 角色精灵（iso8 八向）+ 树精灵 + 水体图层。
4. HTML5 运行时：行走、进房、抓娃娃、市场板挂单、派币账本，先本地可玩再接 Pi 认证/支付。
