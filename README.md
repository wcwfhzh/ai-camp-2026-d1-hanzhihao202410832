# D1：解释泰坦尼克号预测错误

帮助博物馆教育团队比较“多数类基线”和一个分类模型，并诚实解释留出乘客记录中的错误。

## 问题与使用者

- 使用者：准备历史展览、希望解释数据和模型局限的博物馆教育团队。
- 真实输入：Kaggle Titanic Dataset 的 `train.csv`，891 行、12 列真实乘客记录。
- 目标：在同一留出测试集上公平比较多数类基线与随机森林候选模型，并说明错误类型与限制。
- 边界：这是历史观察数据分析，不是现代救援分配工具，也不能证明某个特征导致生存。

## 数据来源

- 页面：https://www.kaggle.com/datasets/hesh97/titanicdataset-traincsv
- 数据文件位置：`data/raw/train.csv`（不改名、不生成替代数据、不提交原始大数据）。

## 环境

- Python 3.10+
- pandas >= 2.2
- scikit-learn >= 1.5

## 安装

在项目根目录（`student-work/day-01-titanic`）打开终端运行：

```powershell
python -m pip install -r requirements.txt
```

## 数据检查

```powershell
python train.py --check-data
```

预期输出：

```text
REAL DATA CHECK PASSED
rows: 891
columns: 12
survived_counts: {0: 549, 1: 342}
missing_age: 177
missing_cabin: 687
missing_embarked: 2
```

如果数据检查失败，按顺序检查：当前目录是否正确、`data/raw/train.csv` 是否存在、文件名与解压层级是否正确。数据检查未通过时不进入模型步骤。

## 运行程序

```powershell
python train.py
```

预期结果：
- 生成 `metrics.json`：包含数据集说明、基线指标和候选指标（accuracy、precision、recall、F1、混淆矩阵）。
- 生成 `errors.csv`：候选模型在留出测试集上预测错误的真实乘客记录。

## 运行测试

```powershell
python -m unittest discover -s tests -v
```

预期结果：所有测试通过（`OK`）。

## 代码说明

- `train.py`：加载并验证真实数据 → 划分训练/测试 → 预处理流水线（中位数/最常见值填充缺失、OneHot 编码）→ 多数类基线 → 随机森林候选（固定随机种子）→ 输出指标与错误记录。
- `tests/test_pipeline.py`：检查缺失值处理、数据切分不丢样本、候选必须是含 `prepare` 与 `model` 两步的 Pipeline。

## 结果与限制

- 基线：总是预测训练集中最常见的 `Survived` 类别。
- 候选：固定随机种子的 `RandomForestClassifier` 流水线。
- 结论只能描述这份历史数据的预测表现；不能把相关性说成因果，不能用于现代救援决策，不能只看准确率而忽略错误类型。

## 目录结构

```text
student-work/day-01-titanic/
├── README.md
├── train.py
├── requirements.txt
├── .gitignore
├── data/
│   └── raw/
│       └── train.csv
├── tests/
│   └── test_pipeline.py
├── metrics.json
├── errors.csv
├── report.md
├── presentation.pptx
├── submission.json
└── team.md
```
