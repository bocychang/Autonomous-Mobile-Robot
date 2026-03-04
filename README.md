# JetBot AI 自駕系統：雙模型整合與效能優化

## 專案概述 | Project Overview

本專案實作於 **NVIDIA Jetson 邊緣運算平台**，旨在開發一套整合「**道路跟隨 (Road Following)**」與「**交通標誌辨識 (Sign Recognition)**」的自動駕駛小車系統。

This project is implemented on the **NVIDIA Jetson Edge Computing Platform**, aiming to develop an autonomous vehicle system that integrates **Road Following** and **Traffic Sign Recognition**.

---

## 系統架構 | System Architecture

```
┌─────────────────────────────────────────────┐
│           JetBot AI 自駕系統                │
├─────────────────────────────────────────────┤
│  ┌──────────────┐      ┌─────────────────┐ │
│  │ Road Following│      │ Sign Recognition│ │
│  │   (TensorRT)  │      │  (YOLOv4-tiny)  │ │
│  └───────┬──────┘      └────────┬────────┘ │
│          │                      │          │
│          └──────┬───────────────┘          │
│                 │                          │
│         ┌───────▼────────┐                 │
│         │ Sensor Fusion  │                 │
│         │   & Control    │                 │
│         └───────┬────────┘                 │
│                 │                          │
│         ┌───────▼────────┐                 │
│         │  Motor Control │                 │
│         │  (PID Algorithm)│                 │
│         └────────────────┘                 │
└─────────────────────────────────────────────┘
```

---

## 核心檔案說明 | Core Files Description

### 📓 `final.ipynb` (系統核心邏輯)

系統的主要控制邏輯檔案，包含以下核心功能：

#### 1. **GPU Context 管理**
- 實作 **PyCUDA Context 切換機制**
- 解決單一 GPU 執行緒下 PyTorch 與 TensorRT 模型並行的資源衝突問題
- 確保兩個模型能夠在 Jetson 平台上穩定運行

#### 2. **感測器融合與控制**
- 整合雙模型輸出（路徑預測 + 標誌辨識）
- 透過 **PID 演算法**轉換為精確的馬達控制訊號
- 實現平滑且穩定的車輛控制

#### 3. **人機互動介面**
- 利用 **IPyWidgets** 實作即時參數調校
- 可動態調整參數：
  - Speed Gain（速度增益）
  - Steering Gain（轉向增益）
- 即時狀態監控與視覺化

---

### 🧠 `best_steering_model_xy_trt.pth` (路徑預測模型)

#### 模型規格
- **模型類別**：CNN 回歸模型
- **輸入**：前方路況影像
- **輸出**：轉向座標 (x, y)

#### 優化技術
- 已轉換為 **TensorRT (TRT)** 格式
- 針對 NVIDIA Jetson 邊緣裝置進行推論加速
- 確保駕駛過程中的即時響應
- 顯著降低延遲，提升控制精度

---

### 🚦 `yolov4-tiny-416` (標誌辨識引擎)

#### 模型規格
- **模型類別**：YOLOv4-tiny 物件偵測模型
- **輸入解析度**：416×416
- **偵測速度**：即時偵測（適合邊緣運算）

#### 辨識類別
能夠即時辨識以下交通標誌：
- 🛑 **停止標誌 (Stop Sign)**
- 🚂 **平交道 (Railway Crossing)**
- 🚶 **行人標誌 (Pedestrian)**
- 🚧 **死路標誌 (Road Closed)**

---

## 技術特色 | Key Features

### ⚡ 即時效能
- TensorRT 模型優化，推論延遲 < 30ms
- YOLOv4-tiny 輕量化設計，適合邊緣裝置
- 整體系統響應時間 < 100ms

### 🔄 智能資源管理
- PyCUDA Context 動態切換
- 避免 GPU 記憶體衝突
- 確保雙模型穩定並行運行

### 🎯 精確控制
- PID 演算法優化車輛轉向
- 多傳感器融合決策
- 平滑且穩定的駕駛體驗

### 🖥️ 友善介面
- Jupyter Notebook 互動式開發
- IPyWidgets 即時參數調整
- 視覺化模型輸出與車輛狀態

---

## 系統需求 | System Requirements

### 硬體需求
- **運算平台**：NVIDIA Jetson Nano / Xavier NX / AGX Xavier
- **記憶體**：至少 4GB RAM
- **儲存空間**：8GB 以上
- **攝影機**：CSI 或 USB 相機
- **車體**：JetBot 或相容硬體平台

### 軟體需求
```
- JetPack 4.6+
- Python 3.6+
- PyTorch 1.8+
- TensorRT 7.0+
- PyCUDA
- OpenCV 4.x
- IPyWidgets
- Jupyter Notebook
```

---

## 安裝指南 | Installation Guide

### 1. 環境準備
```bash
# 更新系統
sudo apt-get update
sudo apt-get upgrade

# 安裝相依套件
sudo apt-get install python3-pip
sudo pip3 install jupyter
```

### 2. 安裝深度學習套件
```bash
# 安裝 PyTorch (for Jetson)
wget https://nvidia.box.com/shared/static/[latest-pytorch-wheel].whl
pip3 install [pytorch-wheel-file].whl

# 安裝其他套件
pip3 install pycuda opencv-python ipywidgets
```

### 3. 下載模型檔案
將以下檔案放置到專案目錄：
- `best_steering_model_xy_trt.pth`
- `yolov4-tiny-416` 模型檔案

---

## 使用說明 | Usage Instructions

### 啟動系統
```bash
# 啟動 Jupyter Notebook
jupyter notebook

# 開啟 final.ipynb
# 執行所有 Cell 即可啟動系統
```

### 參數調整
在 Jupyter Notebook 介面中：
1. **Speed Gain**：調整車輛速度（建議範圍：0.1 ~ 0.5）
2. **Steering Gain**：調整轉向靈敏度（建議範圍：0.5 ~ 2.0）
3. **Detection Threshold**：調整標誌辨識靈敏度（建議範圍：0.3 ~ 0.7）

---

實作demo影片youtube:https://www.youtube.com/shorts/wdxGCas8aJQ