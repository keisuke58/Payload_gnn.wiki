[← Home](Home)

# Architecture: H3 フェアリング GNN-SHM パイプライン

> **日本語概要**: FEM (Abaqus) → CSV 抽出 → 曲率対応グラフ構築 (build_graph.py) → PyG Data → GNN 4 種 (GCN/GAT/GIN/SAGE) 学習 → 推論 API。Shell-Solid-Shell サンドイッチ構造、熱解析 (CTE 不整合) を含む。用語は [用語集](Vocabulary) を参照。

---

## 全体パイプライン

```
┌─────────────────────────────────────────────────────────────────────┐
│                         PIPELINE OVERVIEW                           │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Phase 1: FEM              Phase 2: Graph           Phase 3: GNN   │
│  ┌───────────────┐         ┌──────────────┐        ┌────────────┐  │
│  │ Abaqus/Standard│         │  PyG Graph   │        │  Training  │  │
│  │               │  CSV    │              │  .pt   │            │  │
│  │ Shell-Solid-  │───────→│ Curvature-   │──────→│ GCN / GAT  │  │
│  │ Shell Sandwich│  nodes  │ Aware Graph  │ Data   │ GIN / SAGE │  │
│  │ + Thermal     │  elems  │ Construction │        │            │  │
│  └───────────────┘         └──────────────┘        └─────┬──────┘  │
│         ↑                                                │         │
│         │                                                ↓         │
│  JAXA Literature                                  ┌────────────┐   │
│  (Thermal BCs,                                    │ Inference  │   │
│   Acoustic 147dB,                                 │ FastAPI    │   │
│   Separation Shock)                               │ predict_api│   │
│                                                   └────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

## ファイル構成

```
src/
├── generate_fairing_dataset.py   # Abaqus マクロ: FEM モデル生成 + 熱解析 + CSV出力
├── build_graph.py                # 曲率対応グラフ構築 (法線・主曲率・測地線距離)
├── preprocess_fairing_data.py    # FEM CSV → PyG Data 変換 + 正規化 + 分割
├── models.py                     # GNN アーキテクチャ定義 (4種)
├── train.py                      # 学習ループ (Focal Loss, CV, Early Stopping)
├── evaluate.py                   # 評価指標・ヒートマップ・比較
└── predict_api.py                # 推論 API (Python callable + FastAPI REST)
```

## FEM モデル: Shell-Solid-Shell Sandwich

**積層構造（17層）** — 詳細: [Layup-Structure](Layup-Structure)

| 部位 | 層数 | 厚さ | 構成 |
|------|------|------|------|
| Outer Skin | 8 plies | 1.0 mm | CFRP [45/0/-45/90]s (0.125 mm/ply) |
| Core | 1 | 38 mm | Al-5052 ハニカム |
| Inner Skin | 8 plies | 1.0 mm | CFRP [45/0/-45/90]s (0.125 mm/ply) |
| **合計** | **17層** | **40 mm** | |

![Layup Structure](https://raw.githubusercontent.com/keisuke58/Payload_gnn/main/wiki_repo/images/layup_structure.png)

```
     Outer Skin (S4RT)          CFRP [45/0/-45/90]s  1.0 mm (8 plies)
     ══════════════════
     ┃  Honeycomb Core  ┃       Al-5052 Orthotropic  38 mm
     ┃   (C3D8RT)       ┃
     ══════════════════
     Inner Skin (S4RT)          CFRP [45/0/-45/90]s  1.0 mm (8 plies)

     接続: Tie Constraints (Skin ↔ Core 接合面)
     温度: 外板 120℃ / 内板 20℃ / コア勾配 / 基準 25℃
```

### 解析ステップ

| Step | Type | 内容 |
|------|------|------|
| Initial | — | 変位BC（下端固定）+ 初期温度 T_REF=25℃ |
| Thermal | CoupledTempDisplacement (Steady) | 温度場適用 → CTE不整合による熱応力 |
| Load | Static | 軸圧縮 + 外圧 30kPa (Max Q) |

### 材料物性

**CFRP T300/914（温度依存）**:

| T (℃) | E1 (GPa) | E2 (GPa) | G12 (GPa) | CTE1 (/℃) | CTE2 (/℃) |
|--------|----------|----------|-----------|-----------|-----------|
| 25 | 135 | 10 | 5.0 | -0.3e-6 | 28e-6 |
| 100 | 133 | 9 | 4.5 | — | — |
| 150 | 130 | 7 | 3.8 | — | — |
| 200 | 125 | 5.5 | 3.2 | — | — |

**ハニカムコア (Al-5052)**: E3=1380 MPa, G13=310 MPa, CTE=23e-6 /℃

## GNN アーキテクチャ

4種のアーキテクチャを実装・比較:

| Model | 特徴 | 適用場面 |
|-------|------|---------|
| **GCN** | シンプルなスペクトル畳み込み | ベースライン |
| **GAT** | Attention機構で隣接ノードの重み付け | 欠陥境界の検出 |
| **GIN** | トポロジ識別力が最も高い | グラフ構造の活用 |
| **GraphSAGE** | サンプリングベース、大規模対応 | スケーラビリティ |

### 共通設定

- **損失関数**: Focal Loss (α=0.25, γ=2.0) — 健全ノード>>欠陥ノードの不均衡対策
- **Optimizer**: Adam (lr=1e-3, weight_decay=1e-5)
- **Scheduler**: CosineAnnealingLR
- **Early Stopping**: patience=20 (validation F1 based)
- **入力次元**: 動的検出（データから自動判定）

### ノード特徴量

**build_graph.py（曲率対応）: 34次元**

| Index | Feature | Dim | 説明 |
|-------|---------|-----|------|
| 0-2 | Position | 3 | x, y, z |
| 3-5 | Normal | 3 | nx, ny, nz |
| 6-9 | Curvature | 4 | κ1, κ2, H, K |
| 10-13 | Displacement | 4 | ux, uy, uz, u_mag |
| 14 | Temperature | 1 | temp |
| 15-20 | Stress | 6 | s11, s22, s12, smises, principal_stress_sum, thermal_smises |
| 21-23 | Strain | 3 | le11, le22, le12 |
| 24-26 | Fiber orientation | 3 | 周方向単位ベクトル |
| 27-31 | Layup | 5 | layup [0,45,-45,90]°, circum_angle |
| 32-33 | Node Type | 2 | boundary, loaded |

詳細: [Node-Features](Node-Features)

### 曲率計算の詳細アルゴリズム (`build_graph.py`)

#### 1. 法線推定 — 面積加重平均法

各ノードの法線ベクトルを、隣接する全三角形面の法線の **面積加重平均** で計算する。

```
各要素 (p0, p1, p2) に対して:
  e1 = p1 - p0,  e2 = p2 - p0
  面法線: n_face = e1 × e2  (正規化前)
  面積:   A = |n_face| / 2

各ノード i に対して:
  n_i = Σ(隣接面 f) n_face_f × A_f   ← 面積で重み付け
  n_i = n_i / |n_i|                    ← 正規化
```

面積加重により、大きな面の法線が支配的になり、メッシュ不均一性の影響を軽減する。

#### 2. 主曲率推定 — 離散 Weingarten 写像 (Shape Operator)

離散微分幾何学に基づき、各ノードの 1-ring 近傍から **形状演算子 (Shape Operator)** を最小二乗法でフィッティングする。

**ステップ 1: 局所接線座標系の構築**

```
ノード i に対して:
  ni = 法線ベクトル
  e1 = (p_neighbor[0] - p_i) を接線面に射影し正規化
  e2 = ni × e1  (正規化)
  → (e1, e2, ni) が局所直交座標系
```

**ステップ 2: 法曲率の計算 (各近傍ノード j)**

```
  d  = p_j - p_i           (位置差)
  dn = n_j - n_i           (法線差)
  kn = -dn · d / |d|²      (法曲率: normal curvature)
```

**ステップ 3: 2×2 形状行列のフィッティング**

接線座標 `(u1, u2)` 上で、形状行列 `S = [[a, b], [b, c]]` を定義。法曲率は方向依存：

```
  u1 = d · e1 / |d|,  u2 = d · e2 / |d|
  kn = a·u1² + 2b·u1·u2 + c·u2²
```

全近傍点 (≥3 点) から `[a, b, c]` を最小二乗法 (`np.linalg.lstsq`) でフィッティング。

**ステップ 4: 主曲率の抽出 (2×2 行列の固有値)**

```
  trace = a + c
  det   = ac - b²
  disc  = trace² - 4·det

  κ₁ = (trace + √disc) / 2   (最大主曲率)
  κ₂ = (trace - √disc) / 2   (最小主曲率)
  H  = (κ₁ + κ₂) / 2         (平均曲率)
  K  = κ₁ · κ₂               (ガウス曲率)
```

**Barrel 部** では H ≈ 1/(2R) ≈ 1.9×10⁻⁴ mm⁻¹、K ≈ 0。**Ogive 部** では H, K ともに非零。

#### 3. 測地線距離 — メッシュ上の Dijkstra 最短経路

```
1. メッシュのエッジ接続から疎グラフを構築 (重み = ユークリッド距離)
2. scipy.sparse.csgraph.shortest_path (Dijkstra) で最短経路距離を計算
3. 各エッジの測地線距離 = ソースノードから宛先ノードへの最短経路長
```

ノード数 < 100,000 のメッシュでのみ計算。大規模メッシュではスキップされユークリッド距離で代替。

#### 4. 繊維配向ベクトル

CFRP の異方性を表現するため、各ノードの **周方向単位ベクトル** を計算：

```
  r = √(x² + z²)   (XZ 平面上の半径)
  fiber_circum = (-z/r, 0, x/r)   ← 周方向 (Y軸周りの接線方向)
```

Abaqus Revolve 座標系 (Y=axial, XZ=radial) に準拠。

**preprocess_fairing_data.py（簡易版）: 12次元**

| Index | Feature | Dim |
|-------|---------|-----|
| 0-2 | Position | 3 |
| 3-6 | Stress | 4 |
| 7-9 | Node Type | 3 |
| 10-11 | **Thermal** | **2** |

### エッジ特徴量

| Feature | Dim | 説明 |
|---------|-----|------|
| Relative position | 3 | Δx, Δy, Δz |
| Euclidean distance | 1 | ||Δr|| |
| Normal angle | 1 | 法線間角度 |
| Geodesic distance | 1 | メッシュ上最短経路（オプション） |

## 推論 API

```
POST /predict
  Input:  nodes.csv + elements.csv
  Output: {
    "defect_nodes": [node_id, ...],
    "center": [x, y, z],
    "confidence": 0.95,
    "heatmap": [prob_per_node]
  }

GET /health → {"status": "ok"}
```
