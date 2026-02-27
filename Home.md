# Payload Fairing GNN-SHM Wiki

> **GNN + FEM によるペイロードフェアリング構造ヘルスモニタリング**

JAXA Epsilon S ロケットのCFRPハニカムサンドイッチフェアリングを対象に、Graph Neural Network (GNN) を用いた欠陥位置特定システムを開発するプロジェクトです。

## プロジェクト概要

| 項目 | 内容 |
|------|------|
| **対象構造** | Epsilon S ペイロードフェアリング（CFRP/Al-Honeycomb サンドイッチ） |
| **検出対象** | Skin-Core Debonding（音響疲労・分離衝撃による剥離） |
| **手法** | FEM (Abaqus) → グラフ変換 → GNN (GAT/GIN/GCN/SAGE) |
| **入力** | 節点応力・温度・曲率・座標 → グラフ特徴量 |
| **出力** | ノードレベル欠陥確率マップ |

## Wiki ページ一覧

| ページ | 内容 |
|--------|------|
| [[Architecture]] | パイプライン構成・GNNアーキテクチャ・ファイル構成 |
| [[JAXA-Fairing-Specs]] | Epsilon S フェアリング仕様・荷重環境・材料物性 |
| [[Thermal-Analysis]] | 熱解析統合（JAXA文献値 → Abaqus → GNN特徴量） |
| [[Dataset-Format]] | CSV/グラフデータの仕様・特徴量定義 |
| [[Roadmap]] | Phase 1〜6 ロードマップ・現在の進捗 |

## 現在のステータス

```
Phase 1 ████████████░░ 80%   FEM データ生成（熱解析統合完了、欠陥注入が残り）
Phase 2 ████████████░░ 85%   グラフ変換（曲率対応・熱特徴量完了）
Phase 3 ████████░░░░░░ 60%   GNN モデル（4アーキテクチャ実装済み、学習検証待ち）
Phase 4 ░░░░░░░░░░░░░░  0%   実験的検証
Phase 5 ░░░░░░░░░░░░░░  0%   論文執筆
Phase 6 ██░░░░░░░░░░░░ 15%   実運用（FastAPI スケルトン完成）
```

## クイックスタート

```bash
# 依存関係インストール
pip install -r requirements.txt

# フルパイプライン実行
bash scripts/run_pipeline.sh

# Abaqusなしで既存データ使用
bash scripts/run_pipeline.sh --skip-abaqus

# 推論API
MODEL_CHECKPOINT=runs/<run>/best_model.pt uvicorn src.predict_api:app --port 8000
```

## リポジトリ

- **GitHub**: [keisuke58/Payload_gnn](https://github.com/keisuke58/Payload_gnn)
- **技術スタック**: Abaqus/Standard + PyTorch Geometric + FastAPI
