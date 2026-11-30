# MLLM-IAF for Handwritten EFL Writing

[Paper](https://doi.org/10.1016/j.asw.2026.101146) · [中文](README_ZH.md)

MLLM-IAF (MLLM-based Intelligent Annotation & Feedback) is a WeChat Mini Program for assessing handwritten English essays. It combines multimodal scoring and handwriting recognition to put feedback next to the relevant passage on the original page. Teachers can review and revise the suggested scores and feedback.

**From textual lists to in-situ annotations: Empowering junior high school EFL writing with multimodal large language models**<br>
Jun Zhang, Qiwei Ma, Yu Zhang, Liying Zhu, and Xiaoming Cao<br>
*Assessing Writing*, 71 (2027), article 101146.

The repository currently provides the paper link, citation, and system documentation. The full system source code is forthcoming.

## System architecture

[![Figure 1. Architecture of the MLLM-IAF system](./assets/paper/figure-1-system-architecture.webp)](https://qiwei-ma.github.io/images/mllm-iaf-system.png)

*Figure 1. Architecture of the MLLM-IAF system.*

```mermaid
flowchart TD
    A[Student uploads a handwritten essay] --> B[Handwriting OCR]
    B --> C[Mask crossed-out text]
    C --> D[GLM-4V scores the essay and drafts feedback]
    D --> E[Teacher reviews the score and feedback]
    B -->|Text locations| F[OpenCV places annotations on the original page]
    E -->|Reviewed feedback| F
    F --> G[Student reads the annotations and revises the essay]
```

### Scoring and feedback

Students submit photos of handwritten essays through the Mini Program. The system masks detected crossings-out before sending the essay image to GLM-4V. The model applies a teacher-provided rubric and returns a holistic score from 0 to 15 along with structured JSON feedback. It identifies specific passages, explains errors, suggests revisions, and highlights effective writing.

### Teacher review and annotation

Teachers can adjust scores and edit feedback. Handwriting OCR locates text on the page, and Python/OpenCV uses those coordinates to overlay feedback on the original essay. Students can consult the annotated image and the accompanying suggestions as they revise their drafts.

The companion Python/OpenCV tool uses OCR and text matching to locate passages and mark errors and highlights on the essay image. [Handwritten Essay Annotator](https://github.com/qiwei-ma/handwritten-essay-annotator)

The study implementation used a WeChat Mini Program frontend, a Java backend with Spring MVC and MyBatis, and a MySQL database. [Implementation details in Section 3.1](https://www.sciencedirect.com/science/article/pii/S1075293526001340).

## Classroom evaluation

The four-week quasi-experiment involved 82 eighth-grade EFL students. One class used MLLM-IAF for writing feedback (42 students), and the other received traditional paper-based corrections (40 students). The study reported a post-intervention writing advantage for the MLLM-IAF group (*p* = .036, Cohen’s *d* = .472), along with higher engagement and writing self-efficacy.

On the 15-point scale, AI scores averaged 0.96 points below the teacher-calibrated scores. The teacher had access to the AI scores during calibration. [Classroom evaluation and scoring analysis](https://www.sciencedirect.com/science/article/pii/S1075293526001340).

The paper’s data availability statement says that study data are available upon request. [Read the article and data availability statement](https://www.sciencedirect.com/science/article/pii/S1075293526001340).

## Citation

```bibtex
@article{zhang2027textual,
  title   = {From textual lists to in-situ annotations: Empowering junior high school {EFL}
             writing with multimodal large language models},
  author  = {Zhang, Jun and Ma, Qiwei and Zhang, Yu and Zhu, Liying and Cao, Xiaoming},
  journal = {Assessing Writing},
  year    = {2027},
  volume  = {71},
  pages   = {101146},
  doi     = {10.1016/j.asw.2026.101146}
}
```
