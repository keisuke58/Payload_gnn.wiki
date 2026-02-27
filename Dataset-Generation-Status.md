# Dataset Generation Status

**Status**: In Progress (Approx. 30/100 completed)
**Date**: 2026-02-28

## 生成中のデータ

**H3 フェアリングのデボンディング欠陥 FEM データ**（100 サンプル）

| 項目 | 内容 |
|------|------|
| **出力先** | `dataset_output_100/` |
| **メッシュ** | GLOBAL_SEED = 50 mm |
| **欠陥** | 外スキン-コア界面の円形デボンディング |
| **サンプル数** | 100（欠陥ありのみ） |

### 欠陥サイズ階層

| 階層 | 半径 (mm) | 割合 |
|------|-----------|------|
| Small | 20–50 | 30% |
| Medium | 50–80 | 40% |
| Large | 80–150 | 25% |
| Critical | 150–250 | 5% |

### 各サンプルの出力

- `nodes.csv` — 座標 (x,y,z)、変位 (ux,uy,uz)、温度、**defect_label**
- `elements.csv` — 要素接続、Mises 応力
- `metadata.csv` — theta_deg, z_center, radius, n_defect_nodes

### 進捗

約 30/100 サンプル完了（1 サンプルあたり約 10 秒）
