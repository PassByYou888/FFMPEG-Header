# FFMPEG_Header

> **Z 系开源项目导航**：本项目属于 Z 系开源生态。项目入口 [zpascal.net/capabilities.html?cat=media](https://zpascal.net/capabilities.html?cat=media) · 能力与下载总览 [zpascal.net](https://zpascal.net/) · 桌面工作台 [Z-Studio](https://zpascal.net/zstudio.html) · 开源主页 [GitHub @PassByYou888](https://github.com/PassByYou888) · 问题反馈 [Issues](https://github.com/PassByYou888/FFMPEG-Header/issues)

> 中文版：[README.md](README.md) | English version: [README_en.md](README_en.md)

> **开发理念：以人类为中心，借助 AI 的力量。** 老张的所有项目都坚持这一原则：离开 AI 之后，人类仍然可以胜任并接手现有的开发。例如，你现在使用一个仓库的代码继续开发，可以完全脱离 AI，依靠源码、文档和常规工程流程独立完成；AI 只是加速开发的力量，不是接手项目的门槛。

Delphi/FPC 用的 FFMPEG 头文件。支持的处理器架构：ARMv7、ARMv6、ARM X64 Neon、X86、X64；支持的平台：Android、Linux、Windows、OSX、IOS。

![android](https://github.com/PassByYou888/FFMPEG-Header/raw/master/android.png)

![ios](https://github.com/PassByYou888/FFMPEG-Header/raw/master/ios.PNG)

![windows](https://github.com/PassByYou888/FFMPEG-Header/raw/master/windows.png)

祝使用愉快。

作者：QQ 600585

---

## 项目依赖关系

- 本仓库为独立项目，不声明对其他同族仓库的强制依赖；工具链、第三方组件、模型以及其他构建/运行要求见上文相应章节。

---

## 技术体系构成

按源码文件归类：

- FFmpeg 与媒体播放体系（S15）

---

## 代码量统计

- 代码行（非空、非注释）：9,094 行
- 物理行：32,253 行
- 代码文件：1 个
- 语言构成：Pascal 9,094 行（100.0%）
- 统计口径：代码行为非空且非注释行，不统计二进制、窗体与工程描述文件。

---

## AI 重生成成本假设估算

> 说明：本仓库代码不一定是全部由 AI 生成，很多可能由人工编写；以下仅为“如果本项目全部代码由 AI 从零重新生成”的假设性估算，不代表实际发生费用。价格按 2026 年 12 月 API 标价（1 美元 ≈ 7.1 元人民币）；假设白天工作（不使用 DeepSeek 夜间空闲折扣），按统计学估算，平均每个项目会失败 3 次以上；这里按 3 次失败保守计算（1 次成功 + 3 次失败重试，共 4 次尝试），每轮尝试按源码 token 的输入 5 倍、输出 2 倍计算，不含缓存与 Batch 折扣。
>
> 所有项目都不是凭空造出来的，而是在反反复复的失败、跌倒与重试中不断尝试做出来的，这也是 AI 智能体开发项目的常态。在智能体与 AI 时代普及之前，作者经常推翻自己的设计与架构；每一次推翻都是一次进步，每一次推翻也都是从头再来。大家可以从 ZServer4D，以及从 ZNet 到 ZNetV2 等项目的演进中看到这种蛛丝马迹。

- 源码规模：约 371,867 tokens（按 3.34 字符/token 抽样换算）
- 假设 token 消耗：输入约 7,437,340 tokens、输出约 2,974,936 tokens
- DeepSeek（deepseek-v4-pro 白天价）：约 ¥147（$20.74）
- Claude（Claude Sonnet 5.5/5.6）：约 ¥317（$44.62）
- GPT（GPT-6.2 Sol）：约 ¥317（$44.62）

---

## 授权与法律风险自评清单

> 本清单为工程自评，不构成法律意见，也不构成权利无瑕疵担保；使用或分发前请阅读根 `LICENSE`、`THIRD_PARTY_NOTICES.md` 与 `LICENSES/`。

- **根许可**：LGPL-2.1（见根目录 `LICENSE`）；动态链接与静态链接义务不同，第三方组件保留其原许可。
- **源码再分发**：保留根 `LICENSE`、版权声明、源文件头归属与第三方许可提示；修改第三方文件须保留原声明并注明修改。
- **二进制与模型分发**：随包附带本仓库的许可与第三方声明；若 Release 附件包含第三方库/模型，按上游要求附带其许可全文与归属。
- **商业/闭源分发**：LGPL 允许在满足链接、源码提供与可替换性义务的前提下与专有程序组合；静态链接或修改库本身前须逐项核对义务。
- **专利与标准**：如涉及编解码、算法、模型或行业标准，仓库许可不授予专利许可，商业分发前自行做 FTO/专利评估。
- **无担保**：软件按“现状”提供，不附带适销性、特定用途适用性或不侵权担保，使用风险自担。
- **结论**：如不能接受上述任一残余风险，请先替换相关组件、取得授权或停止使用/分发。

## 关于作者

**老张（QQ: 600585）** — 独立开发者（PassByYou888），长期维护 Z 系开源项目。项目与反馈：<https://github.com/PassByYou888>。
