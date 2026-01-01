# 📊 Student Performance Analysis

[![R](https://img.shields.io/badge/R-4.0+-blue.svg)](https://www.r-project.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![RMarkdown](https://img.shields.io/badge/RMarkdown-Reproducible-green.svg)](https://rmarkdown.rstudio.com/)

> A comprehensive, reproducible data analysis workflow examining factors influencing student academic performance using robust statistical methods and best practices.

## 🎯 Project Overview

This project implements a rigorous statistical analysis pipeline to identify predictors of student exam scores. Using a cross-sectional dataset of 6,609 students, we examine the relationships between academic performance and various behavioral, contextual, and demographic factors.

**Key Highlights:**
- ✅ Fully reproducible R Markdown workflow
- ✅ Robust data quality pipeline (domain validation, KNN imputation, Winsorization)
- ✅ Non-parametric statistical tests with effect size reporting
- ✅ Professional visualizations and publication-ready reports
- ✅ Evidence-based recommendations for educational interventions

## 📁 Project Structure

```
student-performance-analysis/
│
├── analysis/
│   └── student_performance_analysis.Rmd    # Main analysis workflow
│
├── data/
│   └── StudentPerformanceFactors.csv       # Raw dataset (6,609 records)
│
├── docs/
│   └── simplifying-statistical-decision-making-a-research-scholar-guide-to-parametric-and-non-parametric-methods.md
│
├── reports/
│   ├── student_performance_analysis.html   # Generated report
│   └── figures/                            # Saved visualizations
│
└── README.md                               # This file
```

## 📊 Dataset Information

### Target Variable
- **Exam_Score**: Student final exam score (0-100 scale)

### Quantitative Predictors (6 variables)
| Variable | Description | Range |
|----------|-------------|-------|
| `Hours_Studied` | Weekly study hours | 0-50 hours |
| `Attendance` | Class attendance percentage | 0-100% |
| `Sleep_Hours` | Average nightly sleep | 4-12 hours |
| `Previous_Scores` | Prior academic performance | 0-100 |
| `Tutoring_Sessions` | Number of tutoring sessions | 0-10 sessions |
| `Physical_Activity` | Weekly physical activity | 0-20 hours |

### Categorical Predictors (13 variables)
- **Student Context**: `Parental_Involvement`, `Parental_Education_Level`, `Family_Income`, `Access_to_Resources`, `Internet_Access`, `Learning_Disabilities`
- **School Context**: `School_Type`, `Teacher_Quality`, `Distance_from_Home`
- **Behavioral**: `Extracurricular_Activities`, `Motivation_Level`, `Peer_Influence`
- **Demographics**: `Gender`

### Data Quality Notes
- **Observations**: 6,609 students
- **Features**: 20 predictors + 1 target variable
- **Missing Data**: Sparse missingness handled via KNN imputation
- **Data Issues Addressed**: Domain validation corrects impossible values (negative attendance, out-of-range exam scores)

## 🔬 Analysis Methodology

### 1. Data Preprocessing
- **Domain Validation**: Identify and correct impossible values (e.g., exam scores >100, negative percentages)
- **Missing Data Imputation**: KNN imputation for sparse missingness (<5% per variable)
- **Outlier Treatment**: Domain-aware Winsorization preserving covariance structure
- **Quality Checks**: Little's MCAR test, missingness pattern analysis

### 2. Statistical Testing
- **Normality Assessment**: Anderson-Darling tests
- **Correlations**: Spearman rank correlations (non-parametric)
- **Group Comparisons**: Kruskal-Wallis H-test, Mann-Whitney U-test
- **Post-hoc Analysis**: Dunn's test with Benjamini-Hochberg correction
- **Effect Sizes**: Epsilon-squared (ε²), rank-biserial correlation

### 3. Reporting Standards
- Effect size interpretation (small/medium/large)
- Confidence intervals where applicable
- Multiple comparison corrections
- Reproducible visualizations with ggplot2

## 🚀 Getting Started

### Prerequisites

- **R** (version 4.0 or higher)
- **RStudio** (recommended)
- Required R packages (auto-installed on first run):

```r
required_packages <- c(
  "ggplot2", "dplyr", "Hmisc", "VIM", "visdat", "knitr",
  "tseries", "kableExtra", "tidyr", "corrplot", "gridExtra",
  "e1071", "moments", "car", "FSA", "effectsize", "naniar",
  "nortest", "ggpubr", "rstatix"
)
```

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/fares279/student-performance-analysis.git
cd student-performance-analysis
```

2. **Open in RStudio**
   - Open `analysis/student_performance_analysis.Rmd`
   - Packages will install automatically on first run

3. **Run the analysis**
```r
# Option 1: Knit in RStudio (Ctrl+Shift+K / Cmd+Shift+K)

# Option 2: Command line
rmarkdown::render("analysis/student_performance_analysis.Rmd")
```

### Output

The analysis generates:
- **HTML Report**: `reports/student_performance_analysis.html` (interactive, publication-ready)
- **Figures**: `reports/figures/` (PNG and PDF formats)
- **Statistical Tables**: Embedded in the HTML report

## 📈 Key Findings

The analysis identifies critical predictors of student performance:

### Strong Positive Associations
- **Previous Academic Performance**: Strongest predictor of exam success
- **Study Hours & Attendance**: Significant positive correlations
- **Parental Involvement**: Higher levels associated with better outcomes

### Important Contextual Factors
- **Teacher Quality**: Significant impact on student achievement
- **Access to Resources**: Digital and educational resources matter
- **Tutoring Sessions**: Positive effect, especially for struggling students

### Actionable Insights
1. **Attendance Interventions**: Even small improvements show measurable benefits
2. **Sleep Hygiene**: Optimal sleep (7-9 hours) correlates with higher scores
3. **Targeted Tutoring**: Cost-effective intervention for at-risk students
4. **Digital Equity**: Internet access remains a significant factor

> ⚠️ **Note**: This is observational data. Findings describe associations, not causal relationships. Controlled experiments needed for causal inference.

## 🛠️ Technical Features

- **Reproducibility**: Complete workflow from raw data to final report
- **Literate Programming**: R Markdown combines code, narrative, and outputs
- **Version Control**: Git-tracked for collaboration and transparency
- **Professional Styling**: Custom CSS for polished HTML reports
- **Automated Reporting**: Figures auto-saved with version control
- **Code Folding**: Interactive HTML with show/hide code blocks

## 📚 Research Context

This analysis supports:
- **Educational Policy**: Evidence-based resource allocation
- **School Interventions**: Targeted programs (attendance, tutoring, sleep education)
- **Equity Research**: Understanding disparities in access and outcomes
- **Future Studies**: Baseline for longitudinal or experimental designs

## 🤝 Contributing

Contributions are welcome! Please:
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit your changes (`git commit -m 'Add improvement'`)
4. Push to the branch (`git push origin feature/improvement`)
5. Open a Pull Request

### Suggested Improvements
- Additional statistical models (regression trees, mixed models)
- Interactive visualizations (plotly, shiny)
- Cross-validation for predictive modeling
- Longitudinal analysis if follow-up data available

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Author

**Fares**
- GitHub: [@fares279](https://github.com/fares279)

## 🙏 Acknowledgments

- Dataset: Student Performance Factors
- Statistical guidance: Parametric and non-parametric testing methods
- R community for excellent packages (tidyverse, ggplot2, knitr)

## 📞 Contact & Support

- **Issues**: [GitHub Issues](https://github.com/fares279/student-performance-analysis/issues)
- **Discussions**: [GitHub Discussions](https://github.com/fares279/student-performance-analysis/discussions)

---

<div align="center">

**⭐ If you find this project useful, please consider giving it a star! ⭐**

Made with ❤️ and R

</div>
