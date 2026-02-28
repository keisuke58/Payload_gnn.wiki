[← Home](Home)

# 欠陥生成とラベル付け — Defect Generation & Labeling

> 最終更新: 2026-02-28

H3 フェアリング FEM データセットにおける**デボンディング欠陥**の生成方法と、ノード単位の**defect_label** 付与ルールをまとめる。

---

## 1. 想定する欠陥

### 1.1 欠陥タイプ

| 種類 | 界面 | 発生要因 | 本プロジェクト |
|------|------|----------|-----------------|
| **製造時接着不良** | 外スキン-コア | OoA 接着の不完全固化、異物混入 | **対象** (debonding) |
| **製造時接着不良** | 内スキン-コア | 同上 | **対象** (inner_debond) |
| **異物混入** | コア内 | FOD | **対象** (fod) |
| **衝撃損傷** | 両面 | 取扱い、異物衝突 | **対象** (impact) |
| **積層内層間剥離** | 積層内 | デラミネーション | **対象** (delamination) |
| **熱応力による進展** | 外スキン-コア | CTE 不整合 | **対象** (thermal_progression) |
| **音響疲労** | 外スキン-コア | 打ち上げ 147–148 dB | **対象** (acoustic_fatigue) |

**F8 事故の示唆**: 製造検査で PSS 4個全てに想定を超える剥離を確認。製造時接着不良が有力要因。

詳細は [Extended-Defect-Types](Extended-Defect-Types) を参照。

### 1.2 モデル化

- **界面**: **外スキン-コア (outer)** に限定
- **形状**: **円形パッチ**（製造不良の典型的モデル化）
- **FEM 表現**: パーティショニングで欠陥ゾーンを定義 → Tie 制約の部分解除（計画）

---

## 2. パラメータ生成 (DOE)

### 2.1 円筒座標

欠陥は円筒座標 `(θ, z, r)` で定義:

| パラメータ | 範囲 | 単位 | 根拠 |
|------------|------|------|------|
| **theta_deg** | 5° – 55° | deg | 対称端 (0°, 60°) からマージン |
| **z_center** | 800 – 4200 | mm | クランプ端・上端を回避（Barrel 5 m） |
| **radius** | 50 – 400 | mm | サイズ階層に応じて設定（メッシュ整合） |

### 2.2 サイズ階層（層化サンプリング）

| 階層 | 半径 (mm) | 想定 | 割合 | 欠陥ノード数目安 |
|------|-----------|------|------|-----------------|
| **Small** | 50–100 | GLOBAL_SEED=50mm で ~35-300 ノード | 25% | ~35–300 |
| **Medium** | 100–150 | 在役検出可能 | 40% | ~300–700 |
| **Large** | 150–250 | 重大、進展リスク | 30% | ~700–2000 |
| **Critical** | 250–400 | 破壊直前スケール | 5% | >2000 |

> **注**: 最小半径 50mm は GLOBAL_SEED=50mm + DEFECT_SEED=15mm で十分な欠陥ノード数（~35個）を確保するための制約。

### 2.3 欠陥タイプ別の割当比率

| タイプ | 割合 | 型別パラメータ |
|--------|------|---------------|
| `debonding` | 25% | — |
| `fod` | 15% | stiffness_factor: 5–20 |
| `impact` | 15% | damage_ratio: 0.1–0.5 |
| `delamination` | 15% | delam_depth: 0.2–0.8 |
| `inner_debond` | 10% | — |
| `thermal_progression` | 10% | — |
| `acoustic_fatigue` | 10% | fatigue_severity: 0.2–0.5 |

### 2.4 サンプリング方法

- **θ, z**: Latin Hypercube Sampling (LHS) で一様にカバー
- **radius**: 各階層内で一様乱数
- **型割当**: シャッフルしてサイズ層に分散
- **開口部除外**: 欠陥が開口部と重複する場合は拒絶サンプリングで再生成

#### 開口部定義

| 開口部 | z (mm) | θ (°) | 半径 (mm) | モード |
|--------|--------|-------|----------|--------|
| AccessDoor | 1500 | 30 | 650 | `--opening default` |
| HVAC_Door | 2500 | 20 | 200 | `--opening realistic` |
| RF_Window | 4000 | 40 | 200 | `--opening realistic` |
| Vent_1 | 300 | 15 | 50 | `--opening realistic` |
| Vent_2 | 300 | 45 | 50 | `--opening realistic` |

重複判定: 円筒展開面上の距離 `dist < r_defect + r_opening` で拒絶。

```bash
python src/generate_doe.py --n_samples 100 --output doe_100.json
python src/generate_doe.py --n_samples 100 --opening realistic --output doe_realistic.json
```

---

## 3. FEM モデル生成の詳細アルゴリズム (`generate_fairing_dataset.py`)

### 3.1 ジオメトリ生成 — Revolve 方式

3 つのパートを **スケッチ → Revolve** で生成する。Abaqus の座標系は **Y=軸方向 (axial)、XZ=半径平面**。

#### Tangent Ogive 計算

Barrel と Ogive（ノーズコーン）を接続する曲面の曲率半径 ρ は以下で算出：

```
ρ = (R² + L²) / (2R)
```

- `R = 2600 mm` (フェアリング半径)
- `L = H_NOSE = 5400 mm` (オジャイブ部高さ)
- 弧の中心: `x_c = R - ρ` (回転軸方向のオフセット)

任意の軸方向位置 z におけるフェアリング半径：
```python
def get_radius_at_z(z):
    if z <= H_BARREL:     return RADIUS                     # Barrel 部: 一定半径
    else:                 return x_c + sqrt(ρ² - z_local²)  # Ogive 部: 弧
```

#### パート構成 (3 パート)

| パート | タイプ | Revolve | スケッチ形状 |
|--------|--------|---------|-------------|
| **Part-InnerSkin** | Shell (`BaseShellRevolve`) | 60° | Barrel: 直線 `(R, 0)→(R, H_B)` + Ogive: 直線近似 `(R, H_B)→(0, H_total)` |
| **Part-Core** | Solid (`BaseSolidRevolve`) | 60° | 閉ループ: 内径弧 + 外径弧 (`R → R+38mm`) + 端部線分。Ogive 部は `ArcByCenterEnds` で真の弧 |
| **Part-OuterSkin** | Shell (`BaseShellRevolve`) | 60° | Barrel: 直線 `(R+38, 0)→(R+38, H_B)` + Ogive: `ArcByCenterEnds` で弧 |

```
  Revolve 60° (1/6 セクション)
  ─────────────────────────
  Y (axial) ↑
            │    ╱ Ogive Arc (外板)
            │  ╱
            │╱──── H_BARREL = 5000 mm
            │ │
            │ │ Barrel (円筒)
            │ │
  ──────────┘─┘── Z=0 (基部)
  X=0     R  R+38
```

**設計上の注意**: InnerSkin の Ogive 部は直線近似（`s1.Line`）、Core と OuterSkin は弧（`ArcByCenterEnds`）。InnerSkin は直線近似でもシェル要素で十分な精度を持つ。

### 3.2 メッシュ生成パラメータ

| パラメータ | 値 | 根拠 |
|-----------|-----|------|
| **GLOBAL_SEED** | 50 mm | Medium 以上の欠陥 (r≥25mm) を h≤D/2 で解像。~2 min/sample |
| **DEFECT_SEED** | 15 mm | 欠陥近傍のローカル細分化 |
| **seedEdgeBySize** | FINER 制約 | 欠陥ゾーン ± 150mm マージンの全エッジに適用 |

```
メッシュサイズ選定基準: h ≤ D/2 (欠陥直径の半分以下)
  50 mm → D≥100mm (Medium+) 解像可能
  15 mm → D≥30mm (Small+) を欠陥近傍で解像
```

**ローカル細分化の実装**:
```python
# 欠陥ゾーン ± margin(150mm) のバウンディングボックス内のエッジを選択
edges = inst.edges.getByBoundingBox(
    xMin=-r_box, xMax=r_box, yMin=z1, yMax=z2, zMin=-r_box, zMax=r_box)
a.seedEdgeBySize(edges=edges, size=DEFECT_SEED, constraint=FINER)
```

### 3.3 パーティショニング（欠陥ゾーン分割）

欠陥パラメータ `(z_center, theta_deg, radius)` から **4 枚の Datum Plane** でパートを分割。セクション割当のための幾何分割であり、メッシュ分割とは独立。

```
4 Datum Planes:
  dp_z1: XZPLANE offset = z_center - radius   (軸方向下端)
  dp_z2: XZPLANE offset = z_center + radius   (軸方向上端)
  dp_t1: Y軸と cos(θ-Δθ), sin(θ-Δθ) を通る平面 (周方向下端)
  dp_t2: Y軸と cos(θ+Δθ), sin(θ+Δθ) を通る平面 (周方向上端)
```

Δθ の計算: `Δθ = min(radius / r_local, 30°)` — 弧長から角度幅を換算。

3 パート全て（InnerSkin, Core, OuterSkin）をパーティショニングする。Shell パートは `PartitionFaceByDatumPlane`、Solid パートは `PartitionCellByDatumPlane` を使用。

### 3.4 セクション割当と欠陥表現

**欠陥の物理表現**: Tie 制約の解除ではなく、**材料物性の劣化** で欠陥を表現する。欠陥ゾーン内のフェイス/セルに、健全材料とは異なるセクションを再割当する。

| 欠陥タイプ | 劣化対象 | 劣化モデル |
|-----------|---------|-----------|
| `debonding` | 外板スキン | E1, E2, G すべて **×0.01** |
| `inner_debond` | 内板スキン | 同上 |
| `fod` | コア | 剛性 **×10**、密度 ×4、CTE=12e-6 |
| `impact` | 外板+コア | 外板: E2,G **×0.3**。コア: E3,G13,G23 **×0.1** |
| `delamination` | 外板スキン | G **×(1-depth)**、E2 は depth 依存 |
| `thermal_progression` | 外板スキン | E,G **×0.05**、CTE を 8e-6 に増大 |
| `acoustic_fatigue` | 外板スキン | severity 依存 (デフォルト 0.35) |

フェイス/セルが欠陥ゾーン内かの判定は `is_face_in_defect_zone()` で、`face.pointOn[0]`（重心座標）と円筒展開面距離を使用（4.1 節の defect_label 判定と同じアルゴリズム）。

### 3.5 解析ステップと熱荷重

```
Step-1: StaticStep
  温度荷重は INP ポストプロセッシングで付与 (patch_inp_thermal.py)
  初期温度: 全パート 20°C
  外板: z 依存プロファイル (100–220°C)
  内板: 20°C (均一) / コア: 70°C (均一)
  → CTE 不整合 (CFRP 2e-6 vs Al 23e-6) による熱応力を生成
```

#### z 依存外板温度プロファイル (`patch_inp_thermal.py`)

空力加熱の物理モデル（Max Q 時）に基づく非均一温度分布:

```python
def t_outer_profile(z):
    if z <= 5000:   # Barrel 部
        return 100.0 + 30.0 * (z / 5000)       # 100→130°C (線形)
    else:            # Ogive 部
        z_ogive = (z - 5000) / 5400
        return 130.0 + 90.0 * z_ogive ** 1.5    # 130→220°C (非線形)
```

| 位置 | z (mm) | 外板温度 (°C) | 物理的根拠 |
|------|--------|-------------|-----------|
| 基部 | 0 | 100 | 機体接合部、適度な加熱 |
| Barrel 中央 | 2500 | 115 | 緩やかな上昇 |
| Ogive 遷移 | 5000 | 130 | Barrel/Ogive 境界 |
| Ogive 中央 | 7500 | 160 | 加速度的上昇 |
| ノーズ先端 | 10400 | 220 | 停滞点加熱 (stagnation) |

**4 段階の INP パッチ処理**:
1. `*Initial Conditions, type=TEMPERATURE` — 全パート 20°C
2. `*Element Output` に LE（ひずみ）を追加
3. `*Node Output` に NT（節点温度）を追加
4. `*Temperature` ブロック — 外板ノードごとの z 依存温度

**フォールバック**: ノード座標パースに失敗した場合は均一 120°C を適用。

ジョブ実行後、ODB ファイルから応力・変位・温度を抽出する（`extract_odb_results.py`）。

---

## 4. ラベル付け (defect_label)

### 4.1 幾何学的判定

ノード `(x, y, z)` が欠陥円内かどうかは、**円筒面上の距離**で判定。

**座標系**: Abaqus Revolve では Y=軸方向、X-Z=半径平面。
- `r_node = sqrt(x² + z²)`
- `θ_node = atan2(z, x)` [rad]
- `z_axial = y`（軸方向位置）

```
arc_mm   = r_node × |θ_node − θ_center|
dz       = z_axial − z_center
dist     = sqrt(arc² + dz²)

defect_label = 1  if dist ≤ radius  else 0
```

- **arc_mm**: 円周方向の弧長 (mm)
- **dz**: 軸方向の差 (mm)
- **dist**: 円筒展開面上のユークリッド距離

### 4.2 実装箇所

| スクリプト | 役割 |
|------------|------|
| `extract_odb_results.py` | ODB 抽出時に `--defect_json` から defect_label を付与 |
| `scripts/add_defect_labels.py` | 既存 nodes.csv に後から defect_label を付与 |

### 4.3 出力形式

**nodes.csv**:
```
node_id,x,y,z,ux,uy,uz,temp,defect_label
1,1319.0,5000.0,2284.575,...,0
2,...,1
```

**metadata.csv**:
```
key,value
defect_type,debonding
n_defect_nodes,42
theta_deg,38.1
z_center,895.0
radius,17.0
```

### 4.4 健全ベースライン

`defect_params` が無い場合（healthy_baseline）:
- 全ノード `defect_label = 0`
- `metadata.csv`: defect_type=healthy, n_defect_nodes=0

---

## 5. パイプライン

```
generate_doe.py          → doe_100.json (欠陥パラメータ)
       ↓
run_batch.py             → 各サンプルごとに:
       ├─ generate_fairing_dataset.py  (FEM モデル生成)
       ├─ extract_odb_results.py --defect_json  (ODB → CSV + defect_label)
       └─ metadata.csv 出力
       ↓
build_graph.py           → PyG Data (y = defect_label)
```

### 既存データへのラベル付与

```bash
python scripts/add_defect_labels.py --doe doe_100.json --data_dir dataset_output
```

---

## 6. 参考文献

- [DEFECT_PLAN](docs/DEFECT_PLAN.md) — 欠陥挿入計画（JAXA 研究者向け）
- [JAXA-Fairing-Specs](JAXA-Fairing-Specs) — H3 フェアリング仕様
- [Dataset-Format](Dataset-Format) — データセット仕様（nodes.csv 列定義）
- [Defect-Occurrence-Probability-and-Dataset-Ratio](Defect-Occurrence-Probability-and-Dataset-Ratio) — 発生確率・データセット割合の推奨値
