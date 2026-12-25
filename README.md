# Alethic Insight 招新机试题库

[阅读 2026 年秋季招新题库（第五版）](2026autumn/question_bank_v5.md) · [题库迭代讨论提示词](docs/PROMPT_question_bank_iteration.md) · [许可与署名](LICENSE.md)

2026 年秋招的机试题目、参考思路和评分标准继续公开，供学习、练习和讨论。你可以先独立作答，再对照评分锚点，看看自己如何提出问题、作出取舍、核验 AI 输出并为结论负责。

**这是往届样例。** 新一届招新的题目、规则和时间以当届公告为准。招新流程见 [join-us](https://github.com/CUMT-Alethic-Insight-Lab/join-us)。

## 收录范围与阅读边界

- 第五版收录了正选题、备选题、历史修订、废弃题和面试素材。请按原文区分用途，不能将全部 30 题视为同一场考试的正式题目。
- 「评审专用」「不下发」等字样保留了当时的考试语境。参考思路和评分锚点帮助读者理解出题意图，其他有充分依据的解法也值得讨论。
- 题目配图未随题库发布，部分历史材料可能缺失或已过期。复用时请核查引用、外部链接和事实陈述。
- 考生会话、项目和个人资料不在本题库的公开范围内。

## 许可与署名

组织者有权授权的原创题目、评分锚点与评审标准等内容采用 **CC BY-NC-SA 4.0（署名—非商业性使用—相同方式共享 4.0 国际）**，范围及条件见 [LICENSE.md](LICENSE.md)。署名请保留 **Alethic Insight（CUMT）** 与[本题库的链接](https://github.com/CUMT-Alethic-Insight-Lab/question-bank)，并注明修改、附上许可链接。第三方引用、论文、图像及其他外部材料不因收录而被重新授权，仍依原权利人的许可与适用法律使用。

## 目录约定

已公开的题库按届次存放，目录名与平台的 `campaign_id` 保持一致。

```
2026autumn/          # 2026 年秋季招新（campaign_id = 2026autumn）
  question_bank_v5.md
docs/                # 题库迭代讨论用的 prompt 等辅助材料
  PROMPT_question_bank_iteration.md
```

## 维护与导入

新一届题目和评审材料在受控环境中编写、试用。未经确认可公开的内容，请勿放入本仓库的分支、提交、Issue 或 PR。每届单独决定是否公开及公开范围。获准公开后，再以独立届次目录收录，保留往届版本。

1. 准备好对应届次的题库 Markdown 文件，进入[招新考试平台](https://github.com/CUMT-Alethic-Insight-Lab/recruitment-exam-platform)仓库根目录。

2. 先检查解析结果和目标数据库，确认后再执行导入。

   ```bash
   # 将下方示例路径替换为本次导入的实际路径
   python server/scripts/import_question_bank.py --md "path/to/question_bank.md" --db "path/to/exam.sqlite" --dry-run
   # 确认无误后正式导入
   python server/scripts/import_question_bank.py --md "path/to/question_bank.md" --db "path/to/exam.sqlite"
   ```
