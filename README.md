# 🧠 3D Object Classification using Voxels and Point Clouds

This project explores the performance of voxel-based and point cloud-based neural networks for 3D object classification using the **ModelNet10** and **ModelNet40** datasets. We compare models with and without orientation supervision.

---

## 👨‍💻 Authors
- **Reza Sarkhosh** 
- **Amirhossein Fattahi**

---

## 📂 Repository Structure

### 📌 1. Training Notebooks

These notebooks train different models using preprocessed datasets:

| Notebook | Description |
|----------|-------------|
| `MN10_Our_Model.ipynb` | Voxel-based model on **ModelNet10**, without orientation |
| `MN10_PointNet.ipynb` | PointNet model on **ModelNet10**, without orientation |
| `MN40_our_model.ipynb` | Voxel-based model on **ModelNet40**, without orientation |
| `MN40_PointNet.ipynb` | PointNet model on **ModelNet40**, without orientation |
| `OriMN10_Our_Model.ipynb` | Voxel-based model on **ModelNet10**, with orientation |
| `OriMN10_PointNet.ipynb` | PointNet model on **ModelNet10**, with orientation |
| `OriMN40_PointNet.ipynb` | PointNet model on **ModelNet40**, with orientation |

> ⚠️ These notebooks expect the datasets (`.npy` files) to be already generated and available via Google Drive (mounted in Colab).

---

### 🛠️ 2. Preprocessing Notebooks

Due to memory and runtime limitations, voxelization and point cloud generation were done on a separate machine. The following notebooks were used to prepare the datasets:

| Notebook | Description |
|----------|-------------|
| `PointCloud-Part-MN40.ipynb` | Point cloud generation for **ModelNet40** (no orientation) |
| `PointCloud-Part-OrientationMN40.ipynb` | Point cloud generation for **ModelNet40** with orientation |
| `Voxelization-Part-MN10.ipynb` | Voxelization for **ModelNet10**, without orientation |
| `Voxelization-Part-MN40.ipynb` | Voxelization for **ModelNet40**, without orientation |
| `Voxelization-Part-OrientationMN10.ipynb` | Voxelization for **ModelNet10**, with orientation |

All outputs are saved as `.npy` files (e.g. `X_vox_train.npy`, `X_point_ori.npy`, etc.)

---

## 🧪 Datasets

- 📦 **ModelNet10** (10 classes)
- 📦 **ModelNet40** (40 classes)

Orientation labels are defined using 12 discrete azimuth angles (multiples of 30°).

---

## 🔧 Technical Details

- Framework: TensorFlow + Keras
- Data formats: Voxels (32×32×32), Point Clouds (1024 points)
- Models:
  - Lightweight 3D CNN for voxel input
  - Simplified PointNet for point clouds
- Multitask learning for simultaneous classification and orientation prediction

---

## 🚀 How to Use

1. Mount Google Drive in your Colab or local setup.
2. Upload `.npy` files to your drive.
3. Open any training notebook and run all cells.
4. Models will be trained using early stopping and saved checkpoints.

---

## 📈 Results Summary

We achieved up to:
- **93.9%** classification accuracy with voxel+orientation model on ModelNet10.
- **94.4%** orientation accuracy with PointNet on ModelNet10.
- Demonstrated that multitask orientation prediction improves class accuracy in most settings.

---

## 📃 License
This repository is part of an academic project. Feel free to use, reference, or build upon it, but please cite appropriately.

---

## 🤝 Acknowledgements
We thank the course instructors and the creators of the **ModelNet** dataset.