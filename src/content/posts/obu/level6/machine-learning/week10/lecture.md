---
title: "Week 10 Lecture: Explainable AI with SHAP"
published: 2026-12-08
publishedAt: 2026-12-08T16:25:00+08:00
description: "Why predictions happen, and how to interpret the five SHAP plots"
image: "./142206905.jpg"
tags: ["Supervised Learning", "SHAP"]
category: "Machine Learning"
draft: false
pinned: false
lang: en
---

## Foundations

After training our machine learning model, we evaluate its performance using accuracy, precision, recall and other metrics. These tell us how well the model predicts.

But good accuracy does not explain why a particular prediction was made.

SHAP helps us understand which features influenced each prediction, which features are important across patients, and whether the model might be relying on unexpected information.

Therefore, SHAP helps us interpret, investigate and communicate the behaviour of our machine learning model.

---

<span style="color: #647888">We will practice reading plots before writing Python.</span>

<div style="overflow-x:auto;">
  <div style="display:grid;grid-template-columns:repeat(2,minmax(260px,1fr));gap:36px;min-width:700px;">
    <div style="background:#FFFFFF;border-radius:18px;box-shadow:0 3px 10px rgba(21,41,70,.12);overflow:hidden;">
      <div style="height:8px;background:#117B85;"></div>
      <div style="padding:26px 30px;">
        <h4 style="display:flex;align-items:baseline;gap:14px;color:#18334C;margin:0;">
          <span style="font-weight:700;">01</span>
          <span>Foundations</span>
        </h4>
        <p style="color:#20384A;margin:26px 0 0;line-height:1.7;">What explainability means, local versus global, and the SHAP idea.</p>
      </div>
    </div>
    <div style="background:#FFFFFF;border-radius:18px;box-shadow:0 3px 10px rgba(21,41,70,.12);overflow:hidden;">
      <div style="height:8px;background:#2D83CB;"></div>
      <div style="padding:26px 30px;">
        <h4 style="display:flex;align-items:baseline;gap:14px;color:#18334C;margin:0;">
          <span style="font-weight:700;">02</span>
          <span>Five plots</span>
        </h4>
        <p style="color:#20384A;margin:26px 0 0;line-height:1.7;">Force, waterfall, dependence, summary bar, and dot / beeswarm.</p>
      </div>
    </div>
  </div>
</div>

## Learning Outcomes

### By the end, you should be able to…

- By the end, you should be able to…
- Describe a SHAP value, a baseline prediction, and a feature contribution.
- Read and compare all five required SHAP plot types.

<div style="overflow-x:auto;">
  <div style="background:#DCF2F1;border-radius:16px;padding:24px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);min-width:640px;">
    <span style="color:#18334C;margin:0;">Goal: Interpret an explanation, not simply generate a picture.</span>
  </div>
</div>

## Opening Discussion

### Start with a question

<div style="overflow-x:auto;">
  <div style="background:#DCF2F1;border-radius:16px;padding:24px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);min-width:640px;">
    <span style="color:#18334C;margin:0;">A CKD classifier gets 95% test accuracy. Is that enough to trust every prediction?</span>
  </div>
</div>

A.  Yes, accuracy explains the reasons.  
B.  No, accuracy does not explain an individual decision.  

## Foundations

### Prediction and explanation are different questions

<div style="overflow-x:auto;">
  <div style="display:grid;grid-template-columns:repeat(2,minmax(300px,1fr));gap:36px;min-width:800px;">
    <div style="background:#FFFFFF;border-radius:18px;box-shadow:0 3px 10px rgba(21,41,70,.12);overflow:hidden;">
      <div style="height:8px;background:#117B85;"></div>
      <div style="padding:28px 30px;">
        <h4 style="color:#18334C;margin:0;">Prediction</h4>
        <p style="color:#20384A;margin:26px 0 0;line-height:1.7;">Does this patient appear more likely to have CKD according to our trained model?</p>
      </div>
    </div>
    <div style="background:#FFFFFF;border-radius:18px;box-shadow:0 3px 10px rgba(21,41,70,.12);overflow:hidden;">
      <div style="height:8px;background:#2D83CB;"></div>
      <div style="padding:28px 30px;">
        <h4 style="color:#18334C;margin:0;">Explanation</h4>
        <p style="color:#20384A;margin:26px 0 0;line-height:1.7;">Which input variables made the model produce that output?</p>
      </div>
    </div>
  </div>
</div>

<div style="overflow-x:auto;">
  <div style="background:#DCF2F1;border-radius:16px;padding:24px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);min-width:640px;">
    <span style="color:#18334C;margin:0;">Good performance + good explanations are useful, but they are not the same thing.</span>
  </div>
</div>

### Why do we explain models

<div style="overflow-x:auto;">
  <div style="display:grid;grid-template-columns:repeat(3,minmax(260px,1fr));gap:32px;min-width:900px;">
    <div style="background:#FFFFFF;border-radius:18px;box-shadow:0 3px 10px rgba(21,41,70,.12);overflow:hidden;">
      <div style="height:8px;background:#117B85;"></div>
      <div style="padding:28px 30px;">
        <h4 style="color:#18334C;margin:0;">Understand</h4>
        <p style="color:#20384A;margin:26px 0 0;line-height:1.7;">See which variables contribute to predictions.</p>
      </div>
    </div>
    <div style="background:#FFFFFF;border-radius:18px;box-shadow:0 3px 10px rgba(21,41,70,.12);overflow:hidden;">
      <div style="height:8px;background:#2D83CB;"></div>
      <div style="padding:28px 30px;">
        <h4 style="color:#18334C;margin:0;">Check</h4>
        <p style="color:#20384A;margin:26px 0 0;line-height:1.7;">Spot suspicious patterns, possible leakage or shortcuts.</p>
      </div>
    </div>
    <div style="background:#FFFFFF;border-radius:18px;box-shadow:0 3px 10px rgba(21,41,70,.12);overflow:hidden;">
      <div style="height:8px;background:#E64D75;"></div>
      <div style="padding:28px 30px;">
        <h4 style="color:#18334C;margin:0;">Communicate</h4>
        <p style="color:#20384A;margin:26px 0 0;line-height:1.7;">Describe model behaviour to people who did not build it.</p>
      </div>
    </div>
  </div>
</div>

### Two levels of explanation

<div style="overflow-x:auto;">
  <div style="display:grid;grid-template-columns:repeat(2,minmax(300px,1fr));gap:36px;min-width:680px;">
    <div style="background:#FFFFFF;border-radius:18px;box-shadow:0 3px 10px rgba(21,41,70,.12);overflow:hidden;">
      <div style="height:8px;background:#117B85;"></div>
      <div style="padding:28px 30px;">
        <h4 style="color:#18334C;margin:0;text-transform:uppercase;">Local</h4>
        <p style="color:#20384A;margin:26px 0 0;line-height:1.7;">Why did the model produce this output for one particular patient?</p>
        <p style="color:#20384A;margin:26px 0 0;line-height:1.7;">Examples: <mark>force and waterfall plots.</mark></p>
      </div>
    </div>
    <div style="background:#FFFFFF;border-radius:18px;box-shadow:0 3px 10px rgba(21,41,70,.12);overflow:hidden;">
      <div style="height:8px;background:#2D83CB;"></div>
      <div style="padding:28px 30px;">
        <h4 style="color:#18334C;margin:0;text-transform:uppercase;">Global</h4>
        <p style="color:#20384A;margin:26px 0 0;line-height:1.7;">Which variables influence model outputs across many patients?</p>
        <p style="color:#20384A;margin:26px 0 0;line-height:1.7;">Examples: <mark>summary bar, Dependence and dot plots.</mark></p>
      </div>
    </div>
  </div>
</div>

<div style="overflow-x:auto;">
  <div style="background:#DCF2F1;border-radius:16px;padding:24px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);min-width:640px;">
    <span style="color:#18334C;margin:0;">Dependence plots help examine one feature across many patients.</span>
  </div>
</div>

### From data to a prediction

<div style="overflow-x:auto;">
  <div style="display:flex;flex-direction:column;gap:16px;min-width:800px;">
    <div style="background:#FFFFFF;border-radius:14px;padding:18px 24px;box-shadow:0 3px 10px rgba(21,41,70,.10);display:grid;grid-template-columns:48px minmax(200px,1fr) 2fr;gap:20px;align-items:center;">
      <div style="width:48px;height:48px;border-radius:10px;background:#117B85;color:#FFFFFF;display:flex;align-items:center;justify-content:center;font-weight:700;">1</div>
      <h4 style="color:#18334C;margin:0;">Patient data</h4>
      <p style="color:#20384A;margin:0;">Age, blood pressure, urine albumin, creatinine, haemoglobin</p>
    </div>
    <div style="background:#EAF4F6;border-radius:14px;padding:18px 24px;box-shadow:0 3px 10px rgba(21,41,70,.10);display:grid;grid-template-columns:48px minmax(200px,1fr) 2fr;gap:20px;align-items:center;">
      <div style="width:48px;height:48px;border-radius:10px;background:#117B85;color:#FFFFFF;display:flex;align-items:center;justify-content:center;font-weight:700;">2</div>
      <h4 style="color:#18334C;margin:0;">Preprocessing</h4>
      <p style="color:#20384A;margin:0;">Handle missing values and scale numerical features</p>
    </div>
    <div style="background:#FFFFFF;border-radius:14px;padding:18px 24px;box-shadow:0 3px 10px rgba(21,41,70,.10);display:grid;grid-template-columns:48px minmax(200px,1fr) 2fr;gap:20px;align-items:center;">
      <div style="width:48px;height:48px;border-radius:10px;background:#117B85;color:#FFFFFF;display:flex;align-items:center;justify-content:center;font-weight:700;">3</div>
      <h4 style="color:#18334C;margin:0;">Trained model</h4>
      <p style="color:#20384A;margin:0;">Example: Logistic Regression</p>
    </div>
    <div style="background:#EAF4F6;border-radius:14px;padding:18px 24px;box-shadow:0 3px 10px rgba(21,41,70,.10);display:grid;grid-template-columns:48px minmax(200px,1fr) 2fr;gap:20px;align-items:center;">
      <div style="width:48px;height:48px;border-radius:10px;background:#117B85;color:#FFFFFF;display:flex;align-items:center;justify-content:center;font-weight:700;">4</div>
      <h4 style="color:#18334C;margin:0;">Model output</h4>
      <p style="color:#20384A;margin:0;">A CKD-class score or probability</p>
    </div>
    <div style="background:#FFFFFF;border-radius:14px;padding:18px 24px;box-shadow:0 3px 10px rgba(21,41,70,.10);display:grid;grid-template-columns:48px minmax(200px,1fr) 2fr;gap:20px;align-items:center;">
      <div style="width:48px;height:48px;border-radius:10px;background:#117B85;color:#FFFFFF;display:flex;align-items:center;justify-content:center;font-weight:700;">5</div>
      <h4 style="color:#18334C;margin:0;">SHAP explanation</h4>
      <p style="color:#20384A;margin:0;">Contributions of features to that model output</p>
    </div>
  </div>
</div>

## Part 1: The SHAP idea

The baseline prediction and the contributions of features.

---

- Model explainability ensures transparency in machine learning predictions.
- It helps in understanding how individual features contribute to predictions.

---

KeyNotes:

- Ensures transparency in machine learning predictions.  
- Provides insights into how models make decisions and why specific predictions occur.  
- Bridges the gap between complex algorithms and human understanding, building trust in AI systems.

- Particularly vital in high-stakes domains such as:  
    - Healthcare (e.g., diagnoses based on biomarkers).  
    - Finance (e.g., loan approvals).  
    - Legal systems (e.g., risk assessments).  

### SHAP Basics

#### What does SHAP stand for

<span style="color: #647888">SHAP = SHapley Additive exPlanations</span>

- SH: SHapley, from cooperative game theory.
- A: Additive, contributions combine to explain the output.
- P: exPlanations, describing the trained model’s behaviour.

<div style="overflow-x:auto;">
  <div style="background:#DCF2F1;border-radius:16px;padding:24px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);min-width:640px;">
    <span style="color:#18334C;margin:0;">Think of input features as a team contributing to the model output.</span>
  </div>
</div>

#### A simple team analogy

<div style="overflow-x:auto;">
  <div style="display:grid;grid-template-columns:repeat(3,minmax(300px,1fr));gap:32px;min-width:900px;">
    <div style="background:#FFFFFF;border-radius:18px;box-shadow:0 3px 10px rgba(21,41,70,.12);overflow:hidden;">
      <div style="height:8px;background:#117B85;"></div>
      <div style="padding:28px 30px;">
        <h4 style="color:#18334C;margin:0;">Team result</h4>
        <p style="color:#20384A;margin:26px 0 0;line-height:1.7;">A football team wins a match.</p>
      </div>
    </div>
    <div style="background:#FFFFFF;border-radius:18px;box-shadow:0 3px 10px rgba(21,41,70,.12);overflow:hidden;">
      <div style="height:8px;background:#2D83CB;"></div>
      <div style="padding:28px 30px;">
        <h4 style="color:#18334C;margin:0;">Players</h4>
        <p style="color:#20384A;margin:26px 0 0;line-height:1.7;">Different players contribute in different ways.</p>
      </div>
    </div>
    <div style="background:#FFFFFF;border-radius:18px;box-shadow:0 3px 10px rgba(21,41,70,.12);overflow:hidden;">
      <div style="height:8px;background:#E64D75;"></div>
      <div style="padding:28px 30px;">
        <h4 style="color:#18334C;margin:0;">SHAP idea</h4>
        <p style="color:#20384A;margin:26px 0 0;line-height:1.7;">Assign each input a contribution to one model prediction.</p>
      </div>
    </div>
  </div>
</div>

#### Two essential numbers

<div style="overflow-x:auto;">
  <div style="display:grid;grid-template-columns:repeat(2,minmax(300px,1fr));gap:36px;min-width:700px;">
    <div style="background:#FFFFFF;border-radius:18px;box-shadow:0 3px 10px rgba(21,41,70,.12);overflow:hidden;">
      <div style="height:8px;background:#117B85;"></div>
      <div style="padding:28px 30px;">
        <h4 style="color:#18334C;margin:0;text-transform:uppercase;">Base value</h4>
        <p style="color:#20384A;margin:26px 0 0;line-height:1.7;">A reference model output before accounting for the specific patient’s feature contributions.</p>
      </div>
    </div>
    <div style="background:#FFFFFF;border-radius:18px;box-shadow:0 3px 10px rgba(21,41,70,.12);overflow:hidden;">
      <div style="height:8px;background:#2D83CB;"></div>
      <div style="padding:28px 30px;">
        <h4 style="color:#18334C;margin:0;text-transform:uppercase;">Final output</h4>
        <p style="color:#20384A;margin:26px 0 0;line-height:1.7;">The output for the patient after accounting for positive and negative contributions.</p>
      </div>
    </div>
  </div>
</div>

<div style="overflow-x:auto;">
  <div style="background:#DCF2F1;border-radius:16px;padding:24px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);min-width:640px;">
    <span style="color:#18334C;margin:0;">Baseline + all SHAP contributions = explained model output.</span>
  </div>
</div>

#### A classroom example with simple numbers

- Start at a baseline CKD-class probability of 0.36.
- Some features push this prediction higher.
- Other features push it lower.
- After all contributions, the final model output is 0.62.

#### From baseline to final prediction

<span style="color: #647888">Illustrative contributions on the probability scale</span>
<div style="overflow-x:auto;">
  <div style="display:grid;grid-template-columns:minmax(480px,2.2fr) minmax(220px,1fr);gap:32px;align-items:stretch;min-width:800px;">
    <div style="display:flex;flex-direction:column;gap:14px;">
      <div style="background:#EAF3F3;border-radius:12px;padding:16px 22px;margin-left:24px;box-shadow:0 2px 6px rgba(21,41,70,.08);display:grid;grid-template-columns:1fr auto;gap:20px;align-items:baseline;">
        <span style="color:#20384A;">Baseline</span>
        <strong style="color:#0D304C;">0.36</strong>
      </div>
      <div style="background:#F7F9FA;border-radius:12px;padding:16px 22px;margin-left:24px;box-shadow:0 2px 6px rgba(21,41,70,.06);display:grid;grid-template-columns:1fr auto;gap:20px;align-items:baseline;">
        <span style="color:#20384A;">Albumin</span>
        <strong style="color:#D54564;">+0.28</strong>
      </div>
      <div style="background:#F7F9FA;border-radius:12px;padding:16px 22px;margin-left:24px;box-shadow:0 2px 6px rgba(21,41,70,.06);display:grid;grid-template-columns:1fr auto;gap:20px;align-items:baseline;">
        <span style="color:#20384A;">Creatinine</span>
        <strong style="color:#D54564;">+0.12</strong>
      </div>
      <div style="background:#F7F9FA;border-radius:12px;padding:16px 22px;margin-left:24px;box-shadow:0 2px 6px rgba(21,41,70,.06);display:grid;grid-template-columns:1fr auto;gap:20px;align-items:baseline;">
        <span style="color:#20384A;">Haemoglobin</span>
        <strong style="color:#237FB9;">-0.06</strong>
      </div>
      <div style="background:#F7F9FA;border-radius:12px;padding:16px 22px;margin-left:24px;box-shadow:0 2px 6px rgba(21,41,70,.06);display:grid;grid-template-columns:1fr auto;gap:20px;align-items:baseline;">
        <span style="color:#20384A;">Blood pressure</span>
        <strong style="color:#237FB9;">-0.04</strong>
      </div>
      <div style="background:#F7F9FA;border-radius:12px;padding:16px 22px;margin-left:24px;box-shadow:0 2px 6px rgba(21,41,70,.06);display:grid;grid-template-columns:1fr auto;gap:20px;align-items:baseline;">
        <span style="color:#20384A;">Age</span>
        <strong style="color:#237FB9;">-0.04</strong>
      </div>
    </div>
    <div style="display:flex;flex-direction:column;justify-content:center;gap:24px;height:100%;">
      <div style="background:#DCF2F1;border-radius:16px;padding:24px;box-shadow:0 3px 10px rgba(21,41,70,.10);text-align:center;">
        <div style="color:#0D304C;font-weight:700;text-transform:uppercase;letter-spacing:.04em;">Start</div>
        <div style="color:#0D304C;font-weight:700;margin-top:10px;">0.36</div>
      </div>
      <div style="background:#E7F5EB;border-radius:16px;padding:24px;box-shadow:0 3px 10px rgba(21,41,70,.10);text-align:center;">
        <div style="color:#247C5E;font-weight:700;text-transform:uppercase;letter-spacing:.04em;">Final</div>
        <div style="color:#247C5E;font-weight:700;margin-top:10px;">0.62</div>
      </div>
    </div>
  </div>
</div>

#### Positive and negative SHAP values

<div style="overflow-x:auto;">
  <div style="display:grid;grid-template-columns:repeat(2,minmax(300px,1fr));gap:36px;min-width:640px;">
    <div style="background:#FFFFFF;border-radius:18px;box-shadow:0 3px 10px rgba(21,41,70,.12);overflow:hidden;">
      <div style="height:8px;background:#117B85;"></div>
      <div style="padding:28px 30px;">
        <h4 style="color:#18334C;margin:0;text-transform:uppercase;">Positive contribution</h4>
        <p style="color:#20384A;margin:26px 0 0;line-height:1.7;">Raises the model output for the class or score being explained.</p>
        <p style="color:#20384A;margin:26px 0 0;line-height:1.7;">In diagrams: usually red or pink.</p>
      </div>
    </div>
    <div style="background:#FFFFFF;border-radius:18px;box-shadow:0 3px 10px rgba(21,41,70,.12);overflow:hidden;">
      <div style="height:8px;background:#2D83CB;"></div>
      <div style="padding:28px 30px;">
        <h4 style="color:#18334C;margin:0;text-transform:uppercase;">Negative contribution</h4>
        <p style="color:#20384A;margin:26px 0 0;line-height:1.7;">Lowers the same model output.</p>
        <p style="color:#20384A;margin:26px 0 0;line-height:1.7;">In diagrams: usually blue.</p>
      </div>
    </div>
  </div>
</div>

<div style="overflow-x:auto;">
  <div style="background:#DCF2F1;border-radius:16px;padding:24px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);min-width:640px;">
    <span style="color:#18334C;margin:0;">The meaning depends on WHICH class and WHICH output are being explained.</span>
  </div>
</div>

## Part 2: Five SHAP plots

Two local explanations and three views of global behaviour.

### Five Plots

#### The five plots at a glance

<div style="overflow-x:auto;">
  <table style="width:100%;min-width:800px;border-collapse:collapse;border-radius:14px;overflow:hidden;box-shadow:0 3px 10px rgba(21,41,70,.10);">
    <thead>
      <tr style="background:#18334C;">
        <th style="color:#FFFFFF;text-align:left;padding:18px 24px;">Plot</th>
        <th style="color:#FFFFFF;text-align:left;padding:18px 24px;">Main question</th>
        <th style="color:#FFFFFF;text-align:left;padding:18px 24px;">Typical scope</th>
      </tr>
    </thead>
    <tbody>
      <tr style="background:#FFFFFF;">
        <td style="color:#20384A;padding:18px 24px;">Force</td>
        <td style="color:#20384A;padding:18px 24px;">Which features push one prediction higher or lower?</td>
        <td style="color:#20384A;padding:18px 24px;">One patient</td>
      </tr>
      <tr style="background:#F0F6F8;">
        <td style="color:#20384A;padding:18px 24px;">Waterfall</td>
        <td style="color:#20384A;padding:18px 24px;">How do contributions add from baseline to result?</td>
        <td style="color:#20384A;padding:18px 24px;">One patient</td>
      </tr>
      <tr style="background:#FFFFFF;">
        <td style="color:#20384A;padding:18px 24px;">Dependence</td>
        <td style="color:#20384A;padding:18px 24px;">How does one feature value relate to its SHAP effect?</td>
        <td style="color:#20384A;padding:18px 24px;">Many patients</td>
      </tr>
      <tr style="background:#F0F6F8;">
        <td style="color:#20384A;padding:18px 24px;">Summary bar</td>
        <td style="color:#20384A;padding:18px 24px;">Which features have the largest average absolute effect?</td>
        <td style="color:#20384A;padding:18px 24px;">Many patients</td>
      </tr>
      <tr style="background:#FFFFFF;">
        <td style="color:#20384A;padding:18px 24px;">Dot / beeswarm</td>
        <td style="color:#20384A;padding:18px 24px;">How do positive, negative and feature values vary?</td>
        <td style="color:#20384A;padding:18px 24px;">Many patients</td>
      </tr>
    </tbody>
  </table>
</div>

## Plot 1: SHAP force plot

- A force plot visualizes the impact of each feature on an individual prediction.It highlights features pushing the prediction higher or lower.
- Useful for understanding specific instances.

### Force plot: CKD example

Background data is a group of reference examples, usually selected from our training dataset. SHAP uses these examples to establish a starting point, called the base value. SHAP needs background data to establish a reference prediction. We usually select representative samples from our training dataset. For example, we can randomly choose 50 patients. We use a fixed random seed to make the experiment reproducible. Different background samples may produce slightly different SHAP explanations.

![](img/Pasted_image_20261210153849.png)

::: tip[How To Read It]
- Locate the base value.
- Find the final model output.
- Red pushes higher; blue pushes lower.
:::

### Force Plot

#### Force plot: how to explain it

- The base value is the reference prediction.
- A red segment increases the selected output,  (positive influence); Features that increase the prediction value (higher CKD risk).
- A blue segment decreases it, ( negative influence): Features that decrease the prediction value (lower CKD risk).
- The final value is the combination of all effects.

<div style="overflow-x:auto;">
  <div style="background:#DCF2F1;border-radius:16px;padding:24px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);min-width:640px;">
    <span style="color:#18334C;margin:0;">Use “the model predicts” rather than “this feature causes CKD.”</span>
  </div>
</div>

#### Summary of the Force Plot

<div style="overflow-x:auto;">
  <div style="background:#DCF2F1;border-radius:16px;padding:24px 30px;box-shadow:0 3px 10px rgba(21,41,70,.10);min-width:640px;">
    <span style="color:#18334C;margin:0;">These plots explain how a machine learning model makes decisions for individual cases. They allow us to see which clinical factors are most important in predicting whether a patient has CKD or not.</span>
  </div>
</div>

## Plot 2: SHAP waterfall plot

- Waterfall plots explain individual predictions step by step.
- They show how each feature contributes to the final prediction.
- Ideal for detailed explanations.

### Waterfall Plot

#### Waterfall plot: one patient

<span style="color: #647888">Actual CKD demonstration. SHAP values here are measured in log-odds.</span>

![](img/Pasted_image_20261210154714.png)

::: tip[How To Read It]
- Begin at $E[f(X)]$, the base value.
- Read each signed feature contribution.
- Finish at $f(x)$, the output.
:::

#### Force versus waterfall

<div style="overflow-x:auto;">
  <div style="display:grid;grid-template-columns:repeat(2,minmax(360px,1fr));gap:36px;min-width:800px;">
    <div style="background:#FFFFFF;border-radius:18px;box-shadow:0 3px 10px rgba(21,41,70,.12);overflow:hidden;">
      <div style="height:8px;background:#117B85;"></div>
      <div style="padding:28px 30px;">
        <h4 style="color:#18334C;margin:0;text-transform:uppercase;">Force plot</h4>
        <p style="color:#20384A;margin:26px 0 0;line-height:1.7;">Compact visual push and pull.</p>
        <p style="color:#20384A;margin:26px 0 0;line-height:1.7;">Good for showing competing influences on one result.</p>
      </div>
    </div>
    <div style="background:#FFFFFF;border-radius:18px;box-shadow:0 3px 10px rgba(21,41,70,.12);overflow:hidden;">
      <div style="height:8px;background:#2D83CB;"></div>
      <div style="padding:28px 30px;">
        <h4 style="color:#18334C;margin:0;text-transform:uppercase;">Waterfall plot</h4>
        <p style="color:#20384A;margin:26px 0 0;line-height:1.7;">Shows the contribution from each feature in a readable step-by-step list.</p>
        <p style="color:#20384A;margin:26px 0 0;line-height:1.7;">Good for a detailed report explanation.</p>
      </div>
    </div>
  </div>
</div>

## Plot 3: SHAP dependence plot

- Dependency plots show how a feature affects the model prediction.
- They highlight feature interactions with other variables.
- Useful for analyzing relationships between features and predictions.

### Dependence Plot

#### Dependence plot: serum creatinine

![](img/Pasted_image_20261210155128.png)

::: tip[How To Read It]
X-Axis: represents the values of the feature `value of serum creatinine` for different patients in the dataset. Higher values indicate higher measurements for this specific feature

Y-Axis (SHAP Value for `value of serum creatinine`):  indicates how much `serum creatinine` contributes to the model's prediction for CKD.

Higher SHAP values mean that `serum creatinine` is positively influencing the prediction (increasing CKD risk).

Lower SHAP values mean that `value of serum creatinine` is reducing the prediction (decreasing CKD risk).
:::

**Feature Interaction:**

   - The color gradient shows that the interaction between `serum creatinine` and `Hemoglobin` is important.
   - When `Hemoglobin` is high (red points), the impact of `serum creatinine` on CKD prediction is stronger.
   - When `Hemoglobin` is low (blue points), the impact of `serum creatinine` is reduced.

## Plot 4: SHAP summary bar plot

- Summary plots provide a global view of feature importance.
- They combine feature impact and distribution across all predictions.
- Useful for feature ranking and understanding overall trends.

### Summary Bar Plot

#### Summary bar plot: which features matter most

<span style="color: #647888">Average absolute contribution across the CKD demonstration test cases.</span>

![](img/Pasted_image_20261210155636.png)

::: tip[How To Read It]
- Features are ranked vertically.
- Longer bars mean larger average |SHAP|.
- Bars do not tell us the direction of risk.
:::

**Key observations:**  
Most Important Features:

- Serum creatinine has the highest impact on predictions, influencing both CKD (red) and non-CKD (blue) outcomes.

Color Coding:

- Red: Features that increase CKD risk.
- Blue: Features that decrease CKD risk.

## Plot 5: SHAP dot / beeswarm plot

The SHAP Dot Plot provides a global view of the importance of all features in the model. Each dot represents a data point in the dataset, showing how the value of a particular feature affects the prediction.

### Dot / Beeswarm Plot

#### Dot plot: many predictions in one figure

<span style="color: #647888">This is a beeswarm of CKD-class log-odds contributions.</span>

![](img/Pasted_image_20261210155954.png)

::: tip[How To Read It]
- Each dot represents one observation.
- Left/right = negative/positive SHAP.
- Blue/red = low/high feature value.
:::

Feature Importance (Y-Axis):

- Features are listed on the y-axis in order of their importance, with the most impactful feature at the top.
- Less impactful features are listed at the bottom.

SHAP Value (X-Axis):

- The x-axis shows the SHAP values, which indicate how much a feature contributes to increasing or decreasing the prediction for a given patient.
- Positive SHAP values (dots on the right) increase the CKD prediction.
- Negative SHAP values (dots on the left) decrease the CKD prediction.

Color Coding (Feature Values):

- The color of the dots represents the value of the feature for that patient:
- Red: High feature value, Blue: Low feature value

## Five Plots Recap

### Which SHAP plot answers which question

<div style="overflow-x:auto;">
  <table style="width:100%;min-width:700px;border-collapse:collapse;border-radius:14px;overflow:hidden;box-shadow:0 3px 10px rgba(21,41,70,.10);">
    <thead>
      <tr style="background:#18334C;">
        <th style="color:#FFFFFF;text-align:left;padding:18px 24px;">Question</th>
        <th style="color:#FFFFFF;text-align:left;padding:18px 24px;">Best plot</th>
      </tr>
    </thead>
    <tbody>
      <tr style="background:#FFFFFF;">
        <td style="color:#20384A;padding:18px 24px;">Why this one patient received a prediction</td>
        <td style="color:#20384A;padding:18px 24px;">Force or waterfall</td>
      </tr>
      <tr style="background:#F0F6F8;">
        <td style="color:#20384A;padding:18px 24px;">How one feature changes its model contribution</td>
        <td style="color:#20384A;padding:18px 24px;">Dependence</td>
      </tr>
      <tr style="background:#FFFFFF;">
        <td style="color:#20384A;padding:18px 24px;">Which feature has the largest average influence</td>
        <td style="color:#20384A;padding:18px 24px;">Summary bar</td>
      </tr>
      <tr style="background:#F0F6F8;">
        <td style="color:#20384A;padding:18px 24px;">How effects vary between patients</td>
        <td style="color:#20384A;padding:18px 24px;">Dot / beeswarm</td>
      </tr>
      <tr style="background:#FFFFFF;">
        <td style="color:#20384A;padding:18px 24px;">What are the exact step-by-step contributions</td>
        <td style="color:#20384A;padding:18px 24px;">Waterfall</td>
      </tr>
    </tbody>
  </table>
</div>

## Takeaways

### Remember these five ideas

- SHAP explains the behaviour of a trained model.
- Baseline + contributions = explained output.
- Force and waterfall explain individual predictions.
- Dependence, summary bar and beeswarm examine broader patterns.

## Next Practical

### Next seminar: what we will implement

<div style="overflow-x:auto;">
  <div style="display:flex;flex-direction:column;gap:16px;min-width:800px;">
    <div style="background:#FFFFFF;border-radius:14px;padding:18px 24px;box-shadow:0 3px 10px rgba(21,41,70,.10);display:grid;grid-template-columns:48px minmax(180px,1fr) 2fr;gap:20px;align-items:center;">
      <div style="width:48px;height:48px;border-radius:10px;background:#117B85;color:#FFFFFF;display:flex;align-items:center;justify-content:center;font-weight:700;">1</div>
      <h4 style="color:#18334C;margin:0;">Step 1</h4>
      <p style="color:#20384A;margin:0;">Integrated PCA → LDA with Logistic Regression</p>
    </div>
    <div style="background:#EAF4F6;border-radius:14px;padding:18px 24px;box-shadow:0 3px 10px rgba(21,41,70,.10);display:grid;grid-template-columns:48px minmax(180px,1fr) 2fr;gap:20px;align-items:center;">
      <div style="width:48px;height:48px;border-radius:10px;background:#117B85;color:#FFFFFF;display:flex;align-items:center;justify-content:center;font-weight:700;">2</div>
      <h4 style="color:#18334C;margin:0;">Step 2</h4>
      <p style="color:#20384A;margin:0;">Integrated FA → LDA with Logistic Regression</p>
    </div>
    <div style="background:#FFFFFF;border-radius:14px;padding:18px 24px;box-shadow:0 3px 10px rgba(21,41,70,.10);display:grid;grid-template-columns:48px minmax(180px,1fr) 2fr;gap:20px;align-items:center;">
      <div style="width:48px;height:48px;border-radius:10px;background:#117B85;color:#FFFFFF;display:flex;align-items:center;justify-content:center;font-weight:700;">3</div>
      <h4 style="color:#18334C;margin:0;">Step 3</h4>
      <p style="color:#20384A;margin:0;">Integrated PCA → FA with Logistic Regression</p>
    </div>
    <div style="background:#EAF4F6;border-radius:14px;padding:18px 24px;box-shadow:0 3px 10px rgba(21,41,70,.10);display:grid;grid-template-columns:48px minmax(180px,1fr) 2fr;gap:20px;align-items:center;">
      <div style="width:48px;height:48px;border-radius:10px;background:#117B85;color:#FFFFFF;display:flex;align-items:center;justify-content:center;font-weight:700;">4</div>
      <h4 style="color:#18334C;margin:0;">Step 4</h4>
      <p style="color:#20384A;margin:0;">Integrated PCA → FA → LDA with Logistic Regression</p>
    </div>
    <div style="background:#FFFFFF;border-radius:14px;padding:18px 24px;box-shadow:0 3px 10px rgba(21,41,70,.10);display:grid;grid-template-columns:48px minmax(180px,1fr) 2fr;gap:20px;align-items:center;">
      <div style="width:48px;height:48px;border-radius:10px;background:#117B85;color:#FFFFFF;display:flex;align-items:center;justify-content:center;font-weight:700;">5</div>
      <h4 style="color:#18334C;margin:0;">Step 5</h4>
      <p style="color:#20384A;margin:0;">Apply SHAP to one selected pipeline and interpret five plots</p>
    </div>
  </div>
</div>

Source: [shapmodelexplainability.pptx](https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Fvle.zycdut.net%2Fsites%2Fstudent.zy.cdut.edu.cn%2Ffiles%2Fattachments%2Fshapmodelexplainability.pptx&wdOrigin=BROWSELINK)
