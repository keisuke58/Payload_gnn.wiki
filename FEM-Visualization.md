# FEM 3D Visualization & H3 Spec Validation

> **ODB: `H3_Healthy.odb`** | Abaqus/Standard 2024 | 2026-02-28

H3フェアリング FEM モデル（Shell-Solid-Shell サンドイッチ）の3D可視化と、JAXA H3仕様に対する定量的バリデーション結果。

## 1. モデル概要

| 項目 | 値 |
|------|-----|
| **モデル範囲** | 1/6 円筒セクション（60° 弧） |
| **直径** | 5.2 m (R = 2600 mm) |
| **高さ** | 5.0 m（代表セクション） |
| **外板** | S4R Shell — CFRP T1000G [45/0/-45/90]s (1.0 mm) |
| **コア** | C3D8R Solid — Al-5052 Honeycomb (38 mm) |
| **内板** | S4R Shell — CFRP T1000G [45/0/-45/90]s (1.0 mm) |
| **接合** | Tie Constraint（Healthy） / Contact + Tie（Debonding） |
| **境界条件** | z=0 固定 + θ=0°/60° 対称BC (Uθ=0) |
| **荷重** | 50 kPa 均一外圧（Max Q 相当） |
| **総節点数** | 22,220 (Outer: 5,555 + Core: 11,110 + Inner: 5,555) |

## 2. フルシリンダー メッシュ

60°セクション x 6 で360°円筒を再構成。3層サンドイッチ構造（CFRP外板/Al-HCコア/CFRP内板）が確認できる。

![Full Cylinder Mesh — 3 Views](images/fem-validation/01_full_cylinder_mesh.png)

- **左**: パースペクティブ — サンドイッチ3層が色分け（青: CFRP外板, 橙: Al-HCコア, 緑: CFRP内板）
- **中央**: 上面図 — φ5.2m の円筒断面
- **右**: 側面図 — 高さ5.0m のバレルセクション

## 3. 変位コンター & 変形図

![Displacement Analysis](images/fem-validation/02_displacement.png)

**左**: フルシリンダーの変位マグニチュードコンター（`turbo` カラーマップ）

**右**: 1セクターの変形図 vs 非変形形状
- 灰色: 非変形（Original）
- カラー: 変形形状（**x200 拡大**）
- 自由端（z=5000mm）に向かって変位が増大 → 片持ち円筒シェルとして妥当

| 変位統計 | 値 |
|---------|-----|
| **最大 \|U\|** | 2.943 mm |
| **平均 \|U\|** | 2.593 mm |
| **最大/半径** | 0.113% |

## 4. Von Mises 応力コンター

![Von Mises Stress](images/fem-validation/03_stress.png)

外板（左）・内板（右）それぞれの Von Mises 応力分布。固定端（z=0）近傍で応力集中、自由端に向かって低下。

| 応力統計 | 外板 | 内板 | コア |
|---------|------|------|------|
| **最大 Mises** | 74.30 MPa | 66.35 MPa | 0.63 MPa |
| **許容値** | < 800 MPa | < 800 MPa | < 50 MPa |
| **安全率** | ~10.8 | ~12.1 | ~79.4 |

## 5. 断面詳細 & 境界条件

![Cross-Section & BCs](images/fem-validation/04_cross_section.png)

**(a)** Z=2500mm での R-θ 断面 — サンドイッチ層構造（外板R=2600, コアt=38mm, 内板R=2561）
- 紫色矢印: 対称BC位置（θ=0°, θ=60° で Uθ=0）

**(b)** θ=30° での板厚方向断面 — 変位カラー
- 赤線: 固定端（z=0）

**(c)** 高さ方向の変位プロファイル
- θ=0°, 30°, 60° の3スライス — 周方向でほぼ一様（軸対称荷重の正しい応答）

## 6. 展開θ-Z マップ

![Unfolded Maps](images/fem-validation/05_unfolded_maps.png)

外板・内板それぞれの変位・応力を θ-Z 平面に展開。
- **変位**: z=0（固定端）で最小、z=5000（自由端）で最大
- **応力**: z=0 近傍で最大（固定端の曲げ応力）
- **周方向分布**: 均一（軸対称荷重を正しく反映）

## 7. H3 仕様バリデーション

![Validation Report](images/fem-validation/06_validation_report.png)

### 結果: **14 PASS / 0 FAIL**

| # | チェック項目 | モデル値 | H3 仕様 | 判定 |
|---|------------|---------|---------|------|
| 1 | 外板半径 | 2600.0 mm | 2600 mm | PASS |
| 2 | 内板半径 | 2561.0 mm | 2561 mm | PASS |
| 3 | コア厚 | 38.0 mm | 38 mm | PASS |
| 4 | フェアリング直径 | 5200.0 mm | 5200 mm (5.2 m) | PASS |
| 5 | モデル高さ | 5000.0 mm | 5000 mm | PASS |
| 6 | セクション角度 | 60.0° | 60° (1/6) | PASS |
| 7 | スキン材料 | CFRP_T1000G | CFRP T1000G | PASS |
| 8 | コア材料 | HC_CORE (Al-5052) | Al-5052 Honeycomb | PASS |
| 9 | 積層構成 | [45/0/-45/90]s | [45/0/-45/90]s | PASS |
| 10 | 対称BC @ θ=0° (Uθ) | 3.46e-33 mm | ~0 | PASS |
| 11 | 最大変位/半径 | 0.113% | < 5% | PASS |
| 12 | 最大 Mises (外板) | 74.30 MPa | < 800 MPa | PASS |
| 13 | 最大 Mises (内板) | 66.35 MPa | < 800 MPa | PASS |
| 14 | 最大 Mises (コア) | 0.63 MPa | < 50 MPa | PASS |

## 8. 境界条件の修正履歴

### 修正前の問題

初期モデルでは周方向対称BCが欠落しており、60°セクションの両端が自由端として振る舞い、**非現実的な変位**（最大2360mm、半径の90.8%）と**過大な応力**（6552 MPa）が発生していた。

### 修正内容

```python
# 円筒座標系でのUθ=0 — θ=0° / θ=60° の全エッジに適用
cyl_csys = a.DatumCsysByThreePoints(
    name='CylCS_Assy', coordSysType=CYLINDRICAL,
    origin=(0,0,0), point1=(1,0,0), point2=(0,1,0))
model.DisplacementBC(name='Sym_t0_Outer', region=..., u2=0, ur1=0, ur3=0,
                     localCsys=cyl_datum)
```

| 指標 | 修正前 | 修正後 | 改善率 |
|------|--------|--------|--------|
| 最大変位 | 2,360 mm | 2.94 mm | **99.9%** |
| 変位/半径 | 90.8% | 0.113% | — |
| 最大応力 | 6,552 MPa | 74.3 MPa | **98.9%** |
| バリデーション | 9P/2F | **14P/0F** | — |

## 9. デボンディング解析への拡張

修正後のモデルはデボンディング欠陥注入をサポート:

```bash
# Healthy baseline
abaqus cae noGUI=../src/generate_fairing_dataset.py

# With debonding (theta_deg, z_center_mm, radius_mm)
abaqus cae noGUI=../src/generate_fairing_dataset.py -- --defect 30.0 2500.0 150.0

# From JSON parameter file
abaqus cae noGUI=../src/generate_fairing_dataset.py -- --param_file params.json
```

デボンディング実装:
- **Tie constraint 部分除去** — 指定領域のスキン-コア界面を分離
- **コアジオメトリ分割** — Datum Plane で欠陥ゾーンをパーティショニング
- **接触条件** — 剥離面は Frictionless Hard Contact（貫通防止）

## 10. スクリプト

| スクリプト | 内容 |
|-----------|------|
| `src/generate_fairing_dataset.py` | Abaqus FEM 生成（Healthy + Debonding） |
| `abaqus_work/extract_odb_mesh.py` | ODB → CSV 抽出（`abaqus python`） |
| `abaqus_work/visualize_odb.py` | 3D 可視化 + H3 バリデーション（`python3`） |
