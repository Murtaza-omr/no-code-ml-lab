<!-- discoverability-v1 -->
<div align="center">

<img src="assets/banner.svg" alt="No-Code ML Lab | مختبر التعلّم الآلي بدون كود" width="100%"/>

[![Live Demo](https://img.shields.io/badge/▶_Live_Demo-Open_Now-e11d2e?style=for-the-badge)](https://murtaza-omr.github.io/no-code-ml-lab/)
[![GitHub Stars](https://img.shields.io/github/stars/Murtaza-omr/no-code-ml-lab?style=for-the-badge&color=yellow)](https://github.com/Murtaza-omr/no-code-ml-lab/stargazers)
[![Last Commit](https://img.shields.io/github/last-commit/Murtaza-omr/no-code-ml-lab?style=for-the-badge)](https://github.com/Murtaza-omr/no-code-ml-lab/commits)
[![Arabic / English](https://img.shields.io/badge/Arabic_%2F_English-bilingual-green?style=for-the-badge)](https://murtaza-omr.github.io/no-code-ml-lab/)

### ▶️ [جرّبه الآن مباشرة | Try the Live Demo](https://murtaza-omr.github.io/no-code-ml-lab/)

</div>

# 🧠 مختبر التعلّم الآلي بدون كود | No-Code ML Lab

**المبرمج مرتضى · Programmer Mortada**

## الوصف (عربي)
مشروع هندسة ذكاء اصطناعي حقيقي: ارفع بياناتك الحقيقية بصيغة CSV ودرّب 4 نماذج تعلّم آلي حقيقية داخل متصفحك — انحدار لوجستي (Softmax + Gradient Descent)، شجرة قرار CART (Gini)، ‏KNN، وGaussian Naive Bayes — وقارنها بدقة وPrecision وRecall وF1 ومصفوفة التباس محسوبة على بيانات اختبار لم يرها النموذج، مع لوحة تحكم (صفوف، أعمدة، فئات، قيم مفقودة، أفضل دقة، زمن التدريب، عدد التنبؤات)، رسوم توازن الفئات ودقة النماذج وأهمية المدخلات (Permutation Importance)، تنبؤ ببيانات جديدة مع احتمالات كل فئة، وتصدير النموذج JSON واستيراده وتصدير تنبؤات الاختبار CSV. كل شيء يعمل محلياً — بياناتك لا تغادر جهازك.

هذا النوع (No-Code AutoML مثل Teachable Machine وAutoML) منتشر في أمريكا وأوروبا ونادر جداً بالعربية في الشرق الأوسط.

**رابط المعاينة:** يُضاف بعد النشر على GitHub Pages (بموافقة المبرمج مرتضى).

## طريقة الاستخدام (عربي)
1. افتح الرابط، والصق بيانات CSV أو ارفع ملفاً (الصف الأول أسماء الأعمدة). أو اضغط أحد مثالي التجربة المُعلَّمين بوضوح.
2. اختر عمود الهدف (الفئة المطلوب توقعها) وعلّم على الأعمدة المدخلة.
3. اضبط نسبة الاختبار وK وعمق الشجرة ودورات الانحدار إن أردت، ثم اضغط «درّب النماذج الأربعة وقارنها».
4. راجع لوحة النتائج: الدقة والمقاييس ومصفوفة الالتباس وأهمية المدخلات.
5. املأ نموذج «تنبّأ ببيانات جديدة» واضغط «تنبّأ» لترى الفئة المتوقعة واحتمالات كل فئة.
6. صدّر النموذج JSON لحفظه أو مشاركته، واستورده لاحقاً للتنبؤ بدون إعادة تدريب، أو صدّر تنبؤات الاختبار CSV.
7. بدّل اللغة عربي/English من الزر أعلى الصفحة.

حدود صادقة: تصنيف فقط (فئات من 2 إلى 20)، الأعمدة النصية One-Hot بحد 20 قيمة، القيم المفقودة تُملأ بوسيط/منوال بيانات التدريب.

---

## Description (English)
A real AI-engineering project: upload your real CSV data and train 4 real machine-learning models inside your browser — Logistic Regression (Softmax + Gradient Descent), CART Decision Tree (Gini), KNN, and Gaussian Naive Bayes — then compare them by accuracy, precision, recall, F1 and a confusion matrix measured on held-out test data, with a live dashboard (rows, columns, classes, missing %, best accuracy, training time, prediction count), class-balance / model-accuracy / permutation-importance charts, prediction on new data with per-class probabilities, model JSON export/import, and test-predictions CSV export. Everything runs locally — your data never leaves your device.

No-code AutoML tools like Teachable Machine are common in the US and Europe and rare in Arabic across the Middle East.

**Preview link:** added after GitHub Pages publishing (with Programmer Mortada's approval).

## How to use (English)
1. Open the link, paste CSV data or upload a file (first row = column names), or click a clearly-labelled example.
2. Choose the target column (the class to predict) and tick the input feature columns.
3. Optionally adjust test ratio, K, tree depth and regression epochs, then click "Train & compare all 4 models".
4. Review the results dashboard: accuracy, metrics, confusion matrix and feature importance.
5. Fill the "Predict new data" form and click "Predict" to see the predicted class and per-class probabilities.
6. Export the model as JSON to save/share it, import it later to predict without retraining, or export test predictions as CSV.
7. Switch Arabic/English with the button at the top.

Honest limits: classification only (2–20 classes), text columns one-hot encoded (max 20 values), missing values filled with training median/mode.

---

**الاعتماد | Credit:** المبرمج مرتضى · Programmer Mortada
تمت ترقية لوحة التحكم الحية والتصميم والحركات المتحركة | Live dashboard, design and animation upgraded.
أُضيف مساعد «صابونة AI» داخل التطبيق (كرة حمراء بعينين تتبعان المؤشر، يجيب عن المشروع وبياناتك الحقيقية، مع خيار ربط مفتاح AI الخاص بك) | Added the in-app «Sabouna AI» assistant (red ball with pointer-tracking eyes, answers about the project and your real data, optional connect-your-own-AI-key).

---

## 🔎 كلمات بحث | Keywords

**English:** no-code machine learning, train ML models in browser, CSV classifier, logistic regression, decision tree, KNN, naive Bayes, confusion matrix, Arabic RTL, bilingual web app, real dashboard, Sabouna AI assistant, Programmer Mortada.

**بالعربي:** تعلم آلي بدون كود، تدريب نماذج بالمتصفح، تصنيف CSV، مصفوفة التباس، تطبيق ويب عربي إنجليزي، لوحة تحكم حقيقية، مساعد صابونة AI، المبرمج مرتضى.

**Topics:** `machine-learning · no-code · automl · classification · csv · logistic-regression · decision-tree · knn · arabic`

