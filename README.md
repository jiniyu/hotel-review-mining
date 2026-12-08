# 酒店评论挖掘：EDA / Apriori / Jaccard 推荐

酒店评论数据的完整挖掘实战：自动化 EDA 报告、Apriori 关联规则、Jaccard 用户协同过滤与负面评论词云，并附课程讲义式方法笔记。

## 目录结构

```
├── src/                 # 6 个分析脚本
├── docs/
│   ├── DATA.md
│   ├── METHODOLOGY.md
│   └── COURSE_NOTES.md  # 课程讲义式方法笔记
├── results/jaccard_recommendations.csv  # 输出示例
└── requirements.txt
```

## 数据说明

脚本按相对路径读取项目根下的 `hotel_review_data_mini.csv`，请在**项目根目录**运行脚本。

> **本仓库不附带任何原始数据、密钥或个人身份信息。** 数据来源、字段口径、获取方式与处理说明见 [`docs/DATA.md`](docs/DATA.md)。

## 运行 / 使用

### 环境准备

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 运行步骤

```bash
# 将数据集放到项目根目录后
python src/eda_hotel_reviews.py        # → hotel_review_eda_report.html
python src/apriori_hotel_analysis.py   # → hotel_apriori_report.html
python src/jaccard_recommendation.py   # → jaccard_recommendations.csv
python src/negative_wordcloud.py       # → negative_wordcloud.png
```

## 结果摘要

EDA / 关联规则 HTML 报告与词云、分布图为运行产物（不入库）；`results/jaccard_recommendations.csv` 提供一份推荐结果示例。

## 复现与注意事项

- 4 个主脚本各自生成独立报告，可单独运行。
- 词云需要中文字体；如遇缺字，脚本内可指定字体路径。
- `docs/COURSE_NOTES.md` 保留课程讲义脉络，便于理解每个环节的动机。

## 许可

代码与文档采用 [MIT](LICENSE) 许可。原始数据权利归原提供方所有；第三方库与数据集请遵守各自许可与引用要求。
