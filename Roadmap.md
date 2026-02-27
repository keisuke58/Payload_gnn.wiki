# Roadmap: 論文投稿・実運用までの完全ロードマップ

> **プロジェクト**: Payload Fairing Defect Localization using GNN
> **目標**: 査読付き論文投稿 + 実運用可能な推論システムの構築
> **最終更新**: 2026-02-27

---

## 全体像

```
Phase 1          Phase 2          Phase 3          Phase 4          Phase 5          Phase 6
FEM データ生成 → グラフ変換 →  GNN モデル開発 → 実験的検証 →   論文執筆・投稿 → 実運用展開
[現在ここ]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Phase 1: FEM データセット生成

**目的**: GNN 学習に必要な大規模合成データセットを Abaqus で自動生成する

### 1.1 健全モデルの確立
- [ ] `generate_fairing_dataset.py` の Abaqus 実行確認
- [ ] メッシュ収束性検証（要素サイズ 50mm → 25mm → 10mm で DSPSS 収束確認）
- [ ] 境界条件の定義（下端固定 + 上端軸圧縮）
- [ ] 荷重ケース定義
  - Case A: 軸圧縮（座屈モード）
  - Case B: 外圧（音響圧）
  - Case C: 複合荷重（A + B）

### 1.2 欠陥導入の自動化
- [ ] Facesheet-Core Disbond モデリング
  - 接触解除（tie constraint の部分除去）またはコア剛性ゼロ化
  - パラメータ: 位置 (θ, z), 半径 r, 形状（円形/楕円）
- [ ] Impact Damage モデリング
  - 局所的剛性低下（E₁, E₂ を α 倍に低減）
  - パラメータ: 位置, 半径, 低減率 α (0.1〜0.9)
- [ ] 欠陥パラメータのランダムサンプリングスクリプト
  - Latin Hypercube Sampling (LHS) で効率的にパラメータ空間をカバー

### 1.3 バッチ解析 & データ抽出
- [ ] Abaqus バッチ実行スクリプト（N=500〜1000 サンプル目標）
- [ ] ODB → CSV/HDF5 エクスポートスクリプト
  - ノード座標 (x, y, z)
  - 要素コネクティビティ (n1, n2, n3, n4)
  - 表面主応力和 (DSPSS = σ₁ + σ₂)
  - ひずみ分布 (ε₁₁, ε₂₂, ε₁₂)
  - ノードタイプ (INTERNAL / BOUNDARY / LOADED)
- [ ] 欠陥ラベル生成（各ノードが欠陥領域内か否か）

### 1.4 データ品質保証
- [ ] 解析収束の自動チェック（未収束ジョブの除外）
- [ ] 健全モデルとの差分マップ可視化（サニティチェック）
- [ ] データセット統計量の記録（ノード数、欠陥サイズ分布、応力範囲）

**成果物**: `dataset/raw/` に CSV/HDF5 形式で N 件のサンプル

---

## Phase 2: グラフ構築パイプライン

**目的**: FEM 結果を PyTorch Geometric の Data オブジェクトに変換する

### 2.1 メッシュ → グラフ変換
- [ ] `preprocess_fairing_data.py` の要素→エッジ変換を実装
  - S4R (四角形) → 4 エッジ or 対角線分割
  - S3 (三角形) → 3 エッジ
  - 重複エッジ除去 + 無向グラフ化
- [ ] k-NN エッジの追加オプション（メッシュ接続が疎な場合の補完）

### 2.2 特徴量エンジニアリング
- [ ] ノード特徴量の設計
  - 座標 (x, y, z) — 3 dim
  - DSPSS（健全モデルとの差分: ΔDSPSS）— 1 dim
  - ひずみ成分 (ε₁₁, ε₂₂, ε₁₂) — 3 dim
  - ノードタイプ (one-hot) — 3 dim
  - **合計: 10 dim**
- [ ] エッジ特徴量の設計
  - 相対位置ベクトル (Δx, Δy, Δz) — 3 dim
  - ユークリッド距離 — 1 dim
  - 測地線距離（曲面上）— 1 dim（オプション）
- [ ] 正規化: z-score または min-max（データセット全体の統計量で）

### 2.3 大規模メッシュ対応
- [ ] パッチ分割戦略の設計（ノード数 > 50,000 の場合）
  - 円周方向 × 軸方向にグリッド分割
  - オーバーラップ領域の設定（境界効果の緩和）
- [ ] ミニバッチ構成（PyG DataLoader 対応）

### 2.4 データセット分割
- [ ] Train / Validation / Test = 70% / 15% / 15%
- [ ] 層化分割（欠陥タイプ・サイズ・位置のバランス確保）
- [ ] OOD (Out-of-Distribution) テストセット
  - 未学習の欠陥サイズ範囲
  - 未学習の荷重条件

**成果物**: `dataset/processed/` に PyG Data オブジェクト (.pt)

---

## Phase 3: GNN モデル開発

**目的**: 欠陥位置を高精度に推定する GNN モデルを構築する

### 3.1 ベースラインモデル
- [ ] GCN (Graph Convolutional Network) — 最もシンプルなベースライン
- [ ] GAT (Graph Attention Network) — 先行研究との対応
- [ ] 学習ループの実装
  - 損失関数: Binary Cross-Entropy (ノード分類) or Focal Loss (クラス不均衡対策)
  - Optimizer: Adam, lr=1e-3, weight_decay=1e-5
  - Scheduler: ReduceLROnPlateau or CosineAnnealing

### 3.2 アーキテクチャ探索
- [ ] GIN (Graph Isomorphism Network) — トポロジ認識
- [ ] GraphSAGE — 大規模グラフへのスケーラビリティ
- [ ] Multi-scale GNN（粗いグラフ + 細かいグラフの階層構造）
- [ ] Attention 機構の比較（single-head vs multi-head）
- [ ] 層数・隠れ次元のハイパーパラメータ探索

### 3.3 学習戦略
- [ ] クラス不均衡対策（欠陥ノード << 健全ノード）
  - Focal Loss / Weighted BCE
  - Oversampling of defect patches
- [ ] データ拡張
  - グラフレベル: ノイズ付加、エッジドロップアウト
  - 物理ベース: 荷重スケーリング、欠陥パラメータ摂動
- [ ] Early Stopping（validation loss ベース、patience=20）
- [ ] 5-Fold Cross-Validation（最終評価用）

### 3.4 タスク定義
- [ ] **Task A**: ノード二値分類（欠陥あり / なし）
- [ ] **Task B**: 欠陥中心座標の回帰（MSE Loss）
- [ ] **Task C**: 欠陥重症度の回帰（剛性低減率の推定）
- [ ] マルチタスク学習（A + B + C の同時学習）の検討

**成果物**: `models/` に学習済みモデル (.pt) + 学習ログ

---

## Phase 4: 実験的検証

**目的**: モデルの性能を定量的・定性的に評価し、論文に必要な結果を揃える

### 4.1 定量評価
- [ ] 分類指標: Accuracy, Precision, Recall, F1-score, AUC-ROC
- [ ] 位置特定指標:
  - Localization Error (mm) — 予測重心と真値重心の距離
  - IoU (Intersection over Union) — 予測欠陥領域と真値の重なり
- [ ] サイズ推定精度: RMSE of defect radius
- [ ] 推論時間の計測（1 サンプルあたり、CPU / GPU）

### 4.2 比較実験（論文の核心）
- [ ] **GNN アーキテクチャ比較**: GCN vs GAT vs GIN vs GraphSAGE
- [ ] **先行研究との比較**:
  - 従来の閾値ベース手法（DSPSS 閾値で欠陥判定）
  - CNN ベース手法（応力場を画像として畳み込み）
  - MLP ベース（グラフ構造を使わない）
- [ ] **Ablation Study**:
  - 入力特徴量の寄与（DSPSS のみ vs 全特徴量）
  - エッジ特徴量の有無
  - グラフ構造（メッシュ接続のみ vs k-NN 追加）
  - 層数・ヘッド数の影響

### 4.3 汎化性能評価
- [ ] OOD テスト（未学習の欠陥サイズ・位置・荷重条件）
- [ ] ノイズ耐性（入力に Gaussian ノイズを付加）
- [ ] メッシュ密度感度（粗いメッシュ → 細かいメッシュへの転移）

### 4.4 可視化
- [ ] 欠陥予測ヒートマップ（3D シェル上にプロット）
- [ ] Attention 重みの可視化（GAT の場合）
- [ ] t-SNE / UMAP による潜在空間の可視化
- [ ] 失敗事例の分析（False Positive / False Negative の特性）

**成果物**: `results/` に図表・数値結果 + `notebooks/` に可視化ノートブック

---

## Phase 5: 論文執筆・投稿

**目的**: 査読付きジャーナルまたはカンファレンスに投稿する

### 5.1 ターゲットジャーナル / カンファレンス

| 候補 | IF | 分野 | 備考 |
|------|-----|------|------|
| **Composite Structures** | ~6.6 | 複合材料 | FEM+欠陥に強い |
| **Structural Health Monitoring** | ~5.7 | SHM | 直球のスコープ |
| **Mechanical Systems and Signal Processing** | ~7.9 | 信号処理+構造 | ML+SHMの実績多数 |
| **Frontiers in Materials** | ~3.5 | 材料一般 | 先行研究の掲載誌 |
| **ECCM (European Conf. on Composite Materials)** | — | カンファレンス | 国際発表向け |
| **JSME / JSASS 国内学会** | — | 国内 | 初期発表・フィードバック |

### 5.2 論文構成案

```
Title: Graph Neural Network-Based Defect Localization in CFRP
       Honeycomb Sandwich Payload Fairings Using FEM-Derived
       Stress Distributions

1. Introduction
   - 再使用ロケットにおけるフェアリング検査の課題
   - GNN + FEM による SHM の先行研究
   - 本研究の新規性（曲面ハニカム構造への初の GNN 適用）

2. Methodology
   2.1 FEM Modeling of Payload Fairing
       - 形状・材料・積層構成
       - 欠陥モデリング（Disbond / Impact Damage）
       - 荷重条件
   2.2 Graph Construction from FEM Mesh
       - ノード・エッジ定義
       - 特徴量設計
   2.3 GNN Architecture
       - GAT / GIN の詳細
       - 学習戦略

3. Results and Discussion
   3.1 Dataset Statistics
   3.2 Classification Performance
   3.3 Localization Accuracy
   3.4 Architecture Comparison
   3.5 Ablation Study
   3.6 OOD Generalization

4. Conclusion
   - 主要な知見
   - 限界と今後の課題
```

### 5.3 執筆タスク
- [ ] 図表の作成（最低 8〜12 枚）
  - Fig 1: フェアリング形状 + FEM メッシュ
  - Fig 2: 欠陥モデリングの概念図
  - Fig 3: グラフ変換パイプライン
  - Fig 4: GNN アーキテクチャ図
  - Fig 5: 学習曲線 (Loss / Accuracy vs Epoch)
  - Fig 6-8: 予測ヒートマップ（成功例 + 失敗例）
  - Fig 9: アーキテクチャ比較の棒グラフ
  - Fig 10: Ablation Study 結果
  - Fig 11: OOD テスト結果
  - Fig 12: Attention 可視化
- [ ] 原稿執筆（英語、6,000〜8,000 words 目安）
- [ ] 共著者レビュー
- [ ] 投稿先のフォーマット調整（LaTeX テンプレート）
- [ ] Cover Letter 作成

### 5.4 投稿後
- [ ] 査読対応（実験追加の可能性あり）
- [ ] Revised Manuscript の提出
- [ ] 国内学会での並行発表（JSME / JSASS）

---

## Phase 6: 実運用展開

**目的**: 学習済みモデルを実際の検査ワークフローに統合する

### 6.1 推論 API の構築
- [ ] REST API（FastAPI / Flask）
  - `POST /predict` — FEM 結果を受け取り欠陥位置を返す
  - `GET /health` — ヘルスチェック
- [ ] 入力: ODB ファイルまたは CSV（ノード座標 + 応力）
- [ ] 出力: JSON（欠陥ノード一覧、中心座標、信頼度、重症度）
- [ ] バッチ推論対応

### 6.2 可視化ダッシュボード
- [ ] 3D ビューア（Plotly / Three.js）で欠陥ヒートマップ表示
- [ ] 検査履歴の管理・比較機能
- [ ] 閾値調整 UI（Precision-Recall トレードオフ）

### 6.3 NDT データとの融合（発展課題）
- [ ] IR サーモグラフィデータの入力対応
- [ ] 超音波 C-scan データとの比較・補完
- [ ] マルチモーダル入力（FEM + NDT）の GNN 拡張

### 6.4 継続的改善
- [ ] 新規データでのモデル再学習パイプライン
- [ ] モデルバージョン管理（MLflow / Weights & Biases）
- [ ] A/B テスト基盤（新旧モデルの比較）

### 6.5 実機適用に向けた課題
- [ ] 実測データ（NDT）と FEM シミュレーションのドメインギャップ評価
- [ ] 転移学習（Sim-to-Real Transfer）の検討
- [ ] 検査基準・認証要件への対応（航空宇宙規格）

---

## マイルストーン & タイムライン目安

| マイルストーン | Phase | 主要成果物 |
|---|---|---|
| **M1: FEM パイプライン完成** | 1 | Abaqus バッチスクリプト + 500 サンプル |
| **M2: グラフデータセット完成** | 2 | PyG Data (.pt) + データ分割 |
| **M3: ベースライン精度達成** | 3 | GAT モデル, F1 > 0.85 目標 |
| **M4: 比較実験完了** | 4 | 全アーキテクチャの結果表 |
| **M5: 論文原稿完成** | 5 | 英語原稿 + 図表一式 |
| **M6: 論文投稿** | 5 | Composite Structures 等へ投稿 |
| **M7: 推論 API v1** | 6 | REST API + 簡易 UI |
| **M8: 実機データ検証** | 6 | Sim-to-Real 評価レポート |

---

## 現在のステータス

| ファイル | 状態 | 次のアクション |
|---|---|---|
| `src/generate_fairing_dataset.py` | 基本形状 + 積層定義まで完成 | 欠陥導入 + 荷重 + バッチ化 |
| `src/preprocess_fairing_data.py` | スケルトン（TODO 多数） | 要素→エッジ変換の実装 |
| `references/MeshPhysicsGNN-NeuralOps` | サブモジュールとして登録済み | パイプラインの参考に活用 |

---

## 関連 Wiki ページ

- [[Home]] — プロジェクトトップ
- [[Abaqus-Scripting-Guide]] — Abaqus Python スクリプティング Tips（予定）
- [[Dataset-Format-Specification]] — データセット仕様書（予定）
- [[GNN-Architecture-Comparison]] — アーキテクチャ比較メモ（予定）
