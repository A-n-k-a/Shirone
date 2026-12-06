---
title: "Week 9 Lecture: Introduction to Linear Regression"
published: 2026-12-01
publishedAt: 2026-12-01T16:25:00+08:00
description: "Introduction to Linear Regression"
image: "./84046594.jpg"
tags: ["Supervised Learning", "Predicting Numerical Values"]
category: "Machine Learning"
draft: false
pinned: false
lang: en
---

## What you will be able to do

<div style="overflow-x:auto;">
  <div style="display:grid;grid-template-columns:repeat(2,minmax(330px,1fr));gap:24px 32px;min-width:760px;">
    <div style="background:#F3F7FB;border-left:6px solid #0F9591;border-radius:18px;padding:22px 26px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="display:flex;align-items:baseline;gap:18px;color:#152946;margin:0;">
        <span style="color:#0F9591;font-weight:700;">01</span>
        <span>Explain</span>
      </h4>
      <p style="color:#293747;margin:14px 0 0;">Describe regression as supervised learning for numerical targets.</p>
    </div>
    <div style="background:#F3F7FB;border-left:6px solid #1E6AB0;border-radius:18px;padding:22px 26px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="display:flex;align-items:baseline;gap:18px;color:#152946;margin:0;">
        <span style="color:#1E6AB0;font-weight:700;">02</span>
        <span>Recognize</span>
      </h4>
      <p style="color:#293747;margin:14px 0 0;">Tell simple, multiple, polynomial, logarithmic and exponential models apart.</p>
    </div>
    <div style="background:#F3F7FB;border-left:6px solid #E38047;border-radius:18px;padding:22px 26px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="display:flex;align-items:baseline;gap:18px;color:#152946;margin:0;">
        <span style="color:#E38047;font-weight:700;">03</span>
        <span>Evaluate</span>
      </h4>
      <p style="color:#293747;margin:14px 0 0;">Understand MAE, MSE, RMSE and R<sup>2</sup>, and what their values mean.</p>
    </div>
    <div style="background:#F3F7FB;border-left:6px solid #6B59B6;border-radius:18px;padding:22px 26px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="display:flex;align-items:baseline;gap:18px;color:#152946;margin:0;">
        <span style="color:#6B59B6;font-weight:700;">04</span>
        <span>Apply</span>
      </h4>
      <p style="color:#293747;margin:14px 0 0;">Follow train-test splitting, cross-validation and a Python example.</p>
    </div>
  </div>
</div>

## Today’s learning route

<div style="overflow-x:auto;">
  <div style="display:flex;flex-direction:column;gap:20px;min-width:640px;">
    <div style="background:#F3F7FB;border-left:6px solid #0F9591;border-radius:18px;padding:22px 26px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="display:flex;align-items:baseline;gap:16px;color:#152946;margin:0;">
        <span style="font-weight:700;">01</span>
        <span>Regression basics</span>
      </h4>
      <p style="color:#293747;margin:10px 0 0;">Target variables, features, everyday examples</p>
    </div>
    <div style="background:#F3F7FB;border-left:6px solid #1E6AB0;border-radius:18px;padding:22px 26px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="display:flex;align-items:baseline;gap:16px;color:#152946;margin:0;">
        <span style="font-weight:700;">02</span>
        <span>Model families</span>
      </h4>
      <p style="color:#293747;margin:10px 0 0;">Linear, multiple, polynomial and nonlinear forms</p>
    </div>
    <div style="background:#F3F7FB;border-left:6px solid #E38047;border-radius:18px;padding:22px 26px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="display:flex;align-items:baseline;gap:16px;color:#152946;margin:0;">
        <span style="font-weight:700;">03</span>
        <span>Model quality</span>
      </h4>
      <p style="color:#293747;margin:10px 0 0;">Residuals, MAE, MSE, RMSE and R<sup>2</sup></p>
    </div>
    <div style="background:#F3F7FB;border-left:6px solid #6B59B6;border-radius:18px;padding:22px 26px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="display:flex;align-items:baseline;gap:16px;color:#152946;margin:0;">
        <span style="font-weight:700;">04</span>
        <span>Python practical</span>
      </h4>
      <p style="color:#293747;margin:10px 0 0;">Train, predict, evaluate and reflect</p>
    </div>
  </div>
</div>

## What is regression?

<h3>A model that predicts a number.</h3>
<span style="color: #6F8193">It learns from examples where the correct numerical answer is already known.</span>

<div style="overflow-x:auto;">
  <div style="display:grid;grid-template-columns:repeat(3,minmax(280px,1fr));gap:32px;min-width:900px;">
    <div style="background:#F3F7FB;border-radius:18px;padding:26px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <div style="color:#0F9591;text-transform:uppercase;font-weight:600;font-size:0.85rem;letter-spacing:.04em;">Input</div>
      <h4 style="color:#152946;margin:14px 0 0;">House size = 100 m<sup>2</sup></h4>
    </div>
    <div style="background:#E6F6F5;border-radius:18px;padding:26px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <div style="color:#0F9591;text-transform:uppercase;font-weight:600;font-size:0.85rem;letter-spacing:.04em;">Model</div>
      <h4 style="color:#152946;margin:14px 0 0;">Learns a relationship</h4>
    </div>
    <div style="background:#F3F7FB;border-radius:18px;padding:26px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <div style="color:#0F9591;text-transform:uppercase;font-weight:600;font-size:0.85rem;letter-spacing:.04em;">Output</div>
      <h4 style="color:#152946;margin:14px 0 0;">Estimated house price</h4>
    </div>
  </div>
</div>

## Regression vs classification

<div style="overflow-x:auto;">
  <div style="display:grid;grid-template-columns:repeat(2,minmax(360px,1fr));gap:36px;min-width:800px;">
    <div style="background:#F3F7FB;border-left:6px solid #1E6AB0;border-radius:18px;padding:28px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#152946;margin:0;text-transform:uppercase;">Classification</h4>
      <p style="color:#293747;margin:22px 0 0;">Predict a category</p>
      <p style="color:#293747;margin:0 0 0;">Example: CKD vs non-CKD</p>
      <p style="color:#293747;margin:0 0 0;">Output: class label</p>
    </div>
    <div style="background:#F3F7FB;border-left:6px solid #0F9591;border-radius:18px;padding:28px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#152946;margin:0;text-transform:uppercase;">Regression</h4>
      <p style="color:#293747;margin:22px 0 0;">Predict a numerical value</p>
      <p style="color:#293747;margin:0 0 0;">Example: house price or medical cost</p>
      <p style="color:#293747;margin:0 0 0;">Output: continuous number</p>
    </div>
  </div>
</div>

<center><b>Both are supervised learning, but their targets are different.</b></center>

## Features and target: what goes into a model

<div style="overflow-x:auto;">
  <div style="display:grid;grid-template-columns:repeat(2,minmax(360px,1fr));gap:36px;min-width:800px;">
    <div style="background:#F3F7FB;border-left:6px solid #1E6AB0;border-radius:18px;padding:28px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#152946;margin:0;text-transform:uppercase;">Input features (X)</h4>
      <p style="color:#293747;margin:22px 0 0;">House size</p>
      <p style="color:#293747;margin:0 0 0;">Number of bedrooms</p>
      <p style="color:#293747;margin:0 0 0;">Age of the property</p>
    </div>
    <div style="background:#F3F7FB;border-left:6px solid #0F9591;border-radius:18px;padding:28px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#152946;margin:0;text-transform:uppercase;">Target (y)</h4>
      <p style="color:#293747;margin:22px 0 0;">House price</p>
      <br>
      <p style="color:#293747;margin:0 0 0;">The number we want to predict</p>
    </div>
  </div>
</div>

<center><span style="color: #6F8193">Independent variables → Dependent variable</span></center>

## Regression in everyday life

<div style="overflow-x:auto;">
  <div style="display:grid;grid-template-columns:repeat(3,minmax(300px,1fr));gap:28px 32px;min-width:1000px;">
    <div style="background:#F3F7FB;border-left:6px solid #1E6AB0;border-radius:18px;padding:26px 28px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#152946;margin:0;">Real estate</h4>
      <p style="color:#293747;margin:18px 0 0;">Price from size, location and amenities</p>
    </div>
    <div style="background:#F3F7FB;border-left:6px solid #0F9591;border-radius:18px;padding:26px 28px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#152946;margin:0;">Business</h4>
      <p style="color:#293747;margin:18px 0 0;">Sales forecasts using seasonal patterns</p>
    </div>
    <div style="background:#F3F7FB;border-left:6px solid #E38047;border-radius:18px;padding:26px 28px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#152946;margin:0;">Finance</h4>
      <p style="color:#293747;margin:18px 0 0;">Revenue forecasting; analysis of stock prices</p>
    </div>
    <div style="background:#F3F7FB;border-left:6px solid #6B59B6;border-radius:18px;padding:26px 28px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#152946;margin:0;">Healthcare</h4>
      <p style="color:#293747;margin:18px 0 0;">Recovery time or medical cost</p>
    </div>
    <div style="background:#F3F7FB;border-left:6px solid #1E6AB0;border-radius:18px;padding:26px 28px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#152946;margin:0;">Environment</h4>
      <p style="color:#293747;margin:18px 0 0;">Temperature and pollution forecasts</p>
    </div>
    <div style="background:#F3F7FB;border-left:6px solid #0F9591;border-radius:18px;padding:26px 28px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#152946;margin:0;">Transport</h4>
      <p style="color:#293747;margin:18px 0 0;">Car fuel economy from engine and weight</p>
    </div>
  </div>
</div>

## 01. Simple Linear Regression

<span style="color: #6F8193">One input feature, one numerical outcome.</span>

### Simple linear regression finds a straight line

- One input feature x
- A straight-line prediction
- Learned from observed examples

![](img/Pasted_image_20261203150938.png)

### The equation: understand the parts

$$
\hat{y} = b_0 + b_1x
$$

<div style="overflow-x:auto;">
  <div style="display:grid;grid-template-columns:repeat(2,minmax(260px,1fr));gap:28px 36px;min-width:100px;">
    <div style="background:#F3F7FB;border-left:6px solid #1E6AB0;border-radius:18px;padding:24px 28px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#152946;margin:0;">ŷ</h4>
      <p style="color:#293747;margin:14px 0 0;">Predicted target</p>
    </div>
    <div style="background:#F3F7FB;border-left:6px solid #0F9591;border-radius:18px;padding:24px 28px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#152946;margin:0;">x</h4>
      <p style="color:#293747;margin:14px 0 0;">Input feature</p>
    </div>
    <div style="background:#F3F7FB;border-left:6px solid #E38047;border-radius:18px;padding:24px 28px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#152946;margin:0;">b<sub>0</sub></h4>
      <p style="color:#293747;margin:14px 0 0;">Intercept: prediction at x = 0</p>
    </div>
    <div style="background:#F3F7FB;border-left:6px solid #6B59B6;border-radius:18px;padding:24px 28px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#152946;margin:0;">b<sub>1</sub></h4>
      <p style="color:#293747;margin:14px 0 0;">Slope: change per +1 in x</p>
    </div>
  </div>
</div>

### Worked example: predict house price

<span style="color: #6F8193">Assume the model learns:</span>  
<h4>Predicted price = 50 + 2 × (size in m²)</h4>

<div style="overflow-x:auto;">
  <div style="display:grid;grid-template-columns:minmax(260px,1fr) minmax(600px,2fr);gap:32px;min-width:800px;">
    <div style="background:#F3F7FB;border-left:6px solid #1E6AB0;border-radius:18px;padding:24px 28px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#152946;margin:0;">75 m<sup>2</sup></h4>
      <p style="color:#293747;margin:18px 0 0;">Predicted price = 200 units</p>
    </div>
    <div style="background:#F3F7FB;border-left:6px solid #C0504D;border-radius:18px;padding:24px 28px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <p style="color:#293747;margin:0;line-height:1.7;">The number 50 is called the intercept. It is the starting value of our prediction equation. The number 2 is the slope, which tells us how much the predicted price increases for every additional square metre. These values are learned by the model from historical house prices.</p>
    </div>
  </div>
</div>

### Why do predictions have errors

- Real observations rarely lie exactly on the line
- Residual = actual value − predicted value
- The vertical gaps are residuals

![](img/Pasted_image_20261203152304.png)

### How is the best-fit line chosen

<h4>Least squares</h4>  
<span style="color: #6F8193">Fit b₀ and b₁ to make the total squared prediction errors as small as possible.</span>

<div style="overflow-x:auto;">
  <div style="display:grid;grid-template-columns:repeat(3,minmax(300px,1fr));gap:32px;min-width:1000px;">
    <div style="background:#F3F7FB;border-left:6px solid #1E6AB0;border-radius:18px;padding:24px 28px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="display:flex;align-items:baseline;gap:14px;color:#152946;margin:0;">
        <span style="font-weight:700;">1</span>
        <span>Predict</span>
      </h4>
      <p style="color:#293747;margin:18px 0 0;">Use the current line to estimate each target.</p>
    </div>
    <div style="background:#F3F7FB;border-left:6px solid #0F9591;border-radius:18px;padding:24px 28px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="display:flex;align-items:baseline;gap:14px;color:#152946;margin:0;">
        <span style="font-weight:700;">2</span>
        <span>Measure</span>
      </h4>
      <p style="color:#293747;margin:18px 0 0;">Compute actual minus predicted.</p>
    </div>
    <div style="background:#F3F7FB;border-left:6px solid #E38047;border-radius:18px;padding:24px 28px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="display:flex;align-items:baseline;gap:14px;color:#152946;margin:0;">
        <span style="font-weight:700;">3</span>
        <span>Improve</span>
      </h4>
      <p style="color:#293747;margin:18px 0 0;">Adjust coefficients to reduce squared error.</p>
    </div>
  </div>
</div>

### Another example: temperature and time of day

<div style="overflow-x:auto;">
  <div style="display:grid;grid-template-columns:repeat(2,minmax(350px,1fr));gap:36px;min-width:500px;">
    <div style="background:#F3F7FB;border-left:6px solid #1E6AB0;border-radius:18px;padding:28px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#152946;margin:0;text-transform:uppercase;">Input</h4>
      <p style="color:#293747;margin:22px 0 0;">Time of day (within a limited interval)</p>
    </div>
    <div style="background:#F3F7FB;border-left:6px solid #0F9591;border-radius:18px;padding:28px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#152946;margin:0;text-transform:uppercase;">Output</h4>
      <p style="color:#293747;margin:22px 0 0;">Temperature in degrees</p>
    </div>
  </div>
</div>

**Question: will a straight line describe an entire 24-hour temperature cycle?**

## 02. Other Regression Models

<span style="color: #6F8193">Several features, curved relationships and different functional forms.</span>

### Multiple linear regression: use several inputs

$$
\hat{y} = b_0 + b_1x_1 + b_2x_2 + \dots + b_nx_n
$$

<div style="overflow-x:auto;">
  <div style="display:grid;grid-template-columns:repeat(3,minmax(240px,1fr));gap:32px;min-width:500px;">
    <div style="background:#F3F7FB;border-left:6px solid #1E6AB0;border-radius:18px;padding:26px 28px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#152946;margin:0;">x<sub>1</sub></h4>
      <p style="color:#293747;margin:20px 0 0;">Number of bedrooms</p>
    </div>
    <div style="background:#F3F7FB;border-left:6px solid #0F9591;border-radius:18px;padding:26px 28px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#152946;margin:0;">x<sub>2</sub></h4>
      <p style="color:#293747;margin:20px 0 0;">Floor area</p>
    </div>
    <div style="background:#F3F7FB;border-left:6px solid #E38047;border-radius:18px;padding:26px 28px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#152946;margin:0;">x<sub>3</sub></h4>
      <p style="color:#293747;margin:20px 0 0;">Age of property</p>
    </div>
  </div>
</div>

<span style="color: #6F8193">Each coefficient represents the effect of its feature when other included features are held fixed.</span>

### Example: predict car mileage

<div style="overflow-x:auto;">
  <div style="display:grid;grid-template-columns:repeat(2,minmax(300px,1fr));gap:36px;min-width:600px;">
    <div style="background:#F3F7FB;border-left:6px solid #1E6AB0;border-radius:18px;padding:28px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#152946;margin:0;text-transform:uppercase;">Inputs</h4>
      <p style="color:#293747;margin:22px 0 0;">Engine size</p>
      <p style="color:#293747;margin:0 0 0;">Vehicle weight</p>
      <p style="color:#293747;margin:0 0 0;">Number of cylinders</p>
    </div>
    <div style="background:#F3F7FB;border-left:6px solid #0F9591;border-radius:18px;padding:28px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#152946;margin:0;text-transform:uppercase;">Output</h4>
      <p style="color:#293747;margin:22px 0 0;">Estimated fuel economy</p>
      <p style="color:#293747;margin:0 0 0;">(e.g., km per litre)</p>
    </div>
  </div>
</div>

<span style="color: #6F8193">More useful information can improve prediction, but irrelevant features may add noise.</span>

### Polynomial regression: a curved relationship

- Add powers such as $x^2$ or $x^3$
- Example: $\hat{y} = b_0 + b_1x + b_2x^2$
- Useful for some growth and decay patterns

![](img/Pasted_image_20261203154907.png)

### Logarithmic and exponential regression

![](img/Pasted_image_20261203154948.png)

Logarithmic: $\hat{y} = b_0 + b_1\log{(x)}$        Exponential: $\hat{y} = a \cdot \exp{(bx)}$

### Which model should we try

<div style="overflow-x:auto;">
  <div style="display:flex;flex-direction:column;gap:18px;min-width:760px;">
    <div style="background:#F3F7FB;border-radius:16px;padding:22px 28px;box-shadow:0 3px 10px rgba(21,41,70,.10);display:grid;grid-template-columns:minmax(220px,1fr) 2fr;gap:24px;align-items:baseline;">
      <h4 style="color:#152946;margin:0;">Simple linear</h4>
      <p style="color:#293747;margin:0;">1 input, straight line</p>
    </div>
    <div style="background:#FFFFFF;border-radius:16px;padding:22px 28px;box-shadow:0 3px 10px rgba(21,41,70,.10);display:grid;grid-template-columns:minmax(220px,1fr) 2fr;gap:24px;align-items:baseline;">
      <h4 style="color:#152946;margin:0;">Multiple linear</h4>
      <p style="color:#293747;margin:0;">Several inputs, straight-line additive model</p>
    </div>
    <div style="background:#F3F7FB;border-radius:16px;padding:22px 28px;box-shadow:0 3px 10px rgba(21,41,70,.10);display:grid;grid-template-columns:minmax(220px,1fr) 2fr;gap:24px;align-items:baseline;">
      <h4 style="color:#152946;margin:0;">Polynomial</h4>
      <p style="color:#293747;margin:0;">Curved effects using powers of x</p>
    </div>
    <div style="background:#FFFFFF;border-radius:16px;padding:22px 28px;box-shadow:0 3px 10px rgba(21,41,70,.10);display:grid;grid-template-columns:minmax(220px,1fr) 2fr;gap:24px;align-items:baseline;">
      <h4 style="color:#152946;margin:0;">Logarithmic</h4>
      <p style="color:#293747;margin:0;">Rapid change that slows</p>
    </div>
    <div style="background:#F3F7FB;border-radius:16px;padding:22px 28px;box-shadow:0 3px 10px rgba(21,41,70,.10);display:grid;grid-template-columns:minmax(220px,1fr) 2fr;gap:24px;align-items:baseline;">
      <h4 style="color:#152946;margin:0;">Exponential</h4>
      <p style="color:#293747;margin:0;">Growth or decay proportional to current level</p>
    </div>
  </div>
</div>

## 03. Losses and Evaluation

<span style="color: #6F8193">How do we measure errors and decide whether predictions are useful?</span>

### Actual vs predicted: the starting point

<div style="overflow-x:auto;">
  <div style="display:flex;flex-direction:column;gap:32px;min-width:600px;">
    <div style="display:grid;grid-template-columns:repeat(2,minmax(260px,1fr));gap:36px;">
      <div style="background:#F3F7FB;border-left:6px solid #1E6AB0;border-radius:18px;padding:28px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
        <h4 style="color:#152946;margin:0;text-transform:uppercase;">Actual value</h4>
        <p style="color:#293747;margin:22px 0 0;">200 units</p>
      </div>
      <div style="background:#F3F7FB;border-left:6px solid #0F9591;border-radius:18px;padding:28px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
        <h4 style="color:#152946;margin:0;text-transform:uppercase;">Predicted value</h4>
        <p style="color:#293747;margin:22px 0 0;">190 units</p>
      </div>
    </div>
    <div style="background:#FFF2E9;border-radius:18px;padding:34px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);text-align:center;">
      <h3 style="color:#152946;margin:0;">Residual = 200 − 190 = +10 units</h3>
    </div>
  </div>
</div>

### MAE: Mean Absolute Error

<div style="overflow-x:auto;">
  <div style="display:flex;flex-direction:column;gap:32px;min-width:700px;">
    <div style="background:#E6F6F5;border-radius:18px;padding:32px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);text-align:center;">
      <h3 style="color:#152946;margin:0;">MAE = average of |actual − predicted|</h3>
    </div>
    <div style="display:grid;grid-template-columns:repeat(3,minmax(200px,1fr));gap:32px;">
      <div style="background:#F3F7FB;border-left:6px solid #1E6AB0;border-radius:18px;padding:26px 28px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
        <h4 style="color:#152946;margin:0;">Case 1</h4>
        <p style="color:#293747;margin:20px 0 0;">Error: 5</p>
      </div>
      <div style="background:#F3F7FB;border-left:6px solid #0F9591;border-radius:18px;padding:26px 28px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
        <h4 style="color:#152946;margin:0;">Case 2</h4>
        <p style="color:#293747;margin:20px 0 0;">Error: 10</p>
      </div>
      <div style="background:#F3F7FB;border-left:6px solid #E38047;border-radius:18px;padding:26px 28px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
        <h4 style="color:#152946;margin:0;">Case 3</h4>
        <p style="color:#293747;margin:20px 0 0;">Error: 15</p>
      </div>
    </div>
  </div>
</div>

$$
\text{MAE} = (5 + 10 + 15) \div 3 = 10
$$

### MSE: Mean Squared Error

<div style="overflow-x:auto;">
  <div style="display:flex;flex-direction:column;gap:32px;min-width:600px;">
    <div style="background:#E6F6F5;border-radius:18px;padding:32px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);text-align:center;">
      <h3 style="color:#152946;margin:0;">MSE = average of (actual − predicted)<sup>2</sup></h3>
    </div>
    <div style="display:grid;grid-template-columns:repeat(2,minmax(260px,1fr));gap:36px;">
      <div style="background:#F3F7FB;border-left:6px solid #1E6AB0;border-radius:18px;padding:28px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
        <h4 style="color:#152946;margin:0;">Small error</h4>
        <p style="color:#293747;margin:22px 0 0;">Error 2 → squared error 4</p>
      </div>
      <div style="background:#F3F7FB;border-left:6px solid #E38047;border-radius:18px;padding:28px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
        <h4 style="color:#152946;margin:0;">Large error</h4>
        <p style="color:#293747;margin:22px 0 0;">Error 10 → squared error 100</p>
      </div>
    </div>
  </div>
</div>
<center><h4>Large errors receive a much larger penalty.</h4></center>

### RMSE: Root Mean Squared Error

<div style="overflow-x:auto;">
  <div style="display:flex;flex-direction:column;gap:32px;min-width:800px;">
    <div style="background:#E6F6F5;border-radius:18px;padding:32px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);text-align:center;">
      <h3 style="color:#152946;margin:0;">RMSE = √MSE</h3>
    </div>
    <div style="display:grid;grid-template-columns:repeat(2,minmax(380px,1fr));gap:36px;">
      <div style="background:#F3F7FB;border-left:6px solid #1E6AB0;border-radius:18px;padding:28px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
        <h4 style="color:#152946;margin:0;">Same units</h4>
        <p style="color:#293747;margin:22px 0 0;">RMSE is expressed in the target’s units.</p>
      </div>
      <div style="background:#F3F7FB;border-left:6px solid #0F9591;border-radius:18px;padding:28px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
        <h4 style="color:#152946;margin:0;">Large errors</h4>
        <p style="color:#293747;margin:22px 0 0;">RMSE remains sensitive to large mistakes.</p>
      </div>
    </div>
  </div>
</div>

### R²: Coefficient of determination

<div style="overflow-x:auto;">
  <div style="display:flex;flex-direction:column;gap:32px;min-width:1000px;">
    <div style="background:#E6F6F5;border-radius:18px;padding:32px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);text-align:center;">
      <h3 style="color:#152946;margin:0;">R<sup>2</sup> = 1 − (SS residual ÷ SS total)</h3>
    </div>
    <div style="display:grid;grid-template-columns:repeat(3,minmax(300px,1fr));gap:32px;">
      <div style="background:#F3F7FB;border-left:6px solid #0F9591;border-radius:18px;padding:26px 28px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
        <h4 style="color:#152946;margin:0;">1</h4>
        <p style="color:#293747;margin:20px 0 0;">Perfect predictions</p>
      </div>
      <div style="background:#F3F7FB;border-left:6px solid #1E6AB0;border-radius:18px;padding:26px 28px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
        <h4 style="color:#152946;margin:0;">0</h4>
        <p style="color:#293747;margin:20px 0 0;">No better than predicting the mean</p>
      </div>
      <div style="background:#F3F7FB;border-left:6px solid #E38047;border-radius:18px;padding:26px 28px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
        <h4 style="color:#152946;margin:0;">Below 0</h4>
        <p style="color:#293747;margin:20px 0 0;">Worse than the mean baseline</p>
      </div>
    </div>
  </div>
</div>

### Quick guide: four regression metrics

<div style="overflow-x:auto;">
  <div style="display:flex;flex-direction:column;gap:18px;min-width:800px;">
    <div style="background:#F3F7FB;border-radius:16px;padding:24px 28px;box-shadow:0 3px 10px rgba(21,41,70,.10);display:grid;grid-template-columns:minmax(140px,1fr) 2fr minmax(120px,1fr);gap:24px;align-items:baseline;">
      <h4 style="color:#152946;margin:0;">MAE</h4>
      <p style="color:#293747;margin:0;">Average absolute error</p>
      <span style="color:#1E6AB0;font-weight:700;text-align:right;">Lower</span>
    </div>
    <div style="background:#FFFFFF;border-radius:16px;padding:24px 28px;box-shadow:0 3px 10px rgba(21,41,70,.10);display:grid;grid-template-columns:minmax(140px,1fr) 2fr minmax(120px,1fr);gap:24px;align-items:baseline;">
      <h4 style="color:#152946;margin:0;">MSE</h4>
      <p style="color:#293747;margin:0;">Squared errors; large mistakes matter more</p>
      <span style="color:#1E6AB0;font-weight:700;text-align:right;">Lower</span>
    </div>
    <div style="background:#F3F7FB;border-radius:16px;padding:24px 28px;box-shadow:0 3px 10px rgba(21,41,70,.10);display:grid;grid-template-columns:minmax(140px,1fr) 2fr minmax(120px,1fr);gap:24px;align-items:baseline;">
      <h4 style="color:#152946;margin:0;">RMSE</h4>
      <p style="color:#293747;margin:0;">Root of MSE; original units</p>
      <span style="color:#1E6AB0;font-weight:700;text-align:right;">Lower</span>
    </div>
    <div style="background:#FFFFFF;border-radius:16px;padding:24px 28px;box-shadow:0 3px 10px rgba(21,41,70,.10);display:grid;grid-template-columns:minmax(140px,1fr) 2fr minmax(120px,1fr);gap:24px;align-items:baseline;">
      <h4 style="color:#152946;margin:0;">R<sup>2</sup></h4>
      <p style="color:#293747;margin:0;">Improvement over predicting the mean</p>
      <span style="color:#0F9591;font-weight:700;text-align:right;">Higher</span>
    </div>
  </div>
</div>

### Why large errors can change the result

- Most observations may have small errors
- One unusual error can strongly affect MSE
- MAE is less sensitive than MSE to outliers

![](img/Pasted_image_20261203161404.png)

## 04. Practical Regression

<span style="color: #6F8193">Train a model, make predictions, then evaluate it on unseen examples.</span>

### Fair evaluation: train, validate, test

<div style="overflow-x:auto;">
  <div style="display:grid;grid-template-columns:repeat(3,minmax(300px,1fr));gap:32px;min-width:600px;">
    <div style="background:#F3F7FB;border-left:6px solid #1E6AB0;border-radius:18px;padding:28px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#152946;margin:0;text-transform:uppercase;">Train</h4>
      <p style="color:#293747;margin:22px 0 0;">Fit model coefficients</p>
    </div>
    <div style="background:#F3F7FB;border-left:6px solid #0F9591;border-radius:18px;padding:28px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#152946;margin:0;text-transform:uppercase;">Validate</h4>
      <p style="color:#293747;margin:22px 0 0;">Compare options with CV</p>
    </div>
    <div style="background:#F3F7FB;border-left:6px solid #E38047;border-radius:18px;padding:28px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#152946;margin:0;text-transform:uppercase;">Test</h4>
      <p style="color:#293747;margin:22px 0 0;">Evaluate once on held-out data</p>
    </div>
  </div>
</div>
<center><h4>Keep the final test set unseen while choosing and adjusting the model.</h4></center>

### Read an actual-versus-predicted graph

- Each dot represents one prediction
- Closer to the dashed line means smaller error
- Look for patterns, bias and large outliers

![](img/Pasted_image_20261203161801.png)

### Real-world applications: revisit the use cases

<div style="overflow-x:auto;">
  <div style="display:grid;grid-template-columns:repeat(2,minmax(470px,1fr));gap:28px 36px;min-width:800px;">
    <div style="background:#F3F7FB;border-left:6px solid #1E6AB0;border-radius:18px;padding:28px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#152946;margin:0;">Finance</h4>
      <p style="color:#293747;margin:20px 0 0;">Revenue forecasts and exploratory stock-price models</p>
    </div>
    <div style="background:#F3F7FB;border-left:6px solid #0F9591;border-radius:18px;padding:28px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#152946;margin:0;">Healthcare</h4>
      <p style="color:#293747;margin:20px 0 0;">Recovery time and estimated treatment cost</p>
    </div>
    <div style="background:#F3F7FB;border-left:6px solid #6B59B6;border-radius:18px;padding:28px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#152946;margin:0;">Real estate</h4>
      <p style="color:#293747;margin:20px 0 0;">Property prices from area, age and location</p>
    </div>
    <div style="background:#F3F7FB;border-left:6px solid #E38047;border-radius:18px;padding:28px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);">
      <h4 style="color:#152946;margin:0;">Environment</h4>
      <p style="color:#293747;margin:20px 0 0;">Temperature and pollution measurements</p>
    </div>
  </div>
</div>

## A quick understanding check

1. Does regression predict a number or a class?
2. What does a slope tell us?
3. Which metric emphasizes large errors: MAE or MSE?
4. Why do we keep a test set unseen?

Source: [introductiontolinearregression.pptx](https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Fvle.zycdut.net%2Fsites%2Fstudent.zy.cdut.edu.cn%2Ffiles%2Fattachments%2Fintroductiontolinearregression.pptx&wdOrigin=BROWSELINK)
