---
title: "CHC6089 Machine Learning Coursework 2: Performance Evaluation of Machine Learning Models Using Individual and Integrated Dimensionality Reduction"
published: 2026-12-07
publishedAt: 2026-12-07T00:58:00+08:00
description: "For this coursework 2, you are required to design, implement, evaluate, and compare individual and integrated dimensionality reduction techniques with ten different machine learning models using a UCI Machine Learning Repository dataset in Python."
image: "./152885200_p1.jpg"
tags: ["Coursework"]
category: "Machine Learning"
draft: false
pinned: false
lang: en
---

<center><h2>OXFORD BROOKES UNIVERSITY - CDUT<br>OBU COMPUTING<br>Module: CHC6089 Machine Learning (Semester 1, 2026/27)</h2></center>
<center><h3>Coursework 2 title: Performance Evaluation of Machine Learning Models Using Individual and Integrated Dimensionality Reduction</h3></center>

For this coursework 2, you are required to design, implement, evaluate, and compare **individual** and **integrated** dimensionality reduction techniques with ten different machine learning models using a UCI Machine Learning Repository dataset in Python. The task requires you to implement and optimise three individual dimensionality reduction techniques, namely **Principal Component Analysis (PCA), Factor Analysis (FA), and Linear Discriminant Analysis (LDA)**, as well as an integrated dimensionality reduction approach that combines the three techniques. These dimensionality reduction approaches must then be applied to ten different machine learning models with optimised hyperparameters. The dataset used for this coursework must be a different UCI dataset from the one used in Coursework 1 and will be individually provided to you by the module leader. You are required to evaluate and compare the performance of the different dimensionality reduction approaches and machine learning models, discuss your findings, and provide a reasonable conclusion based on your results. In addition, you are required to perform hyperparameter optimisation using **Scikit-learn's GridSearchCV** for each of the ten specified machine learning approaches. **You must not simply train the models using their default Scikit-learn configurations.** Instead, an appropriate grid of hyperparameter values should be established and evaluated through grid search to identify a suitable optimised configuration for each model. Your selection of parameters and configuration of the grid search should be justified using the concepts and techniques introduced during the module seminars. You should make appropriate use of the seminar presentations, demonstrations, and programming materials provided during the module. Your work should cover the main stages of the machine learning process, including dataset collection, data preprocessing, data visualisation, handling missing data and data imbalance, data normalisation, dimensionality reduction techniques, optimized grid search configuration of the ten machine learning models, training and testing of the optimised models, and evaluation of their performance. You are expected to discuss and compare your findings and provide a reasonable conclusion based on your results. The main aim of this coursework is to assess your ability to apply the theoretical concepts covered in the module to a real-world machine learning problem and to critically analyse the performance and findings of different approaches. **Each student is expected to use only their individual dataset assigned by the module leader.** Using a different dataset will result in a 50% penalty to discourage academic dishonesty. This coursework 2 is worth 70% of the module mark.  
**Note that the ten machine learning models include the model already explained in class hours and they include support vector machine (SVM), logistic regression (LR), K-nearest neighbour (KNN), gaussian naïve bayes, Decision tree (DT), random forest (RF), adaptive boosting (ADA) , bagging, stacking, and voting classifiers.**

## Learning Outcomes

1. Evaluate and articulate the issues and challenges in machine learning, including dimensionality reduction technique, model selection, and model decision making process for real-life application.
2. Demonstrate a working knowledge of the variety of mathematical techniques normally adopted for machine learning problems, and of their application to creating effective solutions.
3. Critically evaluate the performance, limitations and future findings of a proposed solution to a machine learning problem.
4. Create solutions to machine learning problems using appropriate tools.

**Note:**

- Review the Entire Coursework 2 Sheet: Carefully read through all the details provided in this coursework specification.
- Referencing: Ensure that all sources are accurately cited using the IEEE referencing style. For guidance, consult the following links: IEEE Referencing.
- Individual Work: This coursework is an individual assignment. University policies regarding plagiarism, collusion, syndication, and cheating are strictly enforced.
- Implementation Tools: Students are permitted to use only ML libraries and jupyter notebook as the IDE for implementing this coursework. This restriction aims to prevent outsourcing or purchasing of source code. You must adhere to the concepts and tools discussed and used during class hours.

## Report Writing Structure (Total 70%)

Follow the provided report template, ensuring your report is well-organized and includes the following sections:

### Abstract (maximum of 250 words): (2%)

Summarize the key aspects of your coursework 2, including the problem, the integrated dimensionality reduction technique, models used, the dataset, and the main findings.

### 1.0 Introduction and Literature Review (6%)

Introduce the problem of integrated dimensionality reduction technique in machine learning especially for your given dataset, its importance, and the coursework 2 objectives. Discuss previous works related to integrated dimensionality reduction technique or other related reduction techniques and machine learning models with focus on your given dataset, highlighting their contributions and limitations.

### 2.0 Methodology (18%)

Detail the dataset, preprocessing steps, optimized feature selection techniques, ML models, and hyperparameter tuning and the model architecture. Provide visualizations of the model architecture and design pipeline.

#### 2.1 Data Collection and Data Preprocessing (3%)

- Explain the data collected from the UCI ML Repository dataset and ensure it is well-structured, with diverse and consistent entries. Also, present the data visualization to discuss the data distribution using any plots like scatter plot, violin plot, ridge plot, kernel distribution plot, boxen plot etc
- Perform and explain the essential preprocessing tasks, including handling missing data, normalizing features, and addressing class imbalances to prepare the dataset for model training and testing.

#### 2.2 Single and Integrated dimensionality reduction techniques (6%)

Implement the optimized single and integration of the different dimensionality reduction techniques – Principal Component Analysis, Factor Analysis and Linear Discriminant Analysis. Document the process of each of the dimensionality reduction technique and the mathematical formulas of these optimized features that contribute to model performance.

#### 2.3 ML model Selection and Optimization (5%)

Select 10 different machine learning models. For each model, apply hyperparameter tuning to enhance its performance. You must document the rationale behind the selection of models and the tuning process.

#### 2.4 Data Partitioning and Environment Setup (1.5%)

Explain the two data split method and divide the dataset into training-split ratio and cross-validation split based on the dataset size and also the environmental setup.

#### 2.5 Explain and provide visualizations of the model architecture and design pipeline. (2.5%)

### 3.0 Results and Discussion (15% marks)

- Train each of the models using the selected features from the integrated dimensionality reduction techniques. Also, train with all the entire dataset (without any feature selection). Monitor and document the training progress.
- Test the trained models on the testing set.
- Evaluate and present their performance results using the two data split method – train-test split and cross validation split with the various evaluation metrics, such as accuracy, sensitivity, specificity, precision, f1-score, ROC-AUC, confusion matrix and time. In your report, tabulate the evaluation metrics like accuracy, sensitivity, specificity, precision, f1-score, roc-auc and time for the single and integrated dimensionality reduction techniques and even without it with all the ML models.
- Also, document the learning curves, the confusion matrices and ROC-AUCs of the best ML model with the best dimensionality reduction technique.
- Discuss the impact of model performance based on the individual dimensionality reduction, the integrated techniques and even when none of this reduction technique is applied. Present and analyse the experimental results, using tables, figures, and plots in high-quality image resolution. Discuss the effectiveness of the integrated dimensionality reduction techniques and their impact on model performance.

### 4.0 Model Explainability (20%)

- Machine learning model are seen as ‘black boxes’, student should provide model interpretation by using only the result that has the best reduction technique together with the best ML model. Discuss how the SHAP values help attribute a model’s prediction to its features for a comprehensive, fair and trusted in AI decision making process by utilizing the following plots; waterfall, dependency, force, summary and dot plots. Ensure all images are saved in 600 dpi during your coding.

### 5.0 Conclusion, Limitations, and Future Work (4.5%)

Summarize your findings, discuss any limitations encountered, and suggest areas for future work or improvements. Also, briefly compared the performance result of your ML coursework 1 and coursework 2 with respect to the different comparative analysis carried out on ML models.

### 6.0 References (2.5%)

Cite all sources used, adhering to IEEE citation standards. Include a minimum of 12 relevant references.  
The three main parts of a reference are as follows:

1. Author’s name listed as first initial of first name, then full last.
2. Title of article, patent, conference paper, etc., in quotation marks.
3. Title of journal or book in italics

Each reference number should be enclosed in square brackets on the same line as the text, before any punctuation, with a space before the bracket.  
Examples of in-text citation:  
“. . .end of the line for my report \[1\].”  
“The theory was first put forward in 1987 \[2\].”  
“Scholtz \[3\] has argued. . . .” “For example, see \[4\].”  
“Several recent studies \[3, 4, 15, 22\] have suggested that. . . .”  
Reference  
\[1\] S. Bhanndahar. ECE 4321. Class Lecture, Topic: “Bluetooth can’t help you.” School of Electrical and Computer Engineering, Georgia Institute of Technology, Atlanta, GA, Jan. 9, 2008.

### Technical Writing (2%)

Adherence to the provided report template, clarity and coherence in writing, and proper formatting of figures, tables, and diagrams. The quality of plots (600dpi) and readability of labels (font size 20-25pt) will also be evaluated. Effectively communicating of ideas and demonstrating critical thinking showing a solid grasp of the subject matter.

## Assignment length

The length of the assignment should not be less than 2,500 words for the coursework to contribute towards the development of writing skills and critical thinking. Therefore, it is required of you to complete your assignments within the coursework specification as written in the assignment brief.  
The specified word counts refer to the main body of the report and also include headings, and in-text citations.  
However, kindly note that the word count does not include front cover, title page, contents page, abstract, tables, reference list, bibliography, appendices, equations or diagrams. Remember to save all images in a specific folder with high image resolution of 600dpi. Also, all tables and Figures images must be well labelled in your report.

**Font style: Times New Roman, Font Size: 11, Line spacing: 1.0**

Appendices themselves will not be marked. However, inappropriate use of appendices will be taken into consideration when awarding the final mark.

**Submission Guidelines:**

- Report Submission: Submit your report using the single-column ML coursework 2 template provided. Include detailed descriptions of your tasks and results, ensuring clarity and organization. The final submission deadline is **Week 12, December 24, 2026 by 17:00**. Late submissions will incur a penalty of up to 20 marks. Failure to submit will result in a zero mark. If you face exceptional circumstances, contact the Award Administrator and Module Leader in advance.

File Submission Format: Submit your work in a compressed .zip or .rar file containing:

- Report: A Microsoft Word document named using the format: `2023xxxxxxx_CHC6089_MLCoursework2_Report.docx`
- Experimental Files: A .zip file containing the code, graphs, model architecture, results, and diagrams. Plots/figures/images/diagrams should be saved as 600dpi, and text labels should be 20-25pt.
- Filename: `2023xxxxxxx_CHC6089_MLCoursework2_Files.zip`

**Note: Student must submit these three files: the report, all images with 600dpi each in a folder and the corresponding source code for a complete justification of the ML coursework 2 requirement.**

**Grading Criteria:**

- Implementation Accuracy: Proper execution and documentation of all required steps, including data preprocessing, model architecture, and evaluation.
- Metric Calculation: Accurate computation and clear presentation of all the necessary evaluation metrics mentioned in instruction 3.
- Report Quality: Coherent, structured, and well-referenced report writing.
- Critical Analysis: Insightful interpretation of results and discussions on the implications of your findings.
- Presentation: High-quality, legible plots and diagrams.

Note: Start your coursework early to manage the workload effectively. If you need assistance, seek help from your module leader.

Best of luck with your coursework 2!

Source: [ml-coursework-22026-2027.pdf](https://vle.zycdut.net/sites/student.zy.cdut.edu.cn/files/attachments/ml-coursework-22026-2027.pdf)
