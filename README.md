# 🚗 Used Car Price Prediction (Regression Analysis) | مشروع توقع أسعار السيارات

An End-to-End Machine Learning project built during the AI Bootcamp to predict used car prices based on features like brand, model, mileage, and engine characteristics.

مشروع متكامل في التعلم الآلي (Machine Learning) تم بناؤه خلال المعسكر التقني لتوقع أسعار السيارات المستعملة بناءً على مواصفاتها مثل الحجم، الممشى، وسنة الصنع.

---

## 📌 Project Overview | نظرة عامة على المشروع
The goal of this project is to clean, analyze, and build a predictive regression model for used car prices. Two distinct models were trained and evaluated to find the best predictive capability.

الهدف من المشروع هو تنظيف وتحليل البيانات وبناء نموذج تراجع تنبؤي لأسعار السيارات. تم تدريب واختبار نموذجين مختلفين لضمان الوصول لأفضل دقة تنبؤية ممكنة.

---

## 🛠️ Data Science Workflow | مراحل العمل على البيانات
1. **Data Cleaning (تنظيف البيانات):** Transformed target columns (`price` and `milage`) from raw text into proper numeric types.
   - تحويل الأعمدة الأساسية (السعر والممشى) من نصوص وصيغ نصية إلى قيم رقمية صحيحة.
2. **Missing Data (معالجة القيم المفقودة):** Handled NaN values appropriately across categorical features.
   - التعامل مع القيم المفقودة في الخصائص الفئوية وتعبئتها بطرق إحصائية سليمة.
3. **Outlier Removal (حذف القيم الشاذة):** Filtered out extreme outliers (cars priced above $1,000,000) to stabilize model training.
   - استبعاد الأسعار الشاذة والمبالغ فيها (أعلى من مليون دولار) لضمان استقرار تدريب النموذج ودقته.
4. **Feature Engineering (هندسة الميزات):** Extracted key specifications from raw text engine attributes into structured binary features (e.g., `engine_V6`, `engine_Turbo`).
   - استخراج وتوليد ميزات جديدة من نصوص المحركات المعقدة وتحويلها لخصائص واضحة مثل (V6 أو Turbo).
5. **Preprocessing (المعالجة المسبقة):** Applied Label Encoding and One-Hot Encoding to categorical variables.
   - ترميز البيانات النصية وتحويلها إلى أرقام يفهمها النموذج باستخدام التقنيات القياسية.
<img width="776" height="683" alt="image" src="https://github.com/user-attachments/assets/ef9317f0-b741-4cab-a414-bb17dd0eaf81" />
<img width="1040" height="630" alt="image" src="https://github.com/user-attachments/assets/b1bce235-089e-499a-bf76-d85e40e9fa50" />

---

## 📊 Model Evaluation & Results | تقييم النماذج والنتائج
We trained and evaluated **Linear Regression** and **Random Forest Regressor** models. The performance metrics on the test set were:

قمنا بتدريب وتقييم نموذجين: **الانحدار الخطي (Linear Regression)** و**الغابة العشوائية (Random Forest)**، وكانت النتائج كالتالي:

| Model | R-squared ($R^2$) | RMSE |
| :--- | :---: | :---: |
| **Linear Regression** | 0.6542 | \$29,102.29 |
| **Random Forest Regressor** | **0.7274** | **\$25,839.07** |

### ✨ Conclusion | الخلاصة
The **Random Forest Regressor** outperformed Linear Regression, successfully explaining approximately **72.7%** of the variation in used car prices.

تفوق نموذج **Random Forest Regressor** بشكل واضح، حيث تمكن من تفسير **72.7%** من التغيرات والاختلافات في أسعار السيارات المستعملة، مما يثبت قدرته العالية على التنبؤ الدقيق.
<img width="880" height="630" alt="image" src="https://github.com/user-attachments/assets/64a15668-ddf1-4f8c-9c2b-ab0957a0e820" />

---

## 💻 Tech Stack Used | التقنيات المستخدمة
- **Language:** Python 🐍
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-Learn
- **Environment:** Google Colab
