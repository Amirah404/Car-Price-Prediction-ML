# 🚗 Used Car Price Prediction (Regression Analysis) | مشروع توقع أسعار السيارات المستعملة

An End-to-End Machine Learning project built during the AI Bootcamp to predict used car prices based on features like brand, model, mileage, and engine characteristics.                                                                                                              
مشروع متكامل في التعلم الآلي (Machine Learning) تم بناءه خلال المعسكر التقني لتوقع أسعار السيارات المستعملة بناءً على مواصفاتها مثل الشركة، الموديل، الممشى، ونوع المحرك.

---

## 📌 Project Overview | نظرة عامة على المشروع
The goal of this project is to clean, analyze, and build a predictive regression model for used car prices. Two distinct models were trained and evaluated to find the best predictive capability.

الهدف من هذا المشروع هو تنظيف وتحليل البيانات وبناء نموذج تنبؤي لأسعار السيارات. تم تدريب واختبار نموذجين مختلفين لضمان الوصول لأعلى دقة ممكنة في التنبؤ.

---

## 🛠️ Data Science Workflow & Methodology | منهجية العمل ومعالجة البيانات

1. **Data Cleaning | تنظيف البيانات:**
   - Transformed target columns (`price` and `milage`) from raw text formatted values into proper numeric types.
   - تحويل الأعمدة الأساسية (السعر والممشى) من نصوص وصيغ نصية إلى قيم رقمية صحيحة لتبسيط التحليل.

2. **Missing Data | معالجة القيم المفقودة:**
   - Handled NaN values appropriately across categorical features (`fuel_type`, `accident`, `clean_title`).
   - التعامل الذكي مع القيم المفقودة في أعمدة مثل نوع الوقود، سجل الحوادث، ونظافة العنوان.

3. **Outlier Removal | معالجة القيم الشاذة:**
   - Filtered out extreme outliers (cars priced above $1,000,000) to stabilize model training.
   - استبعاد وتصفية القيم الشاذة والمبالغ فيها (السيارات الأعلى من مليون دولار) لضمان استقرار ودقة النموذج.

4. **Feature Engineering | هندسة الميزات:**
   - Extracted key specifications from raw text engine attributes into structured binary features (e.g., `engine_V6`, `engine_Turbo`).
   - استخراج ميزات جديدة من نصوص المحركات المعقدة وتحويلها إلى تصنيفات واضحة مثل (محرك V6، محرك تيربو).

5. **Preprocessing | التجهيز والترميز:**
   - Applied Label Encoding and One-Hot Encoding to categorical variables.
   - تطبيق تقنيات الترميز الرقمي للمتغيرات النصية لتصبح قابلة للقراءة من قِبل نماذج الذكاء الاصطناعي.

---

## 📊 Model Evaluation & Results | تقييم النماذج والنتائج

We trained and evaluated **Linear Regression** and **Random Forest Regressor** models. The performance metrics on the test set were:

قمنا بتدريب وتقييم نموذجين: **الانحدار الخطي (Linear Regression)** و **الغابة العشوائية (Random Forest)**. وكانت النتائج كالتالي:

| Model | R-squared ($R^2$) | RMSE | النموذج |
| :--- | :---: | :---: | ---: |
| **Linear Regression** | 0.6542 | \$29,102.29 | **الانحدار الخطي** |
| **Random Forest Regressor** | **0.7274** | **\$25,839.07** | **الغابة العشوائية (الأفضل)** |

### ✨ Conclusion | الخلاصة
The **Random Forest Regressor** outperformed Linear Regression, successfully explaining approximately **72.7%** of the variation in used car prices.

تفوق نموذج **الغابة العشوائية (Random Forest)** بشكل واضح، حيث استطاع تفسير **72.7%** من المتغيرات المؤثرة في أسعار السيارات المستعملة، مما يثبت قدرته العالية على التنبؤ الدقيق.

---

## 💻 Tech Stack Used | التقنيات المستخدمة
- **Language | اللغة:** Python 🐍
- **Libraries | المكتبات:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-Learn
- **Environment | البيئة:** Google Colab 💻
