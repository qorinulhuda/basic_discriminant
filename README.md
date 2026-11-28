<div align="center">

# 🎯 Basic Discriminant Analysis in R
**Practicum Documentation — Applied Multivariate Analysis (Analisis Peubah Ganda)**

[![R](https://img.shields.io/badge/Language-R_4.x-276DC3?style=for-the-badge&logo=r&logoColor=white)](https://www.r-project.org/)
[![RStudio](https://img.shields.io/badge/IDE-RStudio-75AADB?style=for-the-badge&logo=rstudio&logoColor=white)](https://posit.co/)
[![Institution](https://img.shields.io/badge/Institution-Politeknik_Statistika_STIS-003366?style=for-the-badge)](https://stis.ac.id/)
[![Live Demo](https://img.shields.io/badge/RPubs-Praktikum_14_APG-8A2BE2?style=for-the-badge)](https://rpubs.com/Huda12/praktikum14apg)

---

**Compiled by:** **Qorinul Huda**  
*Lecturer Practicum Assistant (Asisten Praktikum Dosen)*  
**Politeknik Statistika STIS 2022 - 2023, Jakarta**

</div>

---

## 📌 Overview

This repository contains the practicum documentation, R scripts, and reproducible analytical workflow for **Discriminant Analysis** under the **Applied Multivariate Analysis (*Analisis Peubah Ganda*)** course at **Politeknik Statistika STIS, Jakarta**.

Discriminant Analysis models and classifies observations into predefined categorical groups based on quantitative predictor variables—covering **Linear Discriminant Analysis (LDA)**, **Quadratic Discriminant Analysis (QDA)**, discriminant scores/functions, group separation visualization, and classification accuracy evaluation.

> 🔗 **Live Practicum Demo & Rendered Report:**  
> Access the complete practicum module on RPubs: **[Praktikum 14 APG — Discriminant Analysis](https://rpubs.com/Huda12/praktikum14apg)**

---

## 🎯 Learning Objectives

By completing this practicum module, students and researchers will be able to:

1. **Formulate Classification & Discriminant Models:** Understand linear discriminant functions, classification rules, and prior probabilities across $g \ge 2$ groups.
2. **Check Multivariate Assumptions:** Inspect group distributions, normality, and homogeneity of covariance matrices ($\mathbf{\Sigma}_1 = \mathbf{\Sigma}_2 = \dots = \mathbf{\Sigma}_g$) to guide LDA vs. QDA selection.
3. **Fit LDA & QDA in R:** Estimate linear and quadratic discriminant models (`MASS::lda()`, `MASS::qda()`) and extract discriminant loadings/coefficients and posterior probabilities.
4. **Evaluate Classification Accuracy:** Construct confusion matrices, compute overall accuracy / error rates, and compare resubstitution vs. cross-validated performance.
5. **Visualize Group Separation:** Plot linear discriminant scores (`LD1`, `LD2`) and partition boundaries to interpret how predictors separate classes.

---

