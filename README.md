# Team Vision — Arabic-Indic digit recognition

تطبيق للتعرّف على الأرقام العربية-الهندية (٠–٩) ومقارنة نموذج **Custom CNN**
مع نماذج **Transfer Learning** باستخدام واجهة Streamlit.

## Features

- رفع صورة رقم واحد أو رقم متعدد.
- تقسيم الأرقام من الصور متعددة الأرقام.
- التنبؤ بالأرقام العربية والهندية.
- مقارنة التنبؤات والثقة ووقت الاستدلال بين النماذج.
- جداول وGraphs للنتائج، منحنيات التدريب، وConfusion Matrix.
- دعم Custom CNN وResNet18 وMobileNetV2.

## Project structure

```text
Team-vision_project-main/
├── app.py                         # Streamlit application
├── cnn_model.py                   # Custom CNN definition and loading
├── tl_model.py                    # Transfer Learning models and inference
├── train_transfer.py              # Transfer Learning training/evaluation
├── predict.py                     # CLI prediction for one image
├── requirements.txt               # Python dependencies
├── best_cnn.pth                   # Custom CNN checkpoint
├── runs/mobilenet_v2/             # Optional trained TL checkpoint/results
├── cnn_confusion_matrix.png
├── cnn_curves.png
├── Custom_CNN.ipynb
├── transfer_learning_colab.ipynb
└── Arabic_digits/
    ├── src/prepare_dataset.py     # Dataset preparation
    ├── Full_line/                 # Sample full-line images
    └── custom_dataset/            # Digit images grouped by class
```

> مجلد `.venv` وبيانات التدريب المولّدة لا يتم رفعها إلى GitHub.

## Installation

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## Run the application

من جذر المشروع:

```powershell
.\.venv\Scripts\python.exe -m streamlit run app.py
```

إذا لم يتوفر checkpoint لنموذج Transfer Learning، ستعرض الواجهة النماذج
المتاحة فقط. خيار **Demo models** مخصص لتجربة الواجهة فقط، ونتائجه عشوائية
وغير صالحة للتقرير.

## Prepare the dataset

يحتاج التدريب إلى الهيكل التالي:

```text
data/
  train/0 ... train/9
  val/0   ... val/9
  test/0  ... test/9
```

لتجهيز `custom_dataset` الموجود داخل المشروع:

```powershell
.\.venv\Scripts\python.exe Arabic_digits\src\prepare_dataset.py prepare `
  --train_src Arabic_digits\custom_dataset `
  --out data\custom_processed
```

> للحصول على دقة أفضل، أضف صور MADBase الحقيقية. ملفات Git LFS pointer
> ليست صورًا فعلية ولا يمكن استخدامها للتدريب.

## Train Transfer Learning

```powershell
.\.venv\Scripts\python.exe train_transfer.py `
  --data-dir data\custom_processed `
  --arch mobilenet_v2 `
  --out-dir runs\mobilenet_v2
```

للتدريب باستخدام ResNet18:

```powershell
.\.venv\Scripts\python.exe train_transfer.py `
  --data-dir data\custom_processed `
  --arch resnet18 `
  --out-dir runs\resnet18
```

لاختبار خط التدريب بدون بيانات حقيقية:

```powershell
.\.venv\Scripts\python.exe train_transfer.py --smoke-test
```

## CLI prediction

```powershell
.\.venv\Scripts\python.exe predict.py `
  --checkpoint runs\mobilenet_v2\best_model.pt `
  --image path\to\digit.png
```

## GitHub upload

بعد إنشاء repository على GitHub:

```powershell
git init
git add .
git commit -m "Add Arabic-Indic digit recognition application"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
git push -u origin main
```

استبدل `YOUR_USERNAME/YOUR_REPOSITORY` ببيانات repository الخاصة بك.

## Notes

- يجب الحفاظ على نفس قطبية الصور بين التدريب والاستدلال.
- ملفات البيانات و`.venv` مستبعدة من GitHub عبر `.gitignore`.
- checkpoint الخاص بـ Custom CNN موجود في المشروع، بينما checkpoints الخاصة
  بـ Transfer Learning تُنشأ بعد التدريب.
