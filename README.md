# 建筑局部改造与修复

**architectural-image-edit · v1.0.0**

一个用于 Codex 的建筑图像编辑技能。根据原图、圈注、文字和参考图进行局部改造或修复，并检查梁柱关系、楼板与挑空、标高、透视和相邻构件。

## 能做什么

- 修改局部梁柱、楼板、挑空、门窗、外立面、楼梯和栏杆。
- 区分待修改原图、范围标记、结构参考和材质参考。
- 尽量保持未修改部分的建筑体量、柱位、视角、材质、光照和环境。
- 检查水平梁网是否被误画成立面斜撑、去掉楼板后是否仍残留平台、梁网是否处于正确标高。
- 根据检查结果做定向修正，输出干净成图并保存提示词，方便继续修改。

## 使用环境

需要支持技能的 Codex 环境，以及实际可用的图像编辑工具。默认使用内置图像生成工具；用户指定 Adobe 等工具时，按对应工具的工作流执行。技能本身提供编辑流程和检查规则，不包含图像生成模型或 API 密钥。

没有图像编辑工具时，只能整理编辑提示词，不能生成图片。

## 安装

下载 v1.0.0 发布包，将 `architectural-image-edit` 文件夹放入 Codex 的个人技能目录：

```text
$CODEX_HOME/skills/architectural-image-edit/
```

未设置 `CODEX_HOME` 时，使用 `~/.codex/skills/architectural-image-edit/`。安装后确认其中直接包含 `SKILL.md`，不要多套一层同名文件夹。

从本仓库源码安装时，使用 `skills/architectural-image-edit/` 目录。新建任务后，可用 `$architectural-image-edit` 调用。

## 快速开始

上传原图，并说明修改位置和目标；有结构或材质参考图时一起提供。例如：

> 使用 $architectural-image-edit。图1是原图，图2是结构参考。红圈内取消内部楼板，保留柱，每根柱对应一根向内延伸的梁，形成水平网格。保留外侧走廊和栏杆，其余保持不变，去掉红圈后输出完整图。

其他示例：

> 使用 $architectural-image-edit，只把圈出的墙面改为图2的金属板材质，保留现有门窗、柱位和建筑轮廓。

> 使用 $architectural-image-edit，修复楼梯平台旁断开的栏杆，沿原有走向补齐，其余不变。

信息充分时技能直接执行；关键构件、标高或修改范围无法判断时，先澄清影响结果的部分。

## 文件结构

```text
README.md
CHANGELOG.md
VERSION
skills/
  architectural-image-edit/
    SKILL.md
    agents/openai.yaml
    references/prompt-patterns.md
```

- [SKILL.md](skills/architectural-image-edit/SKILL.md)：编辑流程与检查规则。
- [提示词与案例](skills/architectural-image-edit/references/prompt-patterns.md)：通用模板及“去楼板、留梁网”案例。
- [版本记录](CHANGELOG.md)：本次发布内容。

## 适用范围

用于建筑照片和效果图的视觉编辑。生成结果需要查看和核对，不能保证未修改区域逐像素一致，也不能从单张图验证隐藏结构。该技能不输出 CAD/BIM 模型、施工图或结构验算结果。

仓库包含通用技能与文字案例，不附带项目原图、用户个人信息或本机临时路径。
