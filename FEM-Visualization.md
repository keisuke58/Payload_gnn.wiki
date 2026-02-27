# FEM 3D Visualization & H3 Spec Validation

> **ODB: `H3_TypeS_Fairing.odb`** | Abaqus/Standard 2024 | 2026-02-28

H3フェアリング (Type-S) FEM モデル（Shell-Solid-Shell サンドイッチ）の3D可視化と、JAXA H3仕様に対する定量的バリデーション結果。

## 1. モデル概要

| 項目 | 値 |
|------|-----|
| **モデル範囲** | 1/6 円筒セクション（60° 弧） |
| **形状** | **Barrel + Tangent Ogive** (H3 Type-S 準拠) |
| **直径** | 5.2 m (R = 2600 mm) |
| **全長** | **10.4 m** (Barrel 5.0 m + Nose 5.4 m) |
| **外板** | S4R Shell — CFRP T1000G [45/0/-45/90]s (1.0 mm) |
| **コア** | C3D8R Solid — Al-5052 Honeycomb (**30 mm**) |
| **内板** | S4R Shell — CFRP T1000G [45/0/-45/90]s (1.0 mm) |
| **接合** | Tie Constraint（Healthy） / Contact + Tie（Debonding） |
| **境界条件** | z=0 固定 + θ=0°/60° 対称BC (Uθ=0) |

## 2. 3Dモデル可視化 (Barrel + Ogive)

H3 Type-S フェアリングの形状（円筒部 + オジャイブノーズ）を再現したFEMメッシュ。
3層サンドイッチ構造（CFRP外板/Al-HCコア/CFRP内板）が確認できる。

![H3 Fairing 3D Model](images/fairing_3d.png)

## 3. H3 仕様バリデーション

モデルの寸法・物性がH3ロケットの仕様（Type-S）と整合していることを自動チェック。

![Validation Report](images/fairing_h3_check.png)

### バリデーション結果ハイライト

| # | チェック項目 | モデル値 | H3 仕様 | 判定 |
|---|------------|---------|---------|------|
| 1 | 外板半径 (Base) | 2600.0 mm | 2600 mm | **PASS** |
| 2 | フェアリング直径 | 5200.0 mm | 5200 mm | **PASS** |
| 3 | 全長 (Height) | 10400.0 mm | 10400 mm | **PASS** |
| 4 | バレル部高さ | 5000.0 mm | 5000 mm | **PASS** |
| 5 | ノーズ部高さ | 5400.0 mm | 5400 mm | **PASS** |
| 6 | コア厚 | 30.0 mm | 30 mm | **PASS** |
| 7 | 外板厚 | 1.0 mm | 1.0 mm | **PASS** |

## 4. デボンディング解析への拡張

修正後のモデルはデボンディング欠陥注入をサポート:

```bash
# Healthy baseline
abaqus cae noGUI=src/generate_fairing_dataset.py

# With debonding (theta_deg, z_center_mm, radius_mm)
abaqus cae noGUI=src/generate_fairing_dataset.py -- --defect 30.0 2500.0 150.0
```

デボンディング実装:
- **Tie constraint 部分除去** — 指定領域のスキン-コア界面を分離
- **コアジオメトリ分割** — Datum Plane で欠陥ゾーンをパーティショニング
- **接触条件** — 剥離面は Frictionless Hard Contact（貫通防止）
