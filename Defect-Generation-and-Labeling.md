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

### 2.4 サンプリングアルゴリズム (`generate_doe.py`)

#### 全体フロー

```
入力: n_samples, defect_types, type_fractions, opening_params, seed
  ↓
1. Healthy baseline 生成 (n_healthy 個)
  ↓
2. 欠陥タイプ別サンプル数の算出 (TYPE_FRACTIONS × n_samples)
  ↓
3. サイズ階層別サンプル数の算出 (SIZE_TIERS × n_samples)
  ↓
4. LHS で (θ, z) 座標を n_samples 個生成
  ↓
5. 各階層内で半径 r を一様乱数で生成
  ↓
6. 型割当をシャッフルしてサイズ層に分散
  ↓
7. 型別パラメータ (stiffness_factor 等) を乱数で生成
  ↓
出力: doe_params.json
```

#### LHS + 拒絶サンプリング

```python
# scipy.stats.qmc.LatinHypercube(d=2, seed=seed)
# 2次元 (θ, z) の空間を LHS で準ランダムに充填
sampler = LatinHypercube(d=2, seed=seed)
unit = sampler.random(n=batch_size)  # [0,1]² の準一様点

# スケーリング
theta = THETA_RANGE[0] + unit[:,0] * (THETA_RANGE[1] - THETA_RANGE[0])  # 5–55°
z     = Z_RANGE[0]     + unit[:,1] * (Z_RANGE[1] - Z_RANGE[0])          # 800–4200 mm
```

**拒絶条件**: 開口部との重複判定
```
dist = sqrt(Δz² + arc²)    # arc = R × |Δθ|, R = 2600 mm
reject if dist < r_defect + r_opening
```

最大 `n_samples × 20` 回試行。足りない場合は均一乱数でフォールバック。

#### 型別パラメータの乱数生成

型固有のパラメータは指定範囲内で一様乱数:
```python
TYPE_PARAM_RANGES = {
    'fod':              {'stiffness_factor': (5.0, 20.0)},
    'impact':           {'damage_ratio': (0.1, 0.5)},
    'delamination':     {'delam_depth': (0.2, 0.8)},
    'acoustic_fatigue': {'fatigue_severity': (0.2, 0.5)},
}
# debonding, inner_debond, thermal_progression は追加パラメータなし
```

#### 出力 JSON 構造

```json
{
  "n_total": 100,
  "n_healthy": 0,
  "n_defective": 100,
  "defect_types": ["debonding", "fod", ...],
  "type_counts": {"debonding": 25, "fod": 15, ...},
  "opening_params": {...},
  "bounds": {
    "theta_deg": [5.0, 55.0],
    "z_center": [800.0, 4200.0],
    "radius_tiers": [{"name": "Small", "min": 50, "max": 100, "frac": 0.25}, ...]
  },
  "samples": [
    {"id": 0, "job_name": "H3_Debond_0000",
     "defect_params": {"defect_type": "debonding", "theta_deg": 38.1, "z_center": 895.0, "radius": 72.5},
     "size_tier": "Small"},
    ...
  ]
}
```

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
       ├─ generate_fairing_dataset.py --no_run  (CAE: FEM モデル → INP 出力)
       ├─ patch_inp_thermal.py                  (INP パッチ: 熱荷重挿入)
       ├─ abaqus job=...                        (ソルバー実行)
       ├─ extract_odb_results.py --defect_json  (ODB → CSV + defect_label)
       └─ cleanup                               (中間ファイル削除)
       ↓
build_graph.py           → PyG Data (y = defect_label)
```

### 5.1 バッチ実行フロー詳細 (`run_batch.py`)

各サンプルに対して以下の 5 ステップを逐次実行する:

#### Step 1: CAE モデル生成
```
abaqus cae noGUI=generate_fairing_dataset.py -- \
    --param_file defect_params_XXXX.json \
    --job_name H3_Debond_XXXX \
    --no_run                    ← INP のみ出力、ジョブ実行しない
    --project_root /path/to/project
```

- `--no_run` フラグにより CAE は INP を出力して終了
- `--gen_script simple|realistic` で生成スクリプトを切替
  - `simple`: `generate_fairing_dataset.py`（3パート、開口部なし）
  - `realistic`: `generate_realistic_dataset.py`（開口部+リングフレーム+Tie制約）
- `--global_seed`, `--defect_seed` でメッシュサイズを上書き可能

#### Step 2: INP パッチ + ジョブ実行
```python
# (a) 熱荷重パッチ
python scripts/patch_inp_thermal.py Job-XXXX.inp

# (b) Abaqus ソルバー実行
abaqus job=Job-XXXX input=Job-XXXX.inp cpus=4
```

#### Step 3: ソルバー完了待機
`.sta` ファイルをポーリングして完了を確認:

| パラメータ | 値 | 説明 |
|-----------|-----|------|
| ポーリング間隔 | 5 秒 | `time.sleep(5)` |
| タイムアウト | 7200 秒 (2h) | ファインメッシュ対応 |
| 成功判定 | `COMPLETED SUCCESSFULLY` | .sta ファイル内文字列 |
| 失敗判定 | `HAS NOT BEEN COMPLETED` / `ABORTED` | 即座に失敗扱い |

#### Step 4: ODB 抽出（リトライ付き）

ODB ファイルの準備完了を 3 段階で確認:
1. **ODB 出現待機**: 最大 30 秒（1秒間隔）
2. **ロックファイル解放**: `.lck` ファイルが消えるまで最大 60 秒
3. **ファイルサイズ安定化**: サイズが 2 回連続で同じになるまで（0.5秒間隔）

抽出は **最大 3 回リトライ**（15秒間隔）:
```
abaqus python extract_odb_results.py \
    --odb /abs/path/Job-XXXX.odb \
    --output /abs/path/sample_XXXX \
    --defect_json /abs/path/defect_params_XXXX.json
```

#### Step 5: クリーンアップ

| 削除対象 | 拡張子 |
|---------|--------|
| ソルバー出力 | `.dat`, `.msg`, `.com`, `.prt`, `.sim` |
| 状態ファイル | `.sta`, `.lck` |
| 中間ファイル | `.023`, `.mdl`, `.stt`, `.res` |
| ODB | `.odb`（`--keep_odb` 未指定時） |
| パラメータ | `defect_params_XXXX.json` |

`--keep_inp` 指定時は INP を `sample_XXXX/model.inp` にコピー。

#### バッチ制御オプション

| オプション | 説明 |
|-----------|------|
| `--resume` / 自動スキップ | `nodes.csv` 存在時にスキップ |
| `--force` | 既存サンプルを上書き再生成 |
| `--start N --end M` | サンプル範囲指定 |
| `--dry_run` | コマンド表示のみ |
| `--strict` | 全物理量ゼロ時に抽出失敗扱い |

### 5.2 ODB 抽出アルゴリズム (`extract_odb_results.py`)

Abaqus Python 環境で実行。ODB ファイルからノード単位・要素単位のデータを CSV に変換。

#### インスタンス選択
1. `PART-OUTERSKIN-1` を探索
2. 見つからない場合: 名前に `OUTER` を含むインスタンスにフォールバック
3. それもない場合: 最初のインスタンスを使用

#### ノードデータ抽出

```
ODB Frame (最終フレーム) から:
  U (変位)         → getSubset(region=instance) → {nodeLabel: (ux,uy,uz)}
  NT/NT11/TEMP     → getSubset(region=instance) → {nodeLabel: temperature}
  S (応力)         → getSubset(region=instance, position=ELEMENT_NODAL)
  LE (ひずみ)      → getSubset(region=instance, position=ELEMENT_NODAL)
```

**応力の平均化**: 応力は `ELEMENT_NODAL` 位置で取得し、同一ノードに隣接する複数の要素値を平均:
```python
# 各ノードに対して: s11_avg = Σ(s11_elem) / n_elements
node_stress[nid] = [sum_s11, sum_s22, sum_s12, sum_mises, count]
# → 最終的に count で割って平均
```

**S テンソルのインデックス**: シェル要素 `(S11, S22, S33, S12, S13, S23)` の場合:
- `s11 = data[0]`, `s22 = data[1]`, `s12 = data[3]`（S33 をスキップ）
- 3成分のみの場合: `s12 = data[2]`

#### マルチクラス欠陥ラベル

`--defect_json` で渡されたパラメータに基づきラベル付与:

```python
DEFECT_TYPE_MAP = {
    'healthy': 0, 'debonding': 1, 'fod': 2, 'impact': 3,
    'delamination': 4, 'inner_debond': 5,
    'thermal_progression': 6, 'acoustic_fatigue': 7
}
```

ノードが欠陥円内かの判定 → `defect_type` に応じた整数ラベル (1–7) を付与。

#### 派生フィールド
- `u_mag = sqrt(ux² + uy² + uz²)` — 変位の大きさ
- `thermal_smises = smises` — 全荷重が熱荷重のため、熱 von Mises ≈ 全 von Mises

#### --strict モード

全 `ux, uy, uz` が 1e-12 未満かつ温度が 20°C 付近の場合、ODB に熱荷重が適用されていないと判断してエラー終了。

#### 出力ファイル

| ファイル | 内容 |
|---------|------|
| `nodes.csv` | 18列: node_id, x,y,z, ux,uy,uz, u_mag, temp, s11,s22,s12, smises, thermal_smises, le11,le22,le12, defect_label |
| `elements.csv` | 7列: elem_id, elem_type, n1,n2,n3,n4, mises_avg |
| `metadata.csv` | key-value: defect_type, defect_type_id, n_defect_nodes, n_total_nodes, instance, パラメータ |

### 5.3 既存データへのラベル付与

```bash
python scripts/add_defect_labels.py --doe doe_100.json --data_dir dataset_output
```

---

## 6. 参考文献

- [DEFECT_PLAN](docs/DEFECT_PLAN.md) — 欠陥挿入計画（JAXA 研究者向け）
- [JAXA-Fairing-Specs](JAXA-Fairing-Specs) — H3 フェアリング仕様
- [Dataset-Format](Dataset-Format) — データセット仕様（nodes.csv 列定義）
- [Defect-Occurrence-Probability-and-Dataset-Ratio](Defect-Occurrence-Probability-and-Dataset-Ratio) — 発生確率・データセット割合の推奨値
