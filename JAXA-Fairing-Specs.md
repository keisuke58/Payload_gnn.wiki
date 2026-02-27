# JAXA Fairing Specs: H3 ロケット フェアリング仕様

## 1. プロジェクト対象: H3 フェアリング

### なぜ H3 か

H3はJAXAの次世代基幹ロケット（今後30年運用）。フェアリングに**CFRP AFP スキン + Al-Honeycomb コア**を採用した**JAXA初の機体**。

**決定的根拠**:

> Epsilon Users Manual p.17: *"The PLF employs the proven track record technology of H-IIA/B PLF. It has **aluminum-skin, aluminum-honeycomb-sandwich structure**."*
>
> KHI ANSWERS (H3): *「H3では**CFRPプリプレグ自動積層スキン/アルミハニカムサンドイッチパネル構造**とします」*

| 観点 | Epsilon (= H-IIA/B 継承) | **H3 (本プロジェクト)** |
|------|-------------------------|----------------------|
| **スキン材** | Al 7075 (0.3-0.6 mm) | **CFRP AFP** (T1000クラス, ~1.2 mm) |
| **コア材** | Al Honeycomb | Al Honeycomb |
| **直径** | 2.6 m | **5.2 m** |
| **ガイド波分散** | 等方性 | **異方性**（繊維配向依存） |
| **CTE不整合** | ≈0 (Al同士) | **巨大** (CFRP: -0.3e-6 vs Al: 23e-6 /℃) |
| **SHMニーズ** | 低（成熟40年） | **高**（新材料系、JAXA初CFRP PLF） |

### Epsilon の活用方法

H3 Users Manual は非公開のため、環境荷重データは Epsilon Manual で代替:
- 音響: Epsilon 147 dB ≈ H3 推定 ~148 dB（同クラス）
- 振動・衝撃: 両機とも Notched Bolt 分離、同等レベル
- 熱: 両機ともフェアリング外皮 100-200℃

## 2. H3 フェアリング構造仕様

| パラメータ | 値 | ソース |
|-----------|-----|--------|
| **外径** | **5.2 m** (R=2600 mm) | JAXA公式 |
| **全長** | 10.4 m (S) / 16.4 m (L) | JAXA公式 |
| **構造** | CFRP / Al-Honeycomb Sandwich | KHI, JAXA |
| **スキン材** | CFRP AFP (Toray T1000クラス) | KHI, 東レ |
| **コア材** | Al 5052 Honeycomb | 推定 (H-IIA継承) |
| **パネル総厚** | ~40 mm | KHI ANSWERS |
| **スキン厚** | 推定 1.0-1.5 mm (8-12 ply) | 推定 |
| **コア厚** | 推定 ~38 mm | 40mm - 両面スキン |
| **積層構成** | 準等方性 [45/0/-45/90]s (推定) | 推定 |
| **製造** | AFP + OoA (脱オートクレーブ) | KHI |
| **製造者** | KHI (S/L型), Beyond Gravity (W型) | 公式 |
| **分離機構** | Notched Bolt（低衝撃） | KHI |

### シミュレーションモデル

```
モデル範囲: 1/6 円筒バレルセクション（60°弧）
  半径: 2600 mm
  高さ: 5000 mm（代表セクション）
  要素: S4RT (Shell) + C3D8RT (Solid)
  メッシュ: ~80mm（Phase 1）
  材料: CFRP T1000クラス + Al-5052 Honeycomb
```

| パラメータ | 現行値 | H3推定値 | 状態 |
|-----------|--------|----------|------|
| `RADIUS` | 2600 mm | 2600 mm | OK |
| `HEIGHT` | 5000 mm | セクション | OK |
| `CORE_T` | 20 mm | ~38 mm | 要修正 |
| `FACE_T` | 1.2 mm | 1.0-1.5 mm | 範囲内 |

## 3. 荷重環境

### 3.1 音響荷重（最重要 — SHM主目標）

| パラメータ | 値 |
|-----------|-----|
| **OASPL** | ~148 dB (推定) |
| **RMS圧力** | ~5,000 Pa |
| **帯域** | 100-1000 Hz |
| **発生時期** | リフトオフ直後 |
| **影響** | CFRP/Al界面の剥離主原因 |

### 3.2 空力荷重 (Max Q)

| パラメータ | 値 |
|-----------|-----|
| **最大動圧** | 30-40 kPa |
| **発生時期** | 打上後 ~60秒 |

### 3.3 分離衝撃

| パラメータ | 値 |
|-----------|-----|
| **衝撃レベル** | ~1,500 G |
| **持続時間** | <10 ms |
| **機構** | Notched Bolt (低衝撃) |

### 3.4 熱環境

| パラメータ | 値 | 備考 |
|-----------|-----|------|
| **基準温度** | 25℃ | 打上前常温 |
| **外板表面** | 100-200℃ | 空力加熱ピーク |
| **内板表面** | ~50℃ | 遮蔽 |
| **CTE不整合** | CFRP(-0.3e-6) vs Al(23e-6) /℃ | **H3固有の課題** |

> Epsilon (Al/Al) ではCTE不整合≈0 → H3 (CFRP/Al) で初めて熱応力が剥離駆動力になる

### 荷重の時系列

```
Time ──────────────────────────────────────────→
  0s          30s         60s         120s
  ├──────────┼───────────┼───────────┤
  │ Liftoff  │ Transonic │  Max Q    │ Fairing Sep
  │ ~148dB   │ Buffet    │ 30-40kPa  │ ~1500G
  │ Acoustic │ + Heating │ + 150℃    │ Shock
  └──────────┴───────────┴───────────┘
```

## 4. 安全基準

**JAXA-JMR-002** (Payload Safety Standard):
- 安全率 SF ≥ 1.4-1.5
- 損傷許容: "No-Growth" 条件 → **CFRP接着構造に直接適用 → SHMが規格上も必要**

## 5. ソース

| Source | Content |
|--------|---------|
| [JAXA H3 諸元](https://www.rocket.jaxa.jp/rocket/h3/system.html) | フェアリング型式 |
| [JAXA H3 フェアリング](https://www.rocket.jaxa.jp/rocket/h3/faring.html) | CFRP/Al HC構造 |
| [KHI H3](https://www.khi.co.jp/mobility/aero/space/h_3.html) | 製造担当 |
| [KHI ANSWERS](https://answers.khi.co.jp/ja/mobility/20210806j-01/) | パネル厚~40mm, AFP/OoA |
| [Epsilon Users Manual](JAXA_LIBRARY/EpsilonUsersManual_e.pdf) | 環境荷重データ (代替利用) |
| JAXA-JMR-002E | 安全基準 |
