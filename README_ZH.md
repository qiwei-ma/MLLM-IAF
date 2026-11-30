# MLLM-IAF 手写英语作文评分与反馈系统

[论文](https://doi.org/10.1016/j.asw.2026.101146) · [English](README.md)

MLLM-IAF 是一个面向手写英语作文的微信小程序。系统结合多模态大语言模型和手写文字识别进行评分，并把反馈标在作文原图的对应位置。教师可以审核和修改系统给出的分数与反馈。

**From textual lists to in-situ annotations: Empowering junior high school EFL writing with multimodal large language models**<br>
Jun Zhang、Qiwei Ma、Yu Zhang、Liying Zhu、Xiaoming Cao<br>
*Assessing Writing*，第 71 卷（2027），文章编号 101146。

当前仓库提供论文信息和系统说明，完整系统的源代码后续补充。

## 系统流程

[![图 1. MLLM-IAF 系统架构](./assets/paper/figure-1-system-architecture.webp)](https://qiwei-ma.github.io/images/mllm-iaf-system.png)

*图 1. MLLM-IAF 系统架构。*

1. **提交作文。** 学生在小程序上传手写英语作文照片。系统识别并遮盖涂改区域，再将处理后的作文图像交给 GLM-4V。
2. **评分与反馈。** 模型依据教师提供的量规，给出 0–15 分的整体评分和结构化反馈，包括错误片段、解释、修改建议及值得肯定的表达。
3. **教师审阅与原位批注。** 教师可以调整分数、编辑反馈。系统用手写 OCR 获得文字坐标，并用 Python/OpenCV 将相应反馈标注在作文原图上，供学生修改下一稿。

相关的 Python/OpenCV 批注工具使用 OCR 和文本匹配定位手写内容，并在作文原图上标出错误和亮点。[Handwritten Essay Annotator](https://github.com/qiwei-ma/handwritten-essay-annotator)

论文中的实现以微信小程序为前端，后端使用 Java、Spring MVC 和 MyBatis，数据库使用 MySQL。

## 课堂研究

研究对 82 名八年级学生开展了为期四周的准实验。实验组 42 人使用 MLLM-IAF 获取反馈，对照组 40 人接受传统纸笔批改。论文报告，实验组干预后的写作表现优于对照组（*p* = .036，Cohen’s *d* = .472），学习投入度和写作自我效能感也更高。

在 15 分量表上，AI 评分比教师校准后的分数平均低 0.96 分。教师在校准时可以看到 AI 评分。论文注明研究数据可按需申请。[论文正文及数据获取说明](https://www.sciencedirect.com/science/article/pii/S1075293526001340)。

## 引用

BibTeX 见[英文 README](README.md#citation)，GitHub 引用信息见 [CITATION.cff](CITATION.cff)。
