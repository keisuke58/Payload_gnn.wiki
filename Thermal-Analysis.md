[← Home](Home)

# Thermal Analysis: 熱解析統合

## 概要

JAXA文献値に基づく熱環境データをAbaqus FEMモデルに統合し、熱応力をGNNの入力特徴量として追加。CFDは行わず、文献値ベースの境界条件を使用する方針。

## 設計判断

| 判断項目 | 選択 | 理由 |
|---------|------|------|
| CFD vs 文献値 | **文献値** | プロジェクト主目的（GNN-SHM）とずれる。コスパ悪い |
| 逐次 vs 完全連成 | **逐次（2ステップ）** | 熱→構造の一方向連成で十分 |
| 定常 vs 非定常 | **定常（ピーク温度）** | 最悪条件の熱応力を捕捉。SHM学習には十分 |
| GNN特徴量 | **+2次元** | temperature + thermal_smises |

## 熱環境パラメータ

```python
TEMP_INITIAL   = 20.0   # ℃  初期温度（応力フリー）
TEMP_INNER     = 20.0   # ℃  内板表面（均一）
TEMP_CORE      = 70.0   # ℃  ハニカムコア（均一）
# 外板: z 依存プロファイル 100–220°C (patch_inp_thermal.py)
```

### 温度分布

外板温度は軸方向位置 z に依存する非均一分布（空力加熱モデル）:

```
        R_OUTER (100–220℃, z依存)
        ┃ Outer Skin ┃  ← z依存: 基部100°C → ノーズ220°C
        ┃════════════┃
        ┃            ┃
        ┃  Core      ┃  ← 均一 70°C
        ┃            ┃
        ┃════════════┃
        ┃ Inner Skin ┃  ← 均一 20°C
        R_INNER (20℃)
```

### z 依存外板温度プロファイル (`patch_inp_thermal.py`)

```python
def t_outer_profile(z):
    """Max Q 時の空力加熱モデル"""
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

## CFRP 熱物性 (T300/914)

| Property | Value | Unit |
|----------|-------|------|
| Density | 1.58e-9 | t/mm³ |
| Conductivity (fiber) | 7.0e-3 | mW/(mm·℃) |
| Conductivity (transverse) | 0.8e-3 | mW/(mm·℃) |
| Specific Heat | 9.0e+8 | mm²/(s²·℃) |
| CTE (fiber) | **-0.3e-6** | /℃ |
| CTE (transverse) | **28.0e-6** | /℃ |

### 温度依存弾性率

| T (℃) | E1 (MPa) | E2 (MPa) | ν12 | G12 (MPa) |
|--------|----------|----------|-----|-----------|
| 25 | 135,000 | 10,000 | 0.30 | 5,000 |
| 100 | 133,000 | 9,000 | 0.30 | 4,500 |
| 150 | 130,000 | 7,000 | 0.29 | 3,800 |
| 200 | 125,000 | 5,500 | 0.28 | 3,200 |

> E2（マトリクス支配）は150℃で30%低下 — 剥離に直結

## ハニカムコア熱物性 (Al-5052)

| Property | Value | Unit |
|----------|-------|------|
| Density | 4.8e-11 | t/mm³ |
| Conductivity | 1.5e-3 | mW/(mm·℃) |
| Specific Heat | 9.0e+8 | mm²/(s²·℃) |
| CTE | **23.0e-6** | /℃ |

## CTE不整合と熱応力

CFRP横方向CTE (28e-6) と Al CTE (23e-6) の差（代表温度 130°C で計算）:

```
ΔαΔT ≈ (28 - 23) × 10⁻⁶ × (130 - 20) = 5.50 × 10⁻⁴
σ_thermal ≈ E₂ × ΔαΔT ≈ 10,000 × 5.50e-4 ≈ 5.50 MPa
```

→ 界面に ~5.5 MPa のせん断応力が発生（物理的に妥当）
→ ノーズ先端 (220°C) では ΔαΔT ≈ 10⁻³、σ ≈ 10 MPa に増大

## Abaqus 実装

### 要素タイプ（連成温度-変位対応）

| 変更前 | 変更後 | 用途 |
|--------|--------|------|
| S4R | **S4RT** | 外板・内板（シェル） |
| S3 | **S3T** | 三角形シェル |
| C3D8R | **C3D8RT** | コア（ソリッド） |
| C3D6 | **C3D6T** | ウェッジ |
| C3D4 | **C3D4T** | テトラ |

### 解析ステップ

```
Initial  →  Step-1 (Static + Temperature patch)
  T_INIT=20℃   patch_inp_thermal.py で *Temperature 挿入
               → CTE不整合による熱応力発生
               → S, U, NT, LE, COORD 出力
```

> **注**: 現行は Coupled Temp-Disp ではなく Static ステップ + INP ポストパッチ方式。
> `patch_inp_thermal.py` が *Temperature ブロックを INP に挿入し、ノードごとの温度を指定。

### INP パッチ処理の詳細 (`patch_inp_thermal.py`)

`generate_fairing_dataset.py` が `--no_run` で生成した INP ファイルに対し、4段階のパッチを適用:

| ステージ | パッチ内容 | 挿入位置 |
|---------|-----------|---------|
| **1. 初期温度** | `*Initial Conditions, type=TEMPERATURE` — 全パート 20°C | `** MATERIALS` の直前 |
| **2. LE 追加** | `*Element Output` に LE（ひずみ）を追加 | 既存の S 変数の後に挿入 |
| **3. NT 追加** | `*Node Output` に NT（節点温度）を追加 | 既存の U, RF の後に挿入 |
| **4. 温度荷重** | `*Temperature` ブロック — 外板ノードごとの z 依存温度 | `*Static` ブロックの直後 |

**ステージ 4 の詳細**:
1. INP 内の `*Instance` ブロックからノード座標をパース
2. インスタンス名で分類: `OuterSkin` → z依存、`InnerSkin` → 20°C、`Core` → 70°C、`Frame` → 20°C
3. 外板ノードごとに `Instance.NodeID, T(z)` を出力（数千行）
4. **フォールバック**: ノードパースに失敗した場合は均一 120°C を適用

### Field Output

Step-1 で以下を出力（パッチ後）:
- `S` — 応力テンソル
- `LE` — ひずみテンソル（パッチで追加）
- `U` — 変位
- `NT` — 節点温度（パッチで追加）
- `COORD` — 節点座標

## CSV出力 → GNN連携

`export_results_csv()` が ODB から以下をCSVに出力:

| 列名 | ソース | 説明 |
|------|--------|------|
| node_id | — | ノードID |
| x, y, z | Load step COORD | 座標 |
| s11, s22, s12 | Load step S | 機械+熱 複合応力 |
| dspss | Load step S | 応力マグニチュード |
| **temperature** | **Thermal step NT** | **節点温度** |
| **thermal_smises** | **Thermal step S (Mises)** | **熱応力のみのMises** |
| defect_label | 外部入力 | 0–7 マルチクラス（0=healthy, 1–7=各欠陥タイプ） |

## GNN特徴量への統合

### 後方互換性

- `temperature`/`thermal_smises` 列がCSVにあれば読み込み、なければスキップ
- 旧データ (熱なし): 16次元 / 10次元のまま動作
- 新データ (熱あり): 18次元 / 12次元

### 正規化

Z-score正規化がfeature-wiseで適用されるため、温度(20-220℃)と応力(0-1000+ MPa)のスケール差は自動的に処理される。

## 検証チェックリスト

- [ ] Abaqus実行: 外板100-220℃ (z依存)、内板20℃、コア70℃を確認
- [ ] CSV出力: temperature列(20-220℃), thermal_smises列(非負), defect_label列(0-7)
- [ ] GNN入力: `data.x.shape` = (N, 34) or (N, 12)
- [ ] 後方互換: 旧CSV → (N, 16) or (N, 10) のまま動作
- [ ] 学習比較: 熱特徴量あり/なしでF1スコア比較
