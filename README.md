# Reimplementasi Intrusion Detection

Implementasi ulang notebook Kaggle **Understanding Intrusion Detection** menggunakan Python dan scikit-learn.

## Isi repository
- `intrusion_detection_reimplementation.ipynb` — notebook implementasi dan evaluasi.
- `Train_data.csv` — dataset training.
- `test_data.csv` — dataset testing berlabel.
- `requirements.txt` — dependensi.
- `Laporan_Intrusion_Detection.pdf` — laporan tugas.

## Menjalankan
1. Install Python 3.10+ atau buka Google Colab.
2. Install dependensi: `pip install -r requirements.txt`
3. Letakkan dua CSV di direktori yang sama dengan notebook.
4. Jalankan notebook dari cell pertama sampai terakhir.

## Tahapan
Load dataset, preprocessing encoding, evaluasi model awal, feature importance, seleksi fitur, pengurangan fitur korelasi, evaluasi model akhir, classification report, dan confusion matrix.

## Catatan
Dataset test memiliki label `xAttack` sehingga digunakan untuk menghitung metrik evaluasi. Hasil dapat berbeda dari notebook sumber karena versi library, parameter model, dan pengaturan random state berbeda.
