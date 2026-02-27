# Roadmap: 論文投稿・実運用までのロードマップ

> **最終更新**: 2026-02-28

```
Phase 1          Phase 2          Phase 3          Phase 4          Phase 5          Phase 6
FEM データ生成 → グラフ変換 →  GNN モデル開発 → 実験的検証 →   論文執筆・投稿 → 実運用展開
[████░ 90%]      [████░ 85%]      [███░░ 60%]      [░░░░░  0%]      [░░░░░  0%]      [█░░░░ 15%]
```

---

## Phase 1: FEM データセット生成

### 1.1 健全モデル
- [x] Shell-Solid-Shell サンドイッチモデル構築
- [x] CFRP T1000G + Al-5052 Honeycomb 材料定義
- [x] 準等方性積層 [45/0/-45/90]s (8ply, 1.0mm)
- [x] 境界条件（下端固定 + **対称BC θ=0°/60° Uθ=0** + 外圧 50kPa）
- [x] 温度依存弾性率テーブル
- [x] 熱解析統合（CoupledTempDisplacement + 温度場）
- [x] CSV出力関数（temperature, thermal_smises 含む）
- [x] **ODB 3D可視化 + H3仕様バリデーション（14/14 PASS）** → [[FEM-Visualization]]
- [ ] メッシュ収束性検証（50mm → 25mm → 12mm）

### 1.2 欠陥導入
- [x] **Skin-Core Disbond（Tie constraint 部分除去 + Contact）** — CLI対応済み
- [x] **コアジオメトリ分割（DatumPlane パーティショニング）**
- [ ] Impact Damage（局所的剛性低下）
- [ ] パラメータ LHS サンプリング（位置, サイズ, 形状）
- [ ] バッチ解析スクリプト（N=500~1000 サンプル目標）

### 1.3 データ品質
- [x] **解析収束の自動チェック（バリデーションスクリプト）**
- [x] **健全モデルの3D可視化（6枚の図）**
- [ ] 健全モデルとの差分可視化（欠陥あり vs なし）
- [ ] データセット統計量の記録

---

## Phase 2: グラフ構築パイプライン

### 2.1 メッシュ → グラフ変換
- [x] S4R/S4RT 四角形 → 4エッジ
- [x] S3/S3T 三角形 → 3エッジ
- [x] 重複エッジ除去 + 無向グラフ化
- [x] k-NN エッジ補完

### 2.2 特徴量エンジニアリング
- [x] 座標 (x, y, z) — 3 dim
- [x] 表面法線 (nx, ny, nz) — 3 dim
- [x] 主曲率 (κ1, κ2, H, K) — 4 dim
- [x] 応力 (s11, s22, s12, DSPSS) — 4 dim
- [x] ノードタイプ — 2-3 dim
- [x] **温度 + 熱応力 — 2 dim (NEW)**
- [x] Z-score 正規化

### 2.3 大規模対応
- [ ] パッチ分割戦略（>50,000 ノード）
- [x] ミニバッチ構成（PyG DataLoader）
- [ ] 測地線距離の最適化（大規模メッシュ）

---

## Phase 3: GNN モデル開発

### 3.1 アーキテクチャ
- [x] GCN — ベースライン
- [x] GAT — Attention 機構
- [x] GIN — トポロジ識別
- [x] GraphSAGE — スケーラビリティ
- [ ] Multi-scale GNN（階層構造）

### 3.2 学習戦略
- [x] Focal Loss (α=0.25, γ=2.0)
- [x] CosineAnnealingLR
- [x] Early Stopping (patience=20)
- [x] 5-Fold Cross-Validation
- [x] チェックポイントに in_channels 保存
- [ ] データ拡張（ノイズ付加, エッジドロップアウト）
- [ ] Physics-Informed Loss（波動方程式制約）

### 3.3 タスク定義
- [x] Task A: ノード二値分類（欠陥あり/なし）
- [ ] Task B: 欠陥中心座標の回帰
- [ ] Task C: 欠陥重症度の回帰
- [ ] マルチタスク学習

---

## Phase 4: 実験的検証

### 4.1 定量評価
- [ ] F1-score, Precision, Recall, AUC-ROC
- [ ] Localization Error (mm)
- [ ] IoU
- [ ] 推論時間計測

### 4.2 比較実験
- [ ] GNN アーキテクチャ比較（4種）
- [ ] 閾値ベース vs CNN vs MLP vs GNN
- [ ] Ablation Study（特徴量寄与, エッジの有無, 層数）

### 4.3 汎化性能
- [ ] OOD テスト
- [ ] ノイズ耐性
- [ ] メッシュ密度感度

### 4.4 可視化
- [ ] 3D ヒートマップ
- [ ] Attention 重み可視化
- [ ] t-SNE / UMAP 潜在空間

---

## Phase 5: 論文執筆・投稿

### ターゲット

| 候補 | IF | 備考 |
|------|-----|------|
| **Composite Structures** | ~6.6 | FEM+欠陥に強い |
| **Structural Health Monitoring** | ~5.7 | 直球のスコープ |
| **Mech. Systems and Signal Processing** | ~7.9 | ML+SHM実績多数 |

### 論文タイトル案
> "Graph Neural Network-Based Defect Localization in CFRP Honeycomb Sandwich Payload Fairings Using FEM-Derived Stress and Thermal Distributions"

---

## Phase 6: 実運用展開

### 6.1 推論 API
- [x] FastAPI スケルトン (`predict_api.py`)
- [ ] バッチ推論対応
- [ ] Docker コンテナ化

### 6.2 可視化
- [ ] 3D ビューア（Plotly / Three.js）
- [ ] 検査履歴管理

### 6.3 Sim-to-Real Domain Adaptation
- [ ] OGW データセットでの検証
- [ ] DANN / TCA による特徴量アライメント

---

## マイルストーン

| # | マイルストーン | Phase | 状態 |
|---|-------------|-------|------|
| M1 | FEM パイプライン（熱解析含む） | 1 | **完了** |
| M1.5 | **ODB 3D可視化 + H3バリデーション (14/14 PASS)** | 1 | **完了** |
| M2 | グラフデータセット（曲率+熱特徴量） | 2 | **完了** |
| M2.5 | **デボンディング欠陥注入スクリプト** | 1 | **完了** |
| M3 | バッチ欠陥データ生成 (LHS + N=500) | 1 | 次の目標 |
| M4 | ベースライン精度達成 (F1>0.85) | 3 | — |
| M5 | 比較実験完了 | 4 | — |
| M6 | 論文原稿完成 | 5 | — |
| M7 | 論文投稿 | 5 | — |
| M8 | 推論 API v1 | 6 | — |
