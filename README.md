# Comvis_Deteksi-aksara-ulu-Kaganga
# 🚀 Deteksi Aksara Kaganga Menggunakan YOLOv8

Proyek ini merupakan implementasi Machine Learning menggunakan arsitektur *YOLOv8 (You Only Look Once)* dari Ultralytics untuk mendeteksi dan mengklasifikasikan *Aksara Kaganga. Model dilatih dan dioptimalkan menggunakan **Google Colab* dengan dukungan GPU untuk memperoleh performa deteksi yang lebih baik.

---

## 📋 Fitur dan Konfigurasi Training (V2)

Proyek ini menggunakan konfigurasi training tingkat lanjut (model_kaganga_v2) dengan berbagai penyesuaian hyperparameter untuk meningkatkan akurasi deteksi karakter.

### 🔹 Arsitektur Model
- *Model:* YOLOv8s (Small)
- *Pretrained Weights:* yolov8s.pt
- *Framework:* Ultralytics YOLOv8

### 🔹 Optimizer
- *AdamW*
  - Memberikan proses konvergensi yang lebih stabil.
  - Membantu mengurangi overfitting dibandingkan optimizer standar.

### 🔹 Augmentasi Data

#### 🛑 Augmentasi yang Dinonaktifkan
- fliplr = 0.0
- flipud = 0.0

Fitur flip horizontal dan flip vertikal sengaja dinonaktifkan karena objek yang dideteksi berupa aksara. Membalik bentuk huruf dapat mengubah makna atau menghasilkan karakter yang tidak valid.

#### 🧩 Augmentasi Spasial
- degrees = 10.0
- translate = 0.1
- scale = 0.3
- mosaic = 1.0

Augmentasi ini membantu model mengenali aksara dalam berbagai posisi, ukuran, dan konteks.

#### 🎨 Augmentasi Warna
- hsv_s = 0.5
- hsv_v = 0.4

Digunakan untuk meningkatkan ketahanan model terhadap variasi pencahayaan dan kondisi pengambilan gambar.

---

## ⚙️ Persiapan dan Instalasi

Disarankan menjalankan proyek ini menggunakan *Google Colab* dengan runtime *GPU* (misalnya NVIDIA T4).

### 1. Clone Repository

bash
git clone https://github.com/username/nama-repository.git
cd nama-repository


### 2. Install Dependensi

bash
pip install ultralytics


### 3. Verifikasi Instalasi

python
from ultralytics import YOLO

print("Ultralytics berhasil diinstal!")


---

## 📂 Struktur Dataset

Pastikan dataset Aksara Kaganga telah diunggah dan diekstrak ke dalam Google Colab dengan struktur direktori berikut:

plaintext
/content/dataset_kaganga/
├── train/
├── valid/
├── test/
└── data.yaml


Keterangan:

- train/ → Dataset pelatihan
- valid/ → Dataset validasi
- test/ → Dataset pengujian
- data.yaml → File konfigurasi dataset dan daftar kelas

---

## 🚀 Cara Menjalankan Training

Jalankan kode berikut pada Google Colab untuk memulai proses pelatihan model:

python
from ultralytics import YOLO

# Memuat model dasar YOLOv8 Small
model = YOLO('yolov8s.pt')

print("Memulai proses training ulang yang lebih kuat...")

results = model.train(
    data='/content/dataset_kaganga/data.yaml',
    epochs=150,
    patience=30,
    imgsz=640,
    batch=16,
    name='model_kaganga_v2',
    pretrained=True,
    optimizer='AdamW',

    # Augmentasi dimatikan agar bentuk huruf tidak rusak/terbalik
    fliplr=0.0,
    flipud=0.0,

    # Augmentasi spasial dan warna
    degrees=10.0,
    translate=0.1,
    scale=0.3,
    hsv_s=0.5,
    hsv_v=0.4,
    mosaic=1.0,
)

print("Training V2 selesai!")


---

## 📊 Hasil Training

Setelah proses training selesai (maksimal *150 epochs* atau berhenti lebih awal karena *patience = 30*), hasil akan tersimpan secara otomatis pada direktori:

plaintext
runs/detect/model_kaganga_v2/


Folder tersebut berisi:

- ✅ best.pt (model terbaik)
- ✅ last.pt (model terakhir)
- ✅ Grafik training dan validation loss
- ✅ Confusion Matrix
- ✅ Precision-Recall Curve
- ✅ F1-Score Curve
- ✅ mAP Metrics

---

## 🎯 Tujuan Proyek

Proyek ini bertujuan untuk:

- Melestarikan budaya daerah melalui digitalisasi Aksara Kaganga.
- Mengembangkan sistem deteksi aksara berbasis Computer Vision.
- Mendukung penelitian dan pengembangan teknologi pengenalan aksara tradisional Indonesia.

---

## 👥 Tim Pengembang

- *Muhammad Zuhri Al Kauri G1A023029*
- *Hendro Paulus Limbong G1A023091*
- *Mohamad Irvan Ramadhansyah G1A023089*

---

## 📜 Lisensi

Proyek ini dikembangkan untuk kebutuhan penelitian, pendidikan, dan pelestarian budaya Aksara Kaganga.

---

<div align="center">

### 🌿 Melestarikan Aksara Kaganga Melalui Teknologi Visi Komputer

</div>
