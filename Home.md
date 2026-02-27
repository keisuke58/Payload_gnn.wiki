# Payload Fairing GNN-SHM Wiki

> **GNN + FEM による JAXA H3 ロケット フェアリング構造ヘルスモニタリング**

JAXA H3ロケットの**CFRPハニカムサンドイッチフェアリング**を対象に、Graph Neural Network (GNN) を用いた**スキン-コア界面デボンディング位置特定システム**を開発するプロジェクトです。

H3はJAXA初のCFRPスキンフェアリング採用機であり、CTE不整合による熱応力と音響疲労がデボンディングの主要駆動力です。**2025年12月のF8事故**では、CFRP/Al-HCサンドイッチ構造の接着不良が実際の破壊に至り、本研究テーマの喫緊性が現実の事故によって裏付けられました。

## プロジェクト概要

| 項目 | 内容 |
|------|------|
| **対象構造** | H3 ペイロードフェアリング（CFRP/Al-Honeycomb サンドイッチ, φ5.2m） |
| **検出対象** | Skin-Core Debonding（CTE不整合熱応力 + 音響疲労 + 衝撃 + 製造欠陥） |
| **手法** | FEM (Abaqus) → グラフ変換 → GNN (GAT/GIN/GCN/SAGE) |
| **入力** | 節点応力・温度・曲率・座標 → 18次元グラフ特徴量 |
| **出力** | ノードレベル欠陥確率マップ |

## Wiki ページ一覧

| ページ | 内容 |
|--------|------|
| [[H3-Rocket-Overview]] | **H3ロケット総覧** — 構成・エンジン仕様・打ち上げ全履歴 |
| [[JAXA-Fairing-Specs]] | フェアリング仕様 — 構造・材料・AFP/OoA製造・Beyond Gravity |
| [[F8-Accident-Analysis]] | **F8事故分析** — PSS破壊メカニズム・本研究との関連 |
| [[SHM-Context]] | **SHMコンテキスト** — ガイド波物理・CFRP課題・JAXA規格 |
| [[FEM-Visualization]] | **FEM 3D可視化** — ODBメッシュ・変位/応力コンター・H3バリデーション |
| [[Architecture]] | パイプライン構成・GNNアーキテクチャ・ファイル構成 |
| [[Thermal-Analysis]] | 熱解析統合（JAXA文献値 → Abaqus → GNN特徴量） |
| [[Dataset-Format]] | CSV/グラフデータの仕様・特徴量定義 |
| [[Roadmap]] | Phase 1〜6 ロードマップ・現在の進捗 |

## 現在のステータス

```
Phase 1 █████████████░ 90%   FEM データ生成（対称BC修正・ODB検証完了、バッチ欠陥生成が残り）
Phase 2 ████████████░░ 85%   グラフ変換（曲率対応・熱特徴量完了）
Phase 3 ████████░░░░░░ 60%   GNN モデル（4アーキテクチャ実装済み、学習検証待ち）
Phase 4 ░░░░░░░░░░░░░░  0%   実験的検証
Phase 5 ░░░░░░░░░░░░░░  0%   論文執筆
Phase 6 ██░░░░░░░░░░░░ 15%   実運用（FastAPI スケルトン完成）
```

## クイックスタート

```bash
pip install -r requirements.txt
bash scripts/run_pipeline.sh
MODEL_CHECKPOINT=runs/<run>/best_model.pt uvicorn src.predict_api:app --port 8000
```

## リポジトリ

- **GitHub**: [keisuke58/Payload_gnn](https://github.com/keisuke58/Payload_gnn)
- **技術スタック**: Abaqus/Standard + PyTorch Geometric + FastAPI
