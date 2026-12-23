---
title: "Week 11 Lecture: Unsupervised Learning"
published: 2026-12-15
publishedAt: 2026-12-15T16:25:00+08:00
description: "Finding patterns when the answers are not provided"
image: "./117118543.png"
tags: ["Unsupervised Learning", "K-Means Clustering", "Principal Component Analysis", "Interpretation"]
category: "Machine Learning"
draft: false
pinned: false
lang: en
---

## A simple question before we begin

<h3>We have 200 customer records.<br>No one has labelled any customer.</h3>

<div style="overflow-x:auto;">
  <div style="background:#E6F4F4;border-radius:16px;padding:24px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);min-width:640px;">
    <span style="color:#117B85;margin:0;"><b>Can we still discover meaningful groups?</b></span>
  </div>
</div>

## What you should be able to do

- Distinguish supervised and unsupervised learning.
- Explain K-Means: assignment, centroid updates and convergence.
- Interpret elbow and silhouette plots, including their limitations.
- Explain what PCA preserves and read a two-component plot.

## Our route through the lecture

<div style="overflow-x:auto;">
  <div style="display:flex;flex-direction:column;min-width:760px;">
    <div style="display:grid;grid-template-columns:64px 1fr;gap:20px;align-items:baseline;padding:22px 0;border-bottom:1px solid #E2E8EE;">
      <span style="color:#006D80;font-weight:700;">01</span>
      <span style="color:#18334C;margin:0;">From labels to hidden patterns</span>
    </div>
    <div style="display:grid;grid-template-columns:64px 1fr;gap:20px;align-items:baseline;padding:22px 0;border-bottom:1px solid #E2E8EE;">
      <span style="color:#006D80;font-weight:700;">02</span>
      <span style="color:#18334C;margin:0;">K-Means: mechanics and evaluation</span>
    </div>
    <div style="display:grid;grid-template-columns:64px 1fr;gap:20px;align-items:baseline;padding:22px 0;border-bottom:1px solid #E2E8EE;">
      <span style="color:#006D80;font-weight:700;">03</span>
      <span style="color:#18334C;margin:0;">A customer-segmentation example</span>
    </div>
    <div style="display:grid;grid-template-columns:64px 1fr;gap:20px;align-items:baseline;padding:22px 0;border-bottom:1px solid #E2E8EE;">
      <span style="color:#006D80;font-weight:700;">04</span>
      <span style="color:#18334C;margin:0;">PCA: reducing features without labels</span>
    </div>
    <div style="display:grid;grid-template-columns:64px 1fr;gap:20px;align-items:baseline;padding:22px 0;border-bottom:1px solid #E2E8EE;">
      <span style="color:#006D80;font-weight:700;">05</span>
      <span style="color:#18334C;margin:0;">Comparison, limitations and questions</span>
    </div>
  </div>
</div>

## Supervised vs. unsupervised learning

<div style="overflow-x:auto;">
  <div style="display:flex;flex-direction:column;gap:20px;min-width:800px;">
    <div style="display:grid;grid-template-columns:repeat(2,minmax(360px,1fr));gap:36px;">
      <div style="background:#F3F7FB;border-radius:20px;box-shadow:0 3px 10px rgba(21,41,70,.12);border-left:6px solid #3474B5;padding:28px 30px;">
        <h4 style="color:#18334C;margin:0;text-transform:uppercase;">Supervised</h4>
        <p style="color:#20384A;margin:22px 0 0;line-height:1.6;">We have input features AND a known target label.</p>
        <p style="color:#20384A;margin:22px 0 0;line-height:1.6;">Example: Predict whether a patient has CKD.</p>
      </div>
      <div style="background:#F3F7FB;border-radius:20px;box-shadow:0 3px 10px rgba(21,41,70,.12);border-left:6px solid #118284;padding:28px 30px;">
        <h4 style="color:#18334C;margin:0;text-transform:uppercase;">Unsupervised</h4>
        <p style="color:#20384A;margin:22px 0 0;line-height:1.6;">We have input features but NO target labels for the task.</p>
        <p style="color:#20384A;margin:22px 0 0;line-height:1.6;">Example: Discover groups of customers with similar behaviour.</p>
      </div>
    </div>
    <div style="background:#E6F4F4;border-radius:16px;box-shadow:0 3px 10px rgba(21,41,70,.10);padding:20px 26px;">
      <h4 style="color:#117B85;margin:0;">Class check</h4>
      <p style="color:#20384A;margin:14px 0 0;">Is predicting a known disease diagnosis supervised or unsupervised?</p>
    </div>
  </div>
</div>

## Unsupervised learning algorithms

Here is a comprehensive list of common unsupervised learning algorithms 

1. Clustering Algorithms:
    - K-Means
    - Hierarchical Clustering (Agglomerative and Divisive)
    - DBSCAN (Density-Based Spatial Clustering of Applications with Noise)
    - Mean Shift
    - Affinity Propagation
    - Spectral Clustering

2. Dimensionality Reduction Algorithms:
    - Principal Component Analysis (PCA)
    - t-Distributed Stochastic Neighbor Embedding (t-SNE)
    - Independent Component Analysis (ICA)
    - Non-Negative Matrix Factorization (NMF)
    - Autoencoders

3. Anomaly Detection Algorithms:
    - Isolation Forest
    - One-Class SVM (Support Vector Machine)
    - Local Outlier Factor (LOF)
    - Density-Based Anomaly Detection

4. Association Rule Learning Algorithms:
    - Apriori
    - FP-Growth

5. Density Estimation Algorithms:
    - Gaussian Mixture Models (GMM)
    - Kernel Density Estimation

6. Manifold Learning Algorithms:
    - Locally Linear Embedding (LLE)
    - Laplacian Eigenmaps
    - Hessian Eigenmaps
    - Diffusion Maps

7. Self-Organizing Maps (SOM)
   
8. Singular Value Decomposition (SVD)

9. Kohonen Networks

These algorithms are used for various tasks in unsupervised learning, such as clustering data points, reducing the dimensionality of feature space, detecting anomalies in data, mining association rules, estimating data density, and more.

## Unsupervised learning is more than clustering

<div style="overflow-x:auto;">
  <div style="display:grid;grid-template-columns:repeat(2,minmax(360px,1fr));gap:28px 36px;min-width:800px;">
    <div style="background:#F3F7F8;border-left:6px solid #117C83;border-radius:18px;padding:28px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#18334C;margin:0;">Clustering</h4>
      <p style="color:#20384A;margin:22px 0 0;">Find similar groups</p>
      <p style="color:#20384A;margin:22px 0 0;">Example: Customer segments</p>
    </div>
    <div style="background:#F3F7F8;border-left:6px solid #3174A1;border-radius:18px;padding:28px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#18334C;margin:0;">Dimensionality reduction</h4>
      <p style="color:#20384A;margin:22px 0 0;">Represent many features with fewer components</p>
      <p style="color:#20384A;margin:22px 0 0;">Example: PCA for visualization</p>
    </div>
    <div style="background:#F3F7F8;border-left:6px solid #117C83;border-radius:18px;padding:28px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#18334C;margin:0;">Anomaly detection</h4>
      <p style="color:#20384A;margin:22px 0 0;">Flag unusual observations</p>
      <p style="color:#20384A;margin:22px 0 0;">Example: Rare transaction patterns</p>
    </div>
    <div style="background:#F3F7F8;border-left:6px solid #3174A1;border-radius:18px;padding:28px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#18334C;margin:0;">Association discovery</h4>
      <p style="color:#20384A;margin:22px 0 0;">Find items or events that occur together</p>
      <p style="color:#20384A;margin:22px 0 0;">Example: Market basket analysis</p>
    </div>
  </div>
</div>

## Use of Clustering

<div style="overflow-x:auto;">
  <div style="display:grid;grid-template-columns:repeat(2,minmax(360px,1fr));gap:28px 36px;min-width:1000px;">
    <div style="background:#F3F7F8;border-left:6px solid #117C83;border-radius:18px;padding:28px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#18334C;margin:0;">Marketing</h4>
      <p style="color:#20384A;margin:22px 0 0;line-height:1.7;">In the field of marketing, clustering can be used to identify various customer groups with existing customer data. Based on that, customers can be provided with discounts, offers, promo codes etc.</p>
    </div>
    <div style="background:#F3F7F8;border-left:6px solid #3174A1;border-radius:18px;padding:28px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#18334C;margin:0;">Real estate</h4>
      <p style="color:#20384A;margin:22px 0 0;line-height:1.7;">Cluering can be used to understand and divide various property locations based on value and importance. Clustering algorithms can process through the data and identify various groups of property on the basis of probable price.</p>
    </div>
    <div style="background:#F3F7F8;border-left:6px solid #117C83;border-radius:18px;padding:28px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#18334C;margin:0;">BookStore and Library management:</h4>
      <p style="color:#20384A;margin:22px 0 0;line-height:1.7;">Libraries and Bookstores can use Clustering to better manage the book database. With proper book ordering, better operations can be implemented.</p>
    </div>
    <div style="background:#F3F7F8;border-left:6px solid #3174A1;border-radius:18px;padding:28px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#18334C;margin:0;">Document Analysis:</h4>
      <p style="color:#20384A;margin:22px 0 0;line-height:1.7;">Often, we need to group together various research texts and documents according to similarity. And in such cases, we don’t have any labels. Manually labelling large amounts of data is also not possible. Using clustering, the algorithm can process the text and group it into different themes.</p>
    </div>
  </div>
</div>

## What patterns do you notice

- **Definition:**

K-Means is an unsupervised machine learning algorithm used for clustering data points into k distinct groups based on similarities.

- **Clustering Objective:**

The algorithm aims to minimize the within-cluster sum of squares, making the clusters as internally similar and compact as possible.

![](img/Pasted_image_20261215165653.png)

## What is clustering trying to achieve

<h3>Similar within groups.</h3>  
<h3 style="color: #117B85">Different across groups.</h3>

<div style="overflow-x:auto;">
  <div style="background:#F3F7F8;border-radius:16px;padding:26px 32px;box-shadow:0 3px 10px rgba(21,41,70,.10);min-width:640px;">
    <span style="margin:0;">A cluster is an analytical grouping, not an automatic real-world “truth”.</span>
  </div>
</div>

## K-Means clustering

<div style="overflow-x:auto;">
  <div style="background:#F3F7F8;border-radius:16px;padding:26px 32px;box-shadow:0 3px 10px rgba(21,41,70,.10);min-width:640px;">
    <span style="margin:0;"><b>Choose k groups. Assign each point to a group centre. Update the centres. Repeat.</b></span>
  </div>
</div>

<div style="overflow-x:auto;">
  <div style="display:grid;grid-template-columns:repeat(2,minmax(360px,1fr));gap:36px 48px;min-width:900px;">
    <div style="display:grid;grid-template-columns:minmax(140px,1fr) 2fr;gap:20px;align-items:baseline;">
      <h4 style="color:#117C83;margin:0;">k</h4>
      <p style="color:#18334C;margin:0;">Number of groups we request</p>
    </div>
    <div style="display:grid;grid-template-columns:minmax(140px,1fr) 2fr;gap:20px;align-items:baseline;">
      <h4 style="color:#117C83;margin:0;">Centroid</h4>
      <p style="color:#18334C;margin:0;">The mean location of a group</p>
    </div>
    <div style="display:grid;grid-template-columns:minmax(140px,1fr) 2fr;gap:20px;align-items:baseline;">
      <h4 style="color:#117C83;margin:0;">Distance</h4>
      <p style="color:#18334C;margin:0;">Usually Euclidean distance</p>
    </div>
    <div style="display:grid;grid-template-columns:minmax(140px,1fr) 2fr;gap:20px;align-items:baseline;">
      <h4 style="color:#117C83;margin:0;">Goal</h4>
      <p style="color:#18334C;margin:0;">Make points close to their centroids</p>
    </div>
  </div>
</div>

### How it works

- **Random Initialization:** K centroids are randomly placed in the feature space.
- **Assignment Step:** Each data point is assigned to the nearest centroid, creating k clusters.
- **Update Step:** The centroids are recalculated as the mean of the data points in each cluster.
- **Iteration:** The assignment and update steps are repeated until convergence (centroids stop moving significantly).

## What do k and “centroid” mean

![](img/Pasted_image_20261215171212.png)

<div style="overflow-x:auto;">
  <div style="display:flex;flex-direction:column;gap:28px;min-width:640px;">
    <div style="background:#F3F7F8;border-left:6px solid #117C83;border-radius:18px;padding:28px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#18334C;margin:0;">k = 2</h4>
      <p style="color:#20384A;margin:22px 0 0;line-height:1.7;">We ask K-Means to form two clusters. It does not automatically know whether two is best.</p>
    </div>
    <div style="background:#F3F7F8;border-left:6px solid #E88945;border-radius:18px;padding:28px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#18334C;margin:0;">Centroid</h4>
      <p style="color:#20384A;margin:22px 0 0;line-height:1.7;">The average position of all observations currently assigned to a cluster.</p>
    </div>
  </div>
</div>

## K-Means: first, place the centroids

### Step 1 · Initialize

- Choose k = 2.
- Start with two centroid positions.
- The starting positions affect the result.

![](img/Pasted_image_20261215171427.png)

## K-Means: assign every point

### Step 2 · Assign

- Measure distance to each centroid.
- Send each point to its nearest centre.
- A colour now indicates a temporary cluster.

![](img/Pasted_image_20261215171536.png)

## K-Means: recalculate the centroids

### Step 3 · Update

- Find the mean x-coordinate within each group.
- Find the mean y-coordinate within each group.
- Move the centroid to that new mean.

![](img/Pasted_image_20261215171628.png)

## Then repeat: assign → update → assign

<div style="overflow-x:auto;">
  <div style="display:flex;align-items:stretch;gap:18px;min-width:1000px;">
    <div style="background:#F1F6F7;border-radius:18px;padding:26px 24px;box-shadow:0 3px 10px rgba(21,41,70,.10);flex:1;">
      <h4 style="color:#117C83;margin:0;">1</h4>
      <p style="color:#18334C;margin:18px 0 0;line-height:1.6;">Initialise k centroids</p>
    </div>
    <span style="color:#DB6D24;font-weight:700;align-self:center;">→</span>
    <div style="background:#F1F6F7;border-radius:18px;padding:26px 24px;box-shadow:0 3px 10px rgba(21,41,70,.10);flex:1;">
      <h4 style="color:#117C83;margin:0;">2</h4>
      <p style="color:#18334C;margin:18px 0 0;line-height:1.6;">Assign each point to the nearest centre</p>
    </div>
    <span style="color:#DB6D24;font-weight:700;align-self:center;">→</span>
    <div style="background:#F1F6F7;border-radius:18px;padding:26px 24px;box-shadow:0 3px 10px rgba(21,41,70,.10);flex:1;">
      <h4 style="color:#117C83;margin:0;">3</h4>
      <p style="color:#18334C;margin:18px 0 0;line-height:1.6;">Recalculate group means</p>
    </div>
    <span style="color:#DB6D24;font-weight:700;align-self:center;">→</span>
    <div style="background:#F1F6F7;border-radius:18px;padding:26px 24px;box-shadow:0 3px 10px rgba(21,41,70,.10);flex:1;">
      <h4 style="color:#117C83;margin:0;">4</h4>
      <p style="color:#18334C;margin:18px 0 0;line-height:1.6;">Repeat until assignments/centroids stabilise</p>
    </div>
  </div>
</div>
<br>
<div style="overflow-x:auto;">
  <div style="background:#E6F4F4;border-radius:16px;padding:20px 26px;box-shadow:0 3px 10px rgba(21,41,70,.10);min-width:640px;">
    <h4 style="color:#117B85;margin:0;">THINK</h4>
    <p style="color:#20384A;margin:14px 0 0;">Why does K-Means need to repeat the steps instead of doing them only once?</p>
  </div>
</div>

## Worked example: compute one centroid

Cluster A contains three customers:

<div style="overflow-x:auto;">
  <div style="display:grid;grid-template-columns:repeat(2,minmax(300px,1fr));gap:36px;min-width:600px;">
    <div style="background:#F2F6F7;border-radius:18px;padding:28px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <p style="color:#17324D;margin:0;">A = (1, 1)</p>
      <p style="color:#17324D;margin:22px 0 0;">B = (1, 2)</p>
      <p style="color:#17324D;margin:22px 0 0;">C = (2, 1)</p>
    </div>
    <div style="background:#F2F6F7;border-radius:18px;padding:28px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#117C83;margin:0;">New centroid</h4>
      <p style="color:#17324D;margin:22px 0 0;">x̄ = (1+1+2)/3 = 1.33</p>
      <p style="color:#17324D;margin:22px 0 0;">ȳ = (1+2+1)/3 = 1.33</p>
    </div>
  </div>
</div>
<br>
<div style="overflow-x:auto;">
  <div style="background:#E6F4F4;border-radius:16px;padding:20px 26px;box-shadow:0 3px 10px rgba(21,41,70,.10);min-width:640px;">
    <h4 style="color:#117B85;margin:0;">CHECK</h4>
    <p style="color:#20384A;margin:14px 0 0;">For D=(8,8), E=(8,9), F=(9,8), what is the new centroid?</p>
  </div>
</div>

## When does K-Means stop

<div style="overflow-x:auto;">
  <div style="display:grid;grid-template-columns:repeat(2,minmax(360px,1fr));gap:36px;min-width:700px;">
    <div style="display:flex;background:#F3F7F8;border-radius:18px;overflow:hidden;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <div style="width:6px;background:#117C83;flex-shrink:0;"></div>
      <div style="padding:26px 28px;flex:1;">
        <h4 style="color:#18334C;margin:0;">Convergence</h4>
        <p style="color:#243B4D;margin:20px 0 0;line-height:1.6;">Assignments stop changing, or centroid movement becomes very small.</p>
      </div>
    </div>
    <div style="display:flex;background:#F3F7F8;border-radius:18px;overflow:hidden;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <div style="width:6px;background:#E88945;flex-shrink:0;"></div>
      <div style="padding:26px 28px;flex:1;">
        <h4 style="color:#18334C;margin:0;">Maximum iterations</h4>
        <p style="color:#243B4D;margin:20px 0 0;line-height:1.6;">The software also sets a limit to prevent endless repetition.</p>
      </div>
    </div>
  </div>
</div>

**Important: converged does not mean “globally best clustering”.**

## What does K-Means try to minimise

<div style="overflow-x:auto;">
  <div style="background:#F3F7F8;border-radius:16px;padding:26px 32px;box-shadow:0 3px 10px rgba(21,41,70,.10);min-width:640px;">
    <span style="margin:0;"><b>Inertia = Σ  distance(point, its centroid)²</b></span>
  </div>
</div>

- Smaller inertia means points are closer to their assigned centroids.
- Inertia usually decreases as we increase k.
- Therefore, inertia alone cannot tell us the “correct” k.

<div style="overflow-x:auto;">
  <div style="background:#EBF1DE;border-radius:18px;padding:26px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);min-width:600px;">
    <p style="color:#243B4D;margin:0;line-height:1.6;">The more clusters we create, the more centroids we have, and the closer the points can be to their centroids. Therefore, inertia decreases. However, choosing too many clusters may produce meaningless groups. This is why we use the Elbow Method to identify a reasonable number of clusters instead of simply choosing the lowest inertia</p>
  </div>
</div>

## Why scaling matters before K-Means

<div style="overflow-x:auto;">
  <div style="display:grid;grid-template-columns:repeat(2,minmax(380px,1fr));gap:36px;min-width:700px;">
    <div style="display:flex;background:#F3F7F8;border-radius:18px;overflow:hidden;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <div style="width:6px;background:#E88945;flex-shrink:0;"></div>
      <div style="padding:26px 28px;flex:1;">
        <h4 style="color:#17324D;margin:0;">Without scaling</h4>
        <p style="color:#243B4D;margin:20px 0 0;line-height:1.6;">Annual income: 20,000–100,000</p>
        <p style="color:#243B4D;margin:10px 0 0;line-height:1.6;">Spending score: 1–100</p>
        <p style="color:#243B4D;margin:44px 0 0;line-height:1.6;">Income may dominate Euclidean distance.</p>
      </div>
    </div>
    <div style="display:flex;background:#F3F7F8;border-radius:18px;overflow:hidden;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <div style="width:6px;background:#117C83;flex-shrink:0;"></div>
      <div style="padding:26px 28px;flex:1;">
        <h4 style="color:#17324D;margin:0;">After scaling</h4>
        <p style="color:#243B4D;margin:20px 0 0;line-height:1.6;">Income and spending are brought to comparable scales.</p>
        <p style="color:#243B4D;margin:44px 0 0;line-height:1.6;">Both features can contribute to distance.</p>
      </div>
    </div>
  </div>
</div>

**Practical rule: decide how each feature should influence “similarity”.**

## Choosing k: the elbow method

### Model Selection · Elbow

- Fit K-Means for several k values.
- Plot inertia against k.
- Look for a bend where improvement slows.

![](img/Pasted_image_20261215173132.png)

## Choosing k: the silhouette score

### Model Selection · Silhouette

- Measures compactness and separation together.
- Ranges from −1 to 1.
- Higher values usually indicate clearer clusters.

![](img/Pasted_image_20261215173232.png)

## Elbow vs. silhouette: what do we conclude

<div style="overflow-x:auto;">
  <div style="display:grid;grid-template-columns:repeat(2,minmax(400px,1fr));gap:36px;min-width:820px;">
    <div style="display:flex;background:#F3F7F8;border-radius:18px;overflow:hidden;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <div style="width:6px;background:#117C83;flex-shrink:0;"></div>
      <div style="padding:26px 28px;flex:1;">
        <h4 style="color:#17324D;margin:0;">Elbow</h4>
        <p style="color:#243B4D;margin:20px 0 0;line-height:1.6;">Question: When does adding more clusters stop helping much?</p>
        <p style="color:#243B4D;margin:44px 0 0;line-height:1.6;">Look for a meaningful bend in inertia.</p>
      </div>
    </div>
    <div style="display:flex;background:#F3F7F8;border-radius:18px;overflow:hidden;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <div style="width:6px;background:#3174A1;flex-shrink:0;"></div>
      <div style="padding:26px 28px;flex:1;">
        <h4 style="color:#17324D;margin:0;">Silhouette</h4>
        <p style="color:#243B4D;margin:20px 0 0;line-height:1.6;">Question: How compact and separated are the resulting groups?</p>
        <p style="color:#243B4D;margin:44px 0 0;line-height:1.6;">Prefer a high score, then check interpretability.</p>
      </div>
    </div>
  </div>
</div>

**Use diagnostics AND domain understanding. No plot guarantees the true number of groups.**

## Customer segmentation: start with no labels

### Illustrate Business Case

- Two variables: annual income and spending score.
- Each point represents one customer.
- The dataset has no predefined customer groups.

![](img/Pasted_image_20261215173608.png)

## Customer segmentation after K-Means

### Result · K = 5

- K-Means creates five numerical clusters.
- An X marks the centre of a cluster.
- We interpret the clusters after the algorithm finishes.

![](img/Pasted_image_20261215173711.png)

## From clusters to useful decisions

<div style="overflow-x:auto;">
  <div style="display:grid;grid-template-columns:repeat(2,minmax(300px,1fr));gap:36px;min-width:750px;">
    <div style="display:flex;background:#F3F7F8;border-radius:18px;overflow:hidden;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <div style="width:6px;background:#117C83;flex-shrink:0;"></div>
      <div style="padding:26px 28px;flex:1;">
        <h4 style="color:#17324D;margin:0;">High spending · high income</h4>
        <p style="color:#243B4D;margin:20px 0 0;line-height:1.6;">Potential premium offerings</p>
      </div>
    </div>
    <div style="display:flex;background:#F3F7F8;border-radius:18px;overflow:hidden;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <div style="width:6px;background:#E88945;flex-shrink:0;"></div>
      <div style="padding:26px 28px;flex:1;">
        <h4 style="color:#17324D;margin:0;">High spending · low income</h4>
        <p style="color:#243B4D;margin:20px 0 0;line-height:1.6;">Value-conscious frequent purchasers</p>
      </div>
    </div>
    <div style="display:flex;background:#F3F7F8;border-radius:18px;overflow:hidden;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <div style="width:6px;background:#3174A1;flex-shrink:0;"></div>
      <div style="padding:26px 28px;flex:1;">
        <h4 style="color:#17324D;margin:0;">Low spending · high income</h4>
        <p style="color:#243B4D;margin:20px 0 0;line-height:1.6;">Opportunity for targeted engagement</p>
      </div>
    </div>
    <div style="display:flex;background:#F3F7F8;border-radius:18px;overflow:hidden;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <div style="width:6px;background:#54906E;flex-shrink:0;"></div>
      <div style="padding:26px 28px;flex:1;">
        <h4 style="color:#17324D;margin:0;">Low spending · low income</h4>
        <p style="color:#243B4D;margin:20px 0 0;line-height:1.6;">Budget-oriented promotions</p>
      </div>
    </div>
  </div>
</div>

<span style="color: #6E7E8C">These are possible business interpretations, not verified customer identities.</span>

## When K-Means can mislead us

![](img/Pasted_image_20261215173927.png)

**K-Means favours compact, roughly round groups. Curved shapes are more difficult.**

## Quick check: K-Means

<div style="overflow-x:auto;">
  <div style="display:flex;flex-direction:column;min-width:700px;">
    <div style="display:grid;grid-template-columns:64px 1fr;gap:20px;align-items:baseline;padding:22px 0;border-bottom:1px solid #E2E8EE;">
      <span style="color:#006D80;font-weight:700;">01</span>
      <span style="color:#18334C;margin:0;">What does k represent?</span>
    </div>
    <div style="display:grid;grid-template-columns:64px 1fr;gap:20px;align-items:baseline;padding:22px 0;border-bottom:1px solid #E2E8EE;">
      <span style="color:#006D80;font-weight:700;">02</span>
      <span style="color:#18334C;margin:0;">What is a centroid?</span>
    </div>
    <div style="display:grid;grid-template-columns:64px 1fr;gap:20px;align-items:baseline;padding:22px 0;border-bottom:1px solid #E2E8EE;">
      <span style="color:#006D80;font-weight:700;">03</span>
      <span style="color:#18334C;margin:0;">Why scale income and spending?</span>
    </div>
  </div>
</div>

## Practical Session - K-Means Clustering

Mall Customer Data: Implementation of K-Means in Python

Mall Customer data is an interesting dataset that has hypothetical customer data. It puts you in the shoes of the owner of a supermarket. You have customer data, and on this basis of the data, you have to divide the customers into various groups.  
Dataset link: https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python

The data includes the following features: 

1. Customer ID
2. Customer Gender
3. Customer Age
4. Annual Income of the customer (in Thousand Dollars)
5. Spending score of the customer (based on customer behaviour and spending nature)

The data has 200 entries, that is data from 200 customers.

## Clustering groups observations. PCA compresses features.

<div style="overflow-x:auto;">
  <div style="display:flex;flex-direction:column;gap:36px;min-width:720px;">
    <div style="background:#EDF5F5;border-radius:18px;padding:34px 36px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h3 style="color:#17324D;margin:0;font-weight:700;">K-Means: “Which points belong together?”</h3>
    </div>
    <div style="background:#F3F6F7;border-radius:18px;padding:34px 36px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h3 style="color:#117C83;margin:0;font-weight:700;">PCA: “How can we represent the same data in fewer dimensions?”</h3>
    </div>
  </div>
</div>

## Why reduce dimensions

### An Iris Flower Has Four Measurements

<div style="overflow-x:auto;">
  <div style="display:grid;grid-template-columns:repeat(2,minmax(300px,1fr));gap:36px;min-width:700px;">
    <div style="display:flex;background:#F3F7F8;border-radius:18px;overflow:hidden;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <div style="width:6px;background:#117C83;flex-shrink:0;"></div>
      <div style="padding:24px 28px;flex:1;">
        <h4 style="color:#17324D;margin:0;">Sepal length</h4>
        <p style="color:#243B4D;margin:18px 0 0;line-height:1.6;">One original numerical feature (cm).</p>
      </div>
    </div>
    <div style="display:flex;background:#F3F7F8;border-radius:18px;overflow:hidden;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <div style="width:6px;background:#3174A1;flex-shrink:0;"></div>
      <div style="padding:24px 28px;flex:1;">
        <h4 style="color:#17324D;margin:0;">Sepal width</h4>
        <p style="color:#243B4D;margin:18px 0 0;line-height:1.6;">One original numerical feature (cm).</p>
      </div>
    </div>
    <div style="display:flex;background:#F3F7F8;border-radius:18px;overflow:hidden;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <div style="width:6px;background:#117C83;flex-shrink:0;"></div>
      <div style="padding:24px 28px;flex:1;">
        <h4 style="color:#17324D;margin:0;">Petal length</h4>
        <p style="color:#243B4D;margin:18px 0 0;line-height:1.6;">One original numerical feature (cm).</p>
      </div>
    </div>
    <div style="display:flex;background:#F3F7F8;border-radius:18px;overflow:hidden;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <div style="width:6px;background:#3174A1;flex-shrink:0;"></div>
      <div style="padding:24px 28px;flex:1;">
        <h4 style="color:#17324D;margin:0;">Petal width</h4>
        <p style="color:#243B4D;margin:18px 0 0;line-height:1.6;">One original numerical feature (cm).</p>
      </div>
    </div>
  </div>
</div>
<br>
<div style="overflow-x:auto;">
  <div style="background:#E6F4F4;border-radius:16px;padding:22px 28px;box-shadow:0 3px 10px rgba(21,41,70,.10);min-width:640px;">
    <h4 style="color:#20384A;margin:0;">Can we see most of the variation on a 2D graph?</h4>
  </div>
</div>

## PCA searches for directions with high variance

![](img/Pasted_image_20261215175020.png)

<div style="overflow-x:auto;">
  <div style="display:flex;flex-direction:column;gap:32px;min-width:480px;max-width:592px;">
    <div style="display:flex;background:#F3F7F8;border-radius:18px;overflow:hidden;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <div style="width:6px;background:#E88945;flex-shrink:0;"></div>
      <div style="padding:26px 28px;flex:1;">
        <h4 style="color:#17324D;margin:0;">PC1</h4>
        <p style="color:#243B4D;margin:18px 0 0;line-height:1.6;">The direction along which these observations vary the most.</p>
      </div>
    </div>
    <div style="display:flex;background:#F3F7F8;border-radius:18px;overflow:hidden;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <div style="width:6px;background:#3174A1;flex-shrink:0;"></div>
      <div style="padding:26px 28px;flex:1;">
        <h4 style="color:#17324D;margin:0;">PC2</h4>
        <p style="color:#243B4D;margin:18px 0 0;line-height:1.6;">The next direction, perpendicular to PC1, capturing remaining variation.</p>
      </div>
    </div>
  </div>
</div>

## The PCA workflow in plain language

<div style="overflow-x:auto;">
  <div style="display:flex;flex-direction:column;gap:30px;min-width:720px;">
    <div style="display:grid;grid-template-columns:280px 1fr;gap:24px;align-items:center;background:#F1F6F7;border-radius:16px;padding:24px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#117C83;margin:0;font-weight:700;">1. Prepare</h4>
      <p style="color:#17324D;margin:0;line-height:1.6;">Select numerical features; handle missing data.</p>
    </div>
    <div style="display:grid;grid-template-columns:280px 1fr;gap:24px;align-items:center;background:#F6F8F9;border-radius:16px;padding:24px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#117C83;margin:0;font-weight:700;">2. Scale</h4>
      <p style="color:#17324D;margin:0;line-height:1.6;">Standardise where feature units differ.</p>
    </div>
    <div style="display:grid;grid-template-columns:280px 1fr;gap:24px;align-items:center;background:#F1F6F7;border-radius:16px;padding:24px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#117C83;margin:0;font-weight:700;">3. Fit PCA</h4>
      <p style="color:#17324D;margin:0;line-height:1.6;">Find directions explaining variation.</p>
    </div>
    <div style="display:grid;grid-template-columns:280px 1fr;gap:24px;align-items:center;background:#F6F8F9;border-radius:16px;padding:24px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#117C83;margin:0;font-weight:700;">4. Project</h4>
      <p style="color:#17324D;margin:0;line-height:1.6;">Represent each observation using chosen PCs.</p>
    </div>
  </div>
</div>

## How many principal components should we keep

### Explained Variance

- Each PC captures a portion of total variance.
- Cumulative variance adds those portions.
- For standardised Iris data, two PCs retain about 95.8%.

![](img/Pasted_image_20261215175408.png)

## Iris: four measurements become two components

<div style="overflow-x:auto;">
  <div style="display:flex;align-items:center;gap:30px;min-width:640px;">
    <div style="background:#F1F6F7;border-radius:18px;padding:28px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);flex:1;">
      <h4 style="color:#17324D;margin:0;">Original features</h4><br>
      <span style="color:#17324D;margin:26px 0 0;line-height:1.6;">Sepal length</span><br>
      <span style="color:#17324D;margin:14px 0 0;line-height:1.6;">Sepal width</span><br>
      <span style="color:#17324D;margin:14px 0 0;line-height:1.6;">Petal length</span><br>
      <span style="color:#17324D;margin:14px 0 0;line-height:1.6;">Petal width</span>
    </div>
    <span style="color:#006080;font-weight:700;font-size:1.6rem;flex-shrink:0;">→</span>
    <div style="background:#EAF4F3;border-radius:18px;padding:28px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);flex:1;">
      <h4 style="color:#17324D;margin:0;">New representation</h4><br>
      <span style="color:#17324D;margin:26px 0 0;line-height:1.6;">Principal Component 1</span><br>
      <span style="color:#17324D;margin:14px 0 0;line-height:1.6;">Principal Component 2</span>
    </div>
  </div>
</div>

<span style="color: #117C83"><b>PCA does not use the flower species labels when finding these components.</b></span>

## Iris after PCA: a two-dimensional view

![](img/Pasted_image_20261215175726.png)

### Read the Plot

- Each dot: one flower.
- X and Y: new PCA components.
- Colours: known species, added only to interpret the plot.

## K-Means and PCA: different outputs

|              | K-MEANS                        | PCA                           |
| ------------ | ------------------------------ | ----------------------------- |
| Main task    | Group observations             | Reduce feature dimensions     |
| Input        | Unlabelled feature vectors     | Unlabelled numerical features |
| Output       | Cluster membership + centroids | Principal component scores    |
| Key choice   | Number of clusters k           | Number of components          |
| Typical plot | Cluster scatter plot           | PC1 versus PC2                |

## Can we use PCA before K-Means

<div style="overflow-x:auto;">
  <div style="display:flex;align-items:stretch;gap:18px;min-width:1080px;">
    <div style="background:#F0F6F6;border-radius:18px;padding:28px 24px;box-shadow:0 3px 10px rgba(21,41,70,.10);flex:1;text-align:center;">
      <h4 style="color:#117C83;margin:0;">Standardise</h4>
      <p style="color:#17324D;margin:34px 0 0;line-height:1.6;">Comparable feature scales</p>
    </div>
    <span style="color:#E68033;font-weight:700;font-size:1.6rem;align-self:center;flex-shrink:0;">→</span>
    <div style="background:#F0F6F6;border-radius:18px;padding:28px 24px;box-shadow:0 3px 10px rgba(21,41,70,.10);flex:1;text-align:center;">
      <h4 style="color:#117C83;margin:0;">PCA</h4>
      <p style="color:#17324D;margin:34px 0 0;line-height:1.6;">Reduce many features to selected PCs</p>
    </div>
    <span style="color:#E68033;font-weight:700;font-size:1.6rem;align-self:center;flex-shrink:0;">→</span>
    <div style="background:#F0F6F6;border-radius:18px;padding:28px 24px;box-shadow:0 3px 10px rgba(21,41,70,.10);flex:1;text-align:center;">
      <h4 style="color:#117C83;margin:0;">K-Means</h4>
      <p style="color:#17324D;margin:34px 0 0;line-height:1.6;">Cluster points in that reduced space</p>
    </div>
    <span style="color:#E68033;font-weight:700;font-size:1.6rem;align-self:center;flex-shrink:0;">→</span>
    <div style="background:#F2F4F6;border-radius:18px;padding:28px 24px;box-shadow:0 3px 10px rgba(21,41,70,.10);flex:1;text-align:center;">
      <h4 style="color:#117C83;margin:0;">Interpret</h4>
      <p style="color:#17324D;margin:34px 0 0;line-height:1.6;">Inspect clusters and original variables</p>
    </div>
  </div>
</div>
<br>
<div style="overflow-x:auto;">
  <div style="background:#E6F4F4;border-radius:16px;padding:22px 28px;box-shadow:0 3px 10px rgba(21,41,70,.10);min-width:640px;">
    <span style="color:#20384A;margin:0;">This may help with high-dimensional data, but must be evaluated against clustering without PCA.</span>
  </div>
</div>

## Four mistakes to avoid

<div style="overflow-x:auto;">
  <div style="display:grid;grid-template-columns:repeat(2,minmax(360px,1fr));gap:36px;min-width:750px;">
    <div style="display:flex;background:#F3F7F8;border-radius:18px;overflow:hidden;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <div style="width:6px;background:#CC695F;flex-shrink:0;"></div>
      <div style="padding:26px 28px;flex:1;">
        <h4 style="color:#17324D;margin:0;">KNN ≠ K-Means</h4>
        <p style="color:#243B4D;margin:20px 0 0;line-height:1.6;">KNN uses labelled training examples; K-Means groups unlabeled points.</p>
      </div>
    </div>
    <div style="display:flex;background:#F3F7F8;border-radius:18px;overflow:hidden;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <div style="width:6px;background:#117C83;flex-shrink:0;"></div>
      <div style="padding:26px 28px;flex:1;">
        <h4 style="color:#17324D;margin:0;">Lowest inertia ≠ best k</h4>
        <p style="color:#243B4D;margin:20px 0 0;line-height:1.6;">Inertia falls as k grows; use additional reasoning.</p>
      </div>
    </div>
    <div style="display:flex;background:#F3F7F8;border-radius:18px;overflow:hidden;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <div style="width:6px;background:#117C83;flex-shrink:0;"></div>
      <div style="padding:26px 28px;flex:1;">
        <h4 style="color:#17324D;margin:0;">PCA ≠ feature selection</h4>
        <p style="color:#243B4D;margin:20px 0 0;line-height:1.6;">A PC combines original features; it is not simply one original feature.</p>
      </div>
    </div>
    <div style="display:flex;background:#F3F7F8;border-radius:18px;overflow:hidden;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <div style="width:6px;background:#CC695F;flex-shrink:0;"></div>
      <div style="padding:26px 28px;flex:1;">
        <h4 style="color:#17324D;margin:0;">A cluster ≠ diagnosis</h4>
        <p style="color:#243B4D;margin:20px 0 0;line-height:1.6;">Cluster IDs should not be interpreted as known clinical labels.</p>
      </div>
    </div>
  </div>
</div>

## Final check: which method would you choose?

<div style="overflow-x:auto;">
  <div style="display:flex;flex-direction:column;min-width:700px;">
    <div style="display:grid;grid-template-columns:64px 1fr;gap:20px;align-items:baseline;padding:22px 0;border-bottom:1px solid #E2E8EE;">
      <span style="color:#006D80;font-weight:700;">01</span>
      <h4 style="color:#18334C;margin:0;">A supermarket wants to discover customer groups.</h4>
    </div>
    <div style="display:grid;grid-template-columns:64px 1fr;gap:20px;align-items:baseline;padding:22px 0;border-bottom:1px solid #E2E8EE;">
      <span style="color:#006D80;font-weight:700;">02</span>
      <h4 style="color:#18334C;margin:0;">A researcher wants 2D visualisation of 40 numerical measurements.</h4>
    </div>
    <div style="display:grid;grid-template-columns:64px 1fr;gap:20px;align-items:baseline;padding:22px 0;border-bottom:1px solid #E2E8EE;">
      <span style="color:#006D80;font-weight:700;">03</span>
      <h4 style="color:#18334C;margin:0;">A doctor has labelled examples and wants to predict CKD.</h4>
    </div>
    <div style="display:grid;grid-template-columns:64px 1fr;gap:20px;align-items:baseline;padding:22px 0;border-bottom:1px solid #E2E8EE;">
      <span style="color:#006D80;font-weight:700;">04</span>
      <h4 style="color:#18334C;margin:0;">A data scientist wants to cluster 100-dimensional vectors.</h4>
    </div>
  </div>
</div>

## Three things to remember

<div style="overflow-x:auto;">
  <div style="display:flex;flex-direction:column;min-width:850px;">
    <div style="display:grid;grid-template-columns:50px 200px 1fr;gap:24px;align-items:center;padding:26px 0;border-bottom:1px solid #E0E8EB;">
      <span style="color:#005580;font-weight:700;">01</span>
      <h4 style="color:#17324D;margin:0;font-weight:700;">No labels</h4>
      <p style="color:#243B4D;margin:0;line-height:1.6;">Unsupervised learning searches for patterns without target labels.</p>
    </div>
    <div style="display:grid;grid-template-columns:50px 200px 1fr;gap:24px;align-items:center;padding:26px 0;border-bottom:1px solid #E0E8EB;">
      <span style="color:#005580;font-weight:700;">02</span>
      <h4 style="color:#17324D;margin:0;font-weight:700;">K-Means groups</h4>
      <p style="color:#243B4D;margin:0;line-height:1.6;">It assigns points to nearby centroids and updates their means.</p>
    </div>
    <div style="display:grid;grid-template-columns:50px 200px 1fr;gap:24px;align-items:center;padding:26px 0;border-bottom:1px solid #E0E8EB;">
      <span style="color:#005580;font-weight:700;">03</span>
      <h4 style="color:#17324D;margin:0;font-weight:700;">PCA compresses</h4>
      <p style="color:#243B4D;margin:0;line-height:1.6;">It represents variables with fewer components that preserve variation.</p>
    </div>
  </div>
</div>

Source: [unsupervisedlearning.pptx](https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Fvle.zycdut.net%2Fsites%2Fstudent.zy.cdut.edu.cn%2Ffiles%2Fattachments%2Funsupervisedlearning.pptx&wdOrigin=BROWSELINK)
