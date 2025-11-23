# 🌱 Tomato Disease Classification – PlantVillage Dataset
Proyek ini bertujuan melakukan klasifikasi penyakit tanaman tomat menggunakan dataset PlantVillage. Model dibangun dengan Transfer Learning (Xception) dan dilatih untuk mengelompokkan gambar daun tomat ke dalam 5 kategori penyakit.
## 📂 Dataset
Dataset berasal dari PlantVillage dan dikelompokkan ulang menjadi 5 kelas utama:
- **Bacterial**
- **Fungal**
- **Mite**
- **Viral**
- **Healthy**

Pembagian dataset dilakukan secara otomatis ke dalam:
- 70% Train  
- 15% Validation  
- 15% Test  

## 🛠️ Preprocessing & Augmentasi
Gambar diproses dengan:
- Rescale (1/255)
- Rotasi 30°
- Shift horizontal & vertikal
- Zoom & shear
- Horizontal flip

Augmentasi hanya diterapkan pada data training.

## 🧠 Model
Model menggunakan arsitektur:
- **Xception (pretrained, frozen)**
- Layer tambahan:  
  - Conv2D  
  - BatchNormalization  
  - MaxPooling  
  - Dense + Dropout  
  - Softmax untuk klasifikasi akhir  

Optimizer: **Adam**  
Loss: **Categorical Crossentropy**  
Metric: **Accuracy**

Model dilatih dengan class weight serta callback:
- EarlyStopping  
- ReduceLROnPlateau  
- Custom callback (stop jika akurasi & val_akurasi > 95%)  

## 📊 Evaluasi
Evaluasi dilakukan pada train, validation, dan test set menggunakan:
- Accuracy & loss curve  
- Confusion matrix  
- Classification report (Precision, Recall, F1-score)  

## 💾 Model Export
Model diekspor ke beberapa format:
- **Keras (.keras)**
- **TensorFlow SavedModel**
- **TensorFlow Lite (.tflite)**
- **TensorFlow.js (tfjs_graph_model)**  
Disertai `label.txt` untuk memetakan kelas.

## 🧪 Inference
Proyek menyediakan contoh inference terhadap beberapa gambar uji untuk melihat:
- Prediksi model  
- Label sebenarnya
