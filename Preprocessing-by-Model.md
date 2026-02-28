[← Home](Home)

# モデル別 前処理アルゴリズム — Preprocessing by Model

> 最終更新: 2026-02-28

各モデルアーキテクチャが FEM 出力 (nodes.csv / elements.csv) をどのように入力データに変換するかを詳述する。

---

## 全体像

```
FEM 出力 (nodes.csv, elements.csv)
    │
    ├─→ [GNN]          build_graph.py       → PyG Data (Graph)
    │                   prepare_ml_data.py     train.pt / val.pt
    │
    ├─→ [PointNet]     build_graph.py       → PyG Data → to_dense_batch → (B, N, D)
    │                   prepare_ml_data.py
    │
    ├─→ [FNO]          run_uv_2d.py         → 2D Grid (B, C, H, W)
    │                   map_to_uv()
    │
    ├─→ [U-Net]        run_uv_2d.py         → 2D Grid (B, C, H, W)
    │                   map_to_uv()
    │
    └─→ [LightGBM]     train_lightgbm.py    → Tabular (N, 17)
                        compute_defect_distance()
```

---

## 1. GNN (GCN / GAT / GIN / GraphSAGE)

**スクリプト**: `build_graph.py` → `prepare_ml_data.py` → `train.py`

### 1.1 前処理パイプライン

```
nodes.csv + elements.csv
    → parse_mesh()          メッシュ解析 (座標・要素接続)
    → compute_node_normals()  法線推定 (面積加重平均)
    → build_adjacency()      隣接リスト構築
    → estimate_curvature()   離散 Weingarten 写像
    → build_edges()          エッジ特徴量計算
    → [compute_geodesic()]   測地線距離 (オプション)
    → 特徴量結合             34次元ノード特徴量
    → PyG Data オブジェクト
```

### 1.2 入力テンソル

| テンソル | 形状 | 内容 |
|---------|------|------|
| `x` | `(N, 34)` | ノード特徴量 |
| `edge_index` | `(2, E)` | エッジ接続 (無向グラフ) |
| `edge_attr` | `(E, 5-6)` | エッジ特徴量 |
| `y` | `(N,)` | defect_label (0/1) |
| `pos` | `(N, 3)` | 座標 (x, y, z) |

### 1.3 ノード特徴量の構成 (34次元)

| Dim | 特徴量 | 計算方法 |
|-----|--------|---------|
| 0-2 | 座標 (x, y, z) | nodes.csv から直接読み取り |
| 3-5 | 法線 (nx, ny, nz) | 隣接面法線の面積加重平均 → 正規化 |
| 6-9 | 曲率 (κ₁, κ₂, H, K) | 離散 Weingarten 写像 (詳細: [Architecture](Architecture)) |
| 10-13 | 変位 (ux, uy, uz, u_mag) | ODB 抽出値。u_mag = √(ux²+uy²+uz²) |
| 14 | 温度 (temp) | ODB 抽出値 |
| 15-18 | 応力 (s11, s22, s12, smises) | ODB 抽出値 |
| 19 | 主応力和 | s11 + s22 (平面応力トレース) |
| 20 | 熱応力 Mises | ODB 抽出値 (thermal_smises) |
| 21-23 | ひずみ (le11, le22, le12) | ODB 抽出値 |
| 24-26 | 繊維配向 | 周方向単位ベクトル: `(-z/r, 0, x/r)` |
| 27-30 | 積層角度 | [0, 45, -45, 90]° を rad 変換。全ノード共通 |
| 31 | 周方向角度 θ | `atan2(x, -z)` |
| 32-33 | 境界・荷重 flag | z 座標から判定 (端部付近 → boundary=1) |

### 1.4 エッジ特徴量の構成 (5-6次元)

| Dim | 特徴量 | 計算方法 |
|-----|--------|---------|
| 0-2 | 相対位置 (Δx, Δy, Δz) | `coords[j] - coords[i]` |
| 3 | ユークリッド距離 | `‖Δr‖` |
| 4 | 法線間角度 | `arccos(n_i · n_j)` |
| 5 | 測地線距離 (オプション) | Dijkstra 最短経路。N<100K のみ |

### 1.5 エッジ構築方法

要素接続 (elements.csv) から隣接関係を構築。同一要素内のノード対をすべてエッジとする。k-NN ではなく **FEM メッシュトポロジーに基づく接続**。

```python
# 各要素内の全ノード対をエッジとして登録
for elem in elements:
    for i, j in combinations(elem, 2):
        adj[i].add(j)
        adj[j].add(i)
```

### 1.6 正規化

Z-score 正規化 (学習データの統計量):
```python
x_norm = (x - mean) / std    # std < 1e-8 → std = 1.0
```
統計量は `norm_stats.pt` に保存。推論時も同一統計量を適用。

---

## 2. Point Transformer / PointNet

**スクリプト**: `build_graph.py` → `prepare_ml_data.py` → `train_pointnet.py`

### 2.1 前処理パイプライン

GNN と同じ `build_graph.py` で PyG Data を生成した後、**バッチ変換時に密テンソルへ変換**する。

```
PyG Data (Graph)
    → DataLoader (PyG)
    → to_dense_batch(batch.x, batch.batch)
    → x_dense: (Batch, N_max, D)    ← ゼロパディング
       mask:   (Batch, N_max)        ← 有効ノードマスク
```

### 2.2 GNN との差異

| 項目 | GNN | PointNet/Transformer |
|------|-----|---------------------|
| **エッジ情報** | `edge_index`, `edge_attr` を使用 | **使用しない** (エッジ無視) |
| **入力形状** | PyG Data (可変ノード数) | 密テンソル `(B, N, D)` |
| **近傍処理** | メッセージパッシング | Self-Attention (全ノード対) |
| **パディング** | 不要 | `to_dense_batch` でゼロパディング |

### 2.3 モデルアーキテクチャ

```
入力 (B, N, 34)
  → Linear Embedding (34 → 64)
  → PointTransformerBlock × 2 (Self-Attention + FFN)
  → Global Max Pooling → (B, 64)
  → Expand to (B, N, 64)
  → Concat [local, global] → (B, N, 128)
  → Classifier MLP → (B, N, 2)
  → permute → (B, 2, N)    ← CrossEntropyLoss 用
```

### 2.4 マスク処理

パディングされたノード (mask=False) は損失計算から除外:
```python
valid_out = out[mask]     # 有効ノードのみ抽出
valid_y = batch.y         # 元のラベル (パディングなし)
loss = criterion(valid_out, valid_y)
```

---

## 3. FNO (Fourier Neural Operator)

**スクリプト**: `run_uv_2d.py` (UV マッピング) → `models_fno.py`

### 3.1 前処理パイプライン — 円筒展開 (UV Mapping)

FNO は **2D 正規グリッド** を入力とするため、3D 曲面を 2D 画像に展開する必要がある。

```
nodes.csv (3D: x, y, z + 物理量)
    → 円筒座標変換
        θ = atan2(y, x)         ← 周方向角度
        u = (θ + π) / 2π        ← [0, 1] に正規化
        v = z / H_total         ← [0, 1] に正規化
    → ピクセル座標に変換
        u_idx = u × (width - 1)
        v_idx = v × (height - 1)
    → 2D 画像生成 (512×512)
        同一ピクセルに複数ノード → bincount で平均化
    → image: (4, H, W)    ← チャンネル: s11, s22, s12, dspss
       mask:  (1, H, W)   ← defect_label (any node defective → pixel=1)
```

### 3.2 UV マッピングの詳細

```python
# 1. 角度計算 (Abaqus revolve: Y=axial, XZ=radial → ここでは y,x を使用)
theta = np.arctan2(y, x)        # [-π, π]

# 2. 正規化
u = (theta + np.pi) / (2 * np.pi)   # [0, 1]
v = z / h_max                        # [0, 1]

# 3. ピクセルインデックス
u_idx = int(u * (width - 1))    # [0, 511]
v_idx = int(v * (height - 1))   # [0, 511]

# 4. 同一ピクセルの集約 (bincount による高速平均)
flat_idx = v_idx * width + u_idx
sums = np.bincount(flat_idx, weights=feature_values, minlength=W*H)
counts = np.bincount(flat_idx, minlength=W*H)
avg = sums / counts    # ピクセルごとの平均値
```

### 3.3 チャンネル構成

| チャンネル | 内容 | 物理的意味 |
|-----------|------|-----------|
| 0 | s11 | 軸方向応力 |
| 1 | s22 | 周方向応力 |
| 2 | s12 | せん断応力 |
| 3 | dspss / smises | von Mises 応力 |

### 3.4 欠陥ラベル (マスク)

```python
# ピクセル内に 1 つでも欠陥ノードがあれば pixel=1 (保守的判定)
np.maximum.at(max_labels, flat_indices, labels)
```

### 3.5 FNO モデルの入力変換

FNO は入力に **グリッド座標** (x, y) を自動追加する:
```python
# (B, 4, H, W) + grid (B, 2, H, W) → fc0 → (B, width, H, W)
grid_x = linspace(0, 1, H)    # 正規化 x 座標
grid_y = linspace(0, 1, W)    # 正規化 y 座標
x = concat([input, grid_x, grid_y], dim=1)    # (B, 6, H, W)
x = fc0(x)                                     # (B, 6) → (B, 32) per pixel
```

### 3.6 スペクトル畳み込み

```
各 Spectral Layer で:
  1. x_ft = rfft2(x)                    ← 2D フーリエ変換
  2. 低周波モード (modes1×modes2) を重み行列で変換
  3. x = irfft2(x_ft)                   ← 逆変換で物理空間に戻す
  4. x += W(x)                          ← 1×1 Conv (局所非線形変換)
  5. x = GELU(x)
```

### 3.7 注意事項

- **Ogive 部の歪み**: 円筒展開で直径が変化する Ogive 部は歪む。現在の実装は単純な `z / h_max` マッピングのため、Ogive 先端のピクセル密度が低い
- **空白ピクセル**: FEM メッシュが疎な部分で空白 (0) が発生。本番環境では `cv2.inpaint` 等で補間が必要
- **解像度**: デフォルト 512×512。GLOBAL_SEED=50mm で ~6000 ノードなので十分な密度

---

## 4. U-Net (2D Segmentation)

**スクリプト**: `run_uv_2d.py`

### 4.1 前処理

FNO と **同一の UV マッピング** (`map_to_uv()`) を使用。入力は `(4, 512, 512)` の応力場画像。

### 4.2 モデル構造

```
入力 (B, 4, 512, 512)
  Encoder:
    Conv-BN-ReLU-Conv-BN-ReLU (4→64) → MaxPool
    Conv-BN-ReLU-Conv-BN-ReLU (64→128) → MaxPool
  Bottleneck:
    Conv-BN-ReLU-Conv-BN-ReLU (128→256)
  Decoder (Skip Connection):
    ConvTranspose (256→128) + concat(enc2) → Conv×2
    ConvTranspose (128→64) + concat(enc1) → Conv×2
  Output:
    Conv 1×1 (64→1) → BCEWithLogitsLoss
```

### 4.3 FNO との差異

| 項目 | FNO | U-Net |
|------|-----|-------|
| **受容野** | グローバル (FFT) | ローカル → Skip で大域化 |
| **解像度依存** | 解像度非依存 (理論上) | 固定解像度 |
| **パラメータ数** | 少 (~100K) | 中 (~1M) |
| **適性** | 物理場の滑らかな変化 | セグメンテーション境界の検出 |

---

## 5. LightGBM (勾配ブースティング)

**スクリプト**: `train_lightgbm.py`

### 5.1 前処理パイプライン — 幾何特徴量エンジニアリング

GNN/FNO とは異なり、**手動設計の特徴量** をテーブル形式で構築する。

```
nodes.csv + elements.csv + DOE (defect_params)
    → 円筒座標計算
    → 欠陥中心までの距離計算
    → メッシュ接続性特徴
    → 17次元特徴量テーブル (N_total, 17)
```

### 5.2 特徴量一覧 (17次元)

| # | 特徴量名 | 計算方法 | カテゴリ |
|---|---------|---------|---------|
| 1 | `theta_node_rad` | `atan2(z, x)` — ノードの周方向角度 | 位置 |
| 2 | `y_axial` | Y座標 (軸方向位置) | 位置 |
| 3 | `r_node` | `√(x²+z²)` — 半径方向位置 | 位置 |
| 4 | `theta_defect_rad` | 欠陥中心の θ (DOE から) | 欠陥メタ |
| 5 | `z_defect` | 欠陥中心の z (DOE から) | 欠陥メタ |
| 6 | `radius_defect` | 欠陥半径 (DOE から) | 欠陥メタ |
| 7 | `arc_to_defect` | `r_node × |θ_node - θ_defect|` — 円弧距離 | 距離 |
| 8 | `dy_to_defect` | `y - z_defect` — 軸方向距離 | 距離 |
| 9 | `surface_dist` | `√(arc² + dy²)` — 円筒展開面上の距離 | 距離 |
| 10 | `dist_ratio` | `surface_dist / radius_defect` | 距離 |
| 11 | `dist_ratio_sq` | `dist_ratio²` — 非線形特徴 | 距離 |
| 12 | `inside_zone` | `surface_dist ≤ radius ? 1 : 0` | 距離 |
| 13 | `node_degree` | メッシュ接続の次数 | メッシュ |
| 14 | `mean_edge_len` | 隣接エッジの平均長 | メッシュ |
| 15 | `std_edge_len` | 隣接エッジの長さの標準偏差 | メッシュ |
| 16 | `y_normalized` | `y / TOTAL_HEIGHT` — 正規化高さ | 位置 |
| 17 | `is_barrel` | `y ≤ H_BARREL ? 1 : 0` — Barrel/Ogive 判定 | 位置 |

### 5.3 距離計算アルゴリズム

`extract_odb_results.py` の `_is_node_in_defect()` と同一のロジック:
```python
# Abaqus revolve 座標系: Y=axial, XZ=radial
theta_node = atan2(z, x)
r_node = sqrt(x² + z²)
arc_mm = r_node * |theta_node - theta_center|
dy = y - z_center
dist = sqrt(arc² + dy²)
```

### 5.4 メッシュ特徴量の事前計算

メッシュトポロジーは全サンプル共通（欠陥の位置/サイズが異なるだけ）のため、メッシュ接続性特徴量は **1 回だけ計算して全サンプルで再利用**:

```python
# 要素接続から各ノードの次数と隣接エッジ長を計算
for elem in elements:
    for ni in elem:
        node_degree[ni] += 1
        for nj in elem:
            if ni != nj:
                neighbor_dists[ni].append(norm(coords[ni] - coords[nj]))
```

### 5.5 物理量の不使用

現在の LightGBM 実装は **ODB 物理量 (応力・変位・温度) を使用していない**。幾何特徴量と欠陥メタデータのみで空間的包含関係を学習する。これは GNN との比較における「幾何ベースライン」として位置づけられる。

---

## 6. モデル間の前処理比較

### 6.1 入力形式の比較

| モデル | 入力形式 | 次元 | トポロジー | 物理量 |
|--------|---------|------|-----------|--------|
| **GNN** | PyG Data (Graph) | (N, 34) + (2, E) + (E, 5) | FEM メッシュ接続 | ✅ 全量 |
| **PointNet** | Dense Tensor | (B, N, 34) | なし (全ノード対 Attention) | ✅ 全量 |
| **FNO** | 2D Grid | (B, 4, 512, 512) | 正規グリッド | 応力のみ |
| **U-Net** | 2D Grid | (B, 4, 512, 512) | 正規グリッド | 応力のみ |
| **LightGBM** | Tabular | (N, 17) | 次数+エッジ長のみ | ❌ 不使用 |

### 6.2 情報損失の比較

| 前処理ステップ | GNN | PointNet | FNO/U-Net | LightGBM |
|---------------|-----|----------|-----------|----------|
| **3D 座標** | 保持 | 保持 | UV 展開で歪み | 円筒座標に変換 |
| **メッシュ接続** | 完全保持 | 喪失 | 喪失 | 次数統計のみ |
| **法線・曲率** | 計算+保持 | 計算+保持 | 喪失 | 喪失 |
| **応力・変位** | 保持 | 保持 | 応力のみ保持 | 喪失 |
| **温度** | 保持 | 保持 | 喪失 | 喪失 |
| **繊維配向** | 計算+保持 | 計算+保持 | 喪失 | 喪失 |

### 6.3 計算コスト

| ステップ | GNN | PointNet | FNO/U-Net | LightGBM |
|---------|-----|----------|-----------|----------|
| **前処理** | 中 (法線・曲率計算) | 中 (同上) | 低 (UV マッピング) | 低 (距離計算) |
| **メモリ** | O(N + E) | O(B × N_max) | O(H × W) 固定 | O(N × F) |
| **学習** | 中 | 高 (Attention O(N²)) | 中 (FFT O(N log N)) | 低 |

---

## 7. 共通の前処理基盤

### 7.1 prepare_ml_data.py — データセットオーケストレーション

GNN と PointNet は同じ前処理済みデータを共有する:

```python
# 1. サンプルディレクトリをスキャン
sample_dirs = glob('dataset_output/sample_*')

# 2. 各サンプルで build_curvature_graph() を実行
for sample_dir in sample_dirs:
    df_nodes = pd.read_csv(sample_dir / 'nodes.csv')
    df_elems = pd.read_csv(sample_dir / 'elements.csv')
    data = build_curvature_graph(df_nodes, df_elems)
    all_data.append(data)

# 3. Train/Val 分割 (サンプル単位、データリーク防止)
indices = np.random.permutation(n)
train_data = [all_data[i] for i in indices[n_val:]]
val_data = [all_data[i] for i in indices[:n_val]]

# 4. 正規化統計量 (学習データのみから計算)
x_cat = torch.cat([d.x for d in train_data], dim=0)
mean, std = x_cat.mean(0), x_cat.std(0)
torch.save({'mean': mean, 'std': std}, 'norm_stats.pt')
```

### 7.2 データリーク防止

全モデルでサンプル単位の分割を実施:

| モデル | 分割手法 | 理由 |
|--------|---------|------|
| GNN / PointNet | `prepare_ml_data.py` でサンプルシャッフル | 同一メッシュのノードが train/val に分散するのを防止 |
| LightGBM | `GroupKFold(groups=sample_ids)` | 同上 |
| FNO / U-Net | `Fairing2DDataset` でサンプル単位 | 画像 1 枚 = 1 サンプル |

---

## 参考

- [Architecture](Architecture) — パイプライン概要、曲率計算アルゴリズムの数学的詳細
- [Dataset-Format](Dataset-Format) — CSV・PyG Data の列定義
- [Node-Features](Node-Features) — ノード特徴量の物理的意味
- [Defect-Generation-and-Labeling](Defect-Generation-and-Labeling) — FEM モデル生成・ラベル付けアルゴリズム
- [Cutting-Edge-ML](Cutting-Edge-ML) — 先端 ML 手法の適用可能性
