[<- Home](Home)

# Realistic H3 Fairing FEM Model

> **Status**: Phase 1 & Phase 2 COMPLETED
> **Date**: 2026-02-28
> **Script**: `src/generate_realistic_fairing.py` (942 lines)

---

## 1. Overview

[JAXA-Fairing-Specs Section 3.1](JAXA-Fairing-Specs) に基づき、開口部・リングフレーム・Tie 拘束を含む高忠実度 FEM モデルを構築。
既存の `generate_fairing_dataset.py`（ML 用簡易モデル）とは独立した別スクリプトとして実装。

### 1.1 簡易モデルとの比較

| 項目 | 簡易モデル (`generate_fairing_dataset.py`) | **リアルモデル** (`generate_realistic_fairing.py`) |
|------|-----|-----|
| 目的 | ML 訓練用データ量産 | 構造忠実度・検証 |
| 開口部 | なし | **5 個** (AccessDoor, HVAC, RF, Vent×2) |
| リングフレーム | なし | **最大 9 本** (Tie 拘束) |
| メッシュ解像度 | ~11,000 nodes | **37,000–46,000 nodes** |
| 欠陥挿入 | あり (debond/FOD/impact) | なし (Phase 3 で統合予定) |
| 実行時間 | ~2 分 | ~5 分 |

### 1.2 モデル仕様一覧

| 項目 | 仕様 |
|------|------|
| ソルバー | Abaqus/Standard 2024 |
| ジオメトリ | 1/6 セクタ (60°), バレル 5,000mm + タンジェントオジーブ 5,400mm |
| 全長 | 10,400 mm (= 10.4 m, H3 Type-S 実機と一致) |
| 直径 | φ5,200 mm |
| 構造 | CFRP/Al-HC サンドイッチ (Face 1.0mm × 2 + Core 38mm = **40mm**) |
| 拘束 | Tie × (2 skin-core + N frames) |
| 荷重 | 熱勾配 (Outer 120°C, Inner 20°C, Core 70°C) |
| BC | 底面 (y=0) 固定 (u1=u2=u3=0) |

---

## 2. Phase 構成

```
Phase 1                          Phase 2                          Phase 3 (Future)
┌──────────────────┐             ┌──────────────────┐             ┌──────────────────┐
│  AccessDoor ×1   │             │  AccessDoor ×1   │             │  All Phase 2     │
│  Ring Frames ×6  │     →       │  HVAC Door  ×1   │     →       │  + Doublers      │
│                  │             │  RF Window  ×1   │             │  + Defect Logic  │
│  37K nodes       │             │  Vent Holes ×2   │             │  + Symmetry BC   │
│                  │             │  Ring Frames ×4  │             │                  │
│                  │             │  46K nodes       │             │                  │
└──────────────────┘             └──────────────────┘             └──────────────────┘
```

### 2.1 Phase 1: AccessDoor + Ring Frames

| 項目 | 値 |
|------|-----|
| 開口部 | AccessDoor φ1,300mm (z=1500, θ=30°) |
| リングフレーム | 6 本 (z=500, 2500, 3000, 3500, 4000, 4500) |
| スキップ | z=1000, 1500, 2000 — AccessDoor 干渉 |
| Outer Skin nodes | 37,373 |
| Elements | 37,095 (S4R + S3) |
| ODB サイズ | 44 MB |

### 2.2 Phase 2: All Openings + Ring Frames

| 開口名 | 直径 | z 位置 | θ 位置 | 用途 |
|--------|------|--------|--------|------|
| **AccessDoor** | φ1,300 mm | 1,500 mm | 30° | 衛星搭載・整備アクセス |
| **HVAC Door** | φ400 mm | 2,500 mm | 20° | 空調ダクト貫通 |
| **RF Window** | φ400 mm | 4,000 mm | 40° | テレメトリ RF 信号透過 |
| **Vent Hole 1** | φ100 mm | 300 mm | 15° | 飛行中の内外圧均等化 |
| **Vent Hole 2** | φ100 mm | 300 mm | 45° | 同上 |

| 項目 | 値 |
|------|-----|
| リングフレーム | 4 本 (z=500, 3000, 3500, 4500) |
| スキップ | z=1000, 1500, 2000 (AccessDoor) / z=2500 (HVAC) / z=4000 (RF) |
| Outer Skin nodes | 46,146 (+23.5%) |
| Elements | 45,815 (S4R + S3) |
| ODB サイズ | 66 MB |

### 2.3 Phase 3 (Future): Doublers + Defect Integration

- 開口周辺 **アニュラーダブラー** (16 ply CFRP, 厚肉補強)
- 既存 `generate_fairing_dataset.py` の欠陥生成ロジック統合
- 対称境界条件 (θ=0°/60° 面で Uθ=0) 追加
- 開口形状の円形近似 (矩形 → マルチパーティション)

---

## 3. Material Properties

### 3.1 CFRP Face Sheets (T1000G class) — LAMINA

| Property | Value | Unit |
|----------|-------|------|
| E₁ (繊維方向) | 160,000 | MPa |
| E₂ (横方向) | 10,000 | MPa |
| ν₁₂ | 0.3 | — |
| G₁₂ | 5,000 | MPa |
| G₁₃ | 5,000 | MPa |
| G₂₃ | 3,000 | MPa |
| ρ | 1,600 | kg/m³ |
| CTE (面内) | 2 × 10⁻⁶ | /°C |
| CTE (板厚方向) | 0.0 | /°C |

**積層構成**: `[45 / 0 / -45 / 90]s` — 8 ply 準等方性対称

| Ply # | 角度 | 厚さ |
|-------|------|------|
| 1 (outer) | +45° | 0.125 mm |
| 2 | 0° | 0.125 mm |
| 3 | -45° | 0.125 mm |
| 4 | 90° | 0.125 mm |
| 5 | 90° | 0.125 mm |
| 6 | -45° | 0.125 mm |
| 7 | 0° | 0.125 mm |
| 8 (inner) | +45° | 0.125 mm |

Total face thickness = 8 × 0.125 = **1.0 mm**

### 3.2 Aluminum Honeycomb Core (Al 5052) — ENGINEERING_CONSTANTS

| Property | Value | 物理的意味 |
|----------|-------|-----------|
| E₁ (面内 x) | 1.0 MPa | ハニカム面内 ≈ 0 |
| E₂ (面内 y) | 1.0 MPa | 同上 |
| **E₃ (板厚方向)** | **1,000 MPa** | 圧縮方向のセル壁剛性 |
| ν₁₂, ν₁₃, ν₂₃ | 0.01 | 微小 |
| G₁₂ (面内剪断) | 1.0 MPa | ≈ 0 |
| **G₁₃** | **400 MPa** | 横剪断 (荷重伝達の主経路) |
| **G₂₃** | **240 MPa** | 横剪断 |
| ρ | 50 | kg/m³ |
| CTE | 23 × 10⁻⁶ | /°C |

ハニカムコアの特徴: **面内剛性 ≈ 0, 板厚方向の圧縮と横剪断で荷重を伝達**。
`MaterialOrientation(orientationType=GLOBAL, axis=AXIS_3)` で板厚方向を 3 軸に整合。

### 3.3 CTE ミスマッチ — H3 固有の熱応力駆動力

| 材料 | CTE (/°C) | ΔT=100°C 時の自由膨張歪 |
|------|-----------|-------------------------|
| CFRP 面内 | 2 × 10⁻⁶ | 0.02% |
| Al-HC コア | **23 × 10⁻⁶** | **0.23%** |
| **差** | **21 × 10⁻⁶** | **0.21%** (= 2,100 μstrain) |

この CTE ミスマッチが界面剥離 (デボンディング) の主要駆動力であり、F8 事故の背景要因と同一メカニズム。

### 3.4 Void Material (開口領域用)

| Property | Value | 備考 |
|----------|-------|------|
| E | **1.0 MPa** | CFRP E₁ の 1.6 × 10⁻⁵ 倍 |
| ν | 0.3 | — |
| ρ | 1 × 10⁻²⁰ tonne/mm³ | 実質質量ゼロ |
| CTE | 0.0 | 熱膨張しない |
| Isotropic | ✅ | MaterialOrientation 不要 |

**剛性比**: E_void / E_CFRP = 1 / 160,000 ≈ **6.25 × 10⁻⁶** → 構造的に「穴」と等価

### 3.5 Ring Frame Material — Isotropic 簡略化

| Property | Value | 備考 |
|----------|-------|------|
| E | 70,000 MPa | CFRP 等方近似 |
| ν | 0.3 | — |
| Shell 厚 | 3.0 mm | |
| 高さ | 50.0 mm | 内皮から半径方向内側 |

---

## 4. Key Technical Decisions

### 4.1 Opening Implementation — Void Section Method

```
                     Real Hole                    Void Section (this model)
                  ┌─────────────┐               ┌─────────────────────────┐
                  │             │               │ ░░░░░░░░░░░░░░░░░░░░░░ │
                  │   (no mesh) │               │ ░░  E=1 MPa mesh  ░░░ │
                  │             │               │ ░░  T=0°C, σ≈0   ░░░ │
                  │             │               │ ░░░░░░░░░░░░░░░░░░░░░░ │
                  └─────────────┘               └─────────────────────────┘
                  Abaqus で困難                  DatumPlane 4枚で実現
```

**実装手順**:
1. DatumPlane × 4 枚/開口で矩形パーティション作成
   - `XZPLANE` × 2 枚: z_center ± diameter/2 (軸方向切断)
   - `DatumPlaneByThreePoints` × 2 枚: θ ± dθ (周方向切断)
2. パーティション内部の face/cell を `findAt()` で特定
3. `Section-Void-Shell` (t=0.01mm, E=1MPa) を割り当て
4. 3 パーツ全て (InnerSkin, Core, OuterSkin) に同一処理

**Void 方式を採用した理由**:
- Abaqus Python API では 3D 曲面上に円形カットを直接開けるのが困難
- `DatumPlane` は平面カットのみ → 矩形近似が最も安定
- 未セクション face は Abaqus 2024 でもメッシュ生成されてしまう → 全要素にセクション割当が必須
- 剛性比 10⁻⁶ で構造的には「穴」とほぼ等価
- 温度 0°C + CTE 0 → 熱膨張もゼロ

### 4.2 Ring Frame Modeling

```
     InnerSkin (Shell)
     ────────────────────────────
                                    ← Tie constraint
     ┌──────┐   ┌──────┐          Ring Frame (Shell)
     │ 50mm │   │ 50mm │          t=3mm, E=70GPa
     │      │   │      │          独立パーツ × N本
     └──────┘   └──────┘
     z=500      z=2500   ...
```

- 各フレーム: **独立 ShellRevolve パーツ** (内径方向 50mm, 60° 弧)
- `positionToleranceMethod=COMPUTED, adjust=ON` で Tie 結合
- **開口干渉チェック**: `|z_frame - z_opening| < r_half + 50mm` → 自動スキップ

| Phase | 全9候補 | スキップ | 実配置 |
|-------|---------|---------|--------|
| Phase 1 | 9 | z=1000, 1500, 2000 (AccessDoor) | **6** |
| Phase 2 | 9 | +z=2500 (HVAC), z=4000 (RF) | **4** |

### 4.3 Tie Constraint Architecture

```
  OuterSkin ────┐
                │ Tie-Core-OuterSkin
  Core ─────────┤
                │ Tie-InnerSkin-Core
  InnerSkin ────┤
                │ Tie-Frame-0, Tie-Frame-1, ...
  RingFrame0 ───┘
  RingFrame1 ───┘
  ...
```

| Tie Name | Main Surface | Secondary Surface | 面の特定方法 |
|----------|-------------|-------------------|-------------|
| Tie-InnerSkin-Core | Core inner face | InnerSkin 全面 | `r` vs `r_inner ± 11.4mm` |
| Tie-Core-OuterSkin | Core outer face | OuterSkin 全面 | `r` vs `r_outer ± 11.4mm` |
| Tie-Frame-{i} | InnerSkin 全面 | Frame i 全面 | `findAt` 全点 |

Core 内外面の判定: 各 face の `pointOn` 座標から `r = √(x² + z²)` を計算し、理論半径との差が `CORE_T × 0.3 = 11.4mm` 以内かで分類。

### 4.4 Multi-Resolution Mesh Strategy

```
                    ╭──── Ogive tip: 50mm seed
                   ╱
                  ╱    50mm global seed
                 │
    ─────────────│──── z=4000: RF Window (15mm local)
                 │
                 │     50mm global
                 │
    ═════════════│════ z=2500: HVAC Door (15mm local)
                 │
                 │     50mm global
                 │
    ████████████████ z=1500: AccessDoor (15mm local, 大面積)
                 │
                 │     50mm global
    ─────────────│──── z=500: Ring Frame (25mm)
                 │
    ═════════════╧════ y=0: Fixed BC
```

| 領域 | Seed サイズ | 要素タイプ | メソッド |
|------|------------|-----------|---------|
| グローバル | 50 mm | S4R (shell), C3D8R (solid) | `seedPartInstance` |
| 開口周辺 | **15 mm** | S4R | `seedEdgeBySize(constraint=FINER)` |
| リングフレーム | 25 mm | S4R | `seedPartInstance` |

開口ローカルリファイン範囲:
- 軸方向: `z_center ± (r_half + margin)`, margin = max(100, r_half × 0.3)
- AccessDoor (D=1300): z=655〜2345mm (1690mm 幅)
- HVAC (D=400): z=2240〜2760mm (520mm 幅)

---

## 5. Results — Numerical Analysis

### 5.1 Summary Table

| 指標 | Phase 1 | Phase 2 | 変化 |
|------|---------|---------|------|
| Outer Skin nodes | 37,373 | 46,146 | +23.5% |
| Elements | 37,095 | 45,815 | +23.5% |
| von Mises 中央値 | 0.39 MPa | 4.46 MPa | **×11.4 上昇** |
| von Mises 95%ile | 17.0 MPa | 17.3 MPa | +1.8% |
| von Mises 最大 | 93.7 MPa | 94.6 MPa | +1.0% |
| 変位 平均 | 2.81 mm | 3.03 mm | +7.8% |
| 変位 最大 | 29.6 mm | 27.4 mm | -7.4% |
| 温度範囲 | 0–120°C | 0–120°C | — |
| ODB サイズ | 44 MB | 66 MB | +50% |

**解釈**:
- **中央値の大幅上昇** (×11.4): Phase 2 は複数開口の相互作用で広範囲に応力が再分配
- **最大応力はほぼ同一** (~94 MPa): AccessDoor 縁部が両 Phase で支配的
- **最大変位の減少**: Phase 2 はフレーム配置が 6→4 本に減少するが、開口による剛性低下で応力分布が変化
- 94 MPa は CFRP T1000G 許容応力 (~700 MPa) の **13%** → 十分安全

### 5.2 応力集中係数 (SCF) の検証

理論的な円形穴の応力集中係数 (Kirsch 解, 二軸応力):

> **SCF = 3.0** (等方性材料, 単軸引張)

実モデルでの推定:
| 指標 | 値 | 計算 |
|------|-----|------|
| 開口縁 最大応力 | ~94 MPa | nodes.csv から |
| 遠方場 応力 (中央値) | ~0.39 MPa (P1) / ~4.46 MPa (P2) | — |
| 遠方場 応力 (95%ile) | ~17 MPa | 開口縁を除外した大域的応力 |
| 推定 SCF | 94 / 17 ≈ **5.5** | 95%ile を基準 |

理論値 3.0 より大きいのは: (1) 異方性材料, (2) 矩形パーティション角部の集中, (3) 熱応力の非均一性 が原因。

---

## 6. Results — 2D Visualization (matplotlib)

### 6.1 von Mises Stress Comparison

![Stress Comparison](images/realistic_fairing/stress_comparison.png)

- θ-y 平面へのマッピング: 開口縁部で赤色帯が明瞭
- Phase 2 は複数開口の相互作用で全体的に応力上昇

### 6.2 Displacement

![Displacement Comparison](images/realistic_fairing/displacement_comparison.png)

![Displacement Profile](images/realistic_fairing/displacement_profile.png)

- ノーズ先端で最大変位 (~30mm) — 自由端の累積膨張
- リングフレーム位置 (横線) で局所的な変位抑制効果
- Phase 2 はバレル中央部の変位がやや増大（開口による剛性低下）

### 6.3 Temperature Distribution

![Temperature](images/realistic_fairing/temperature_comparison.png)

- 外皮 120°C / 内皮 20°C の熱勾配が正しく適用
- 開口部 (void) は温度 0°C — 膨張ゼロ

### 6.4 Stress Distribution

![Stress Histogram](images/realistic_fairing/stress_histogram.png)

- Phase 1: ロングテール分布、中央値 0.39 MPa、開口縁のみ高応力テール
- Phase 2: 分布が右シフト (中央値 4.46 MPa)、複数開口の影響で広範

### 6.5 Opening Detail Views (Phase 2)

| AccessDoor φ1300 | HVAC Door φ400 | RF Window φ400 |
|:-:|:-:|:-:|
| ![AccessDoor](images/realistic_fairing/detail_AccessDoor.png) | ![HVAC](images/realistic_fairing/detail_HVAC_Door.png) | ![RF](images/realistic_fairing/detail_RF_Window.png) |

- 各開口周辺で明確な応力集中
- 緑破線 = 開口境界（矩形パーティション）
- AccessDoor 角部で最大応力 → Phase 3 でダブラー補強が必要

---

## 7. Results — 3D Visualization (PyVista)

### 7.1 Mesh Overview

| Phase 1 (AccessDoor + 6 Frames) | Phase 2 (5 Openings + 4 Frames) |
|:-:|:-:|
| ![P1 Mesh](images/realistic_fairing_3d/01_mesh_overview_p1.png) | ![P2 Mesh](images/realistic_fairing_3d/02_mesh_overview_p2.png) |

- 水色 = メッシュ面 (S4R shell), シアン線 = リングフレーム, 赤/青/緑円 = 開口マーカー
- オジーブノーズ先端の形状が確認可能
- 開口周辺の細密メッシュ (15mm) vs グローバル (50mm) の密度差

### 7.2 von Mises Stress — 3D

| Phase 1 | Phase 2 |
|:-:|:-:|
| ![P1 Stress](images/realistic_fairing_3d/03_stress_p1.png) | ![P2 Stress](images/realistic_fairing_3d/04_stress_p2.png) |

- Hot colormap: 黒=低応力, 赤=中, 黄〜白=高応力
- 開口内部 (void) は黒 (σ ≈ 0)
- Phase 2 は HVAC/RF 開口周辺にも応力集中パターンが出現

### 7.3 Displacement — 3D

| Phase 1 | Phase 2 |
|:-:|:-:|
| ![P1 Disp](images/realistic_fairing_3d/05_disp_p1.png) | ![P2 Disp](images/realistic_fairing_3d/06_disp_p2.png) |

- Turbo colormap: 紫=0mm (底面固定) → 赤=~30mm (ノーズ先端)
- 熱膨張の累積により先端ほど変位が大きい
- 1/6 セクタのエッジ (θ=0°, 60°) で変位パターンが確認可能

### 7.4 Temperature — 3D

| Phase 1 | Phase 2 |
|:-:|:-:|
| ![P1 Temp](images/realistic_fairing_3d/07_temp_p1.png) | ![P2 Temp](images/realistic_fairing_3d/08_temp_p2.png) |

- Coolwarm colormap: 赤=120°C (外皮), 青=0°C (void)
- Phase 2: AccessDoor (大), HVAC, RF (中) の 3 開口が **青い矩形** として明瞭
- Void 領域の温度 0°C は意図的な設定 (CTE=0 で膨張ゼロ)

### 7.5 AccessDoor Detail — Mesh & Stress

| Phase 1 | Phase 2 |
|:-:|:-:|
| ![P1 Detail](images/realistic_fairing_3d/09_detail_p1.png) | ![P2 Detail](images/realistic_fairing_3d/10_detail_p2.png) |

- メッシュエッジ表示: 開口周辺 15mm vs グローバル 50mm の密度差が確認可能
- 開口角部で局所的な高応力 (黄〜白) → SCF ≈ 5.5
- Phase 2 右上に HVAC Door も視認可能

### 7.6 Multi-View (Phase 2)

| Stress 4-View | Displacement 4-View |
|:-:|:-:|
| ![MV Stress](images/realistic_fairing_3d/11_multiview_stress_p2.png) | ![MV Disp](images/realistic_fairing_3d/12_multiview_disp_p2.png) |

4方向 (iso / front / side / top) からの同時確認。Top view でセクタ扇形形状が明瞭。

### 7.7 Phase Comparison (Side-by-Side)

![Stress Comparison](images/realistic_fairing_3d/13_comparison_stress.png)
![Displacement Comparison](images/realistic_fairing_3d/14_comparison_disp.png)

Phase 1 (左) vs Phase 2 (右) を同一スケールで直接比較。

### 7.8 Deformed Shape (×50 Exaggeration)

| Phase 1 | Phase 2 |
|:-:|:-:|
| ![P1 Deformed](images/realistic_fairing_3d/15_deformed_p1.png) | ![P2 Deformed](images/realistic_fairing_3d/16_deformed_p2.png) |

- グレー半透明 = 変形前形状, カラー = 変形後 (50 倍拡大)
- 熱膨張による**外方向への径方向変形**が明瞭
- ノーズ先端は自由端のため最大変位

---

## 8. Physical Validation

### 8.1 検証チェックリスト

| チェック項目 | 結果 | 根拠 | 判定 |
|---|---|---|:---:|
| 応力集中 | 開口縁で上昇 | 理論 SCF ≈ 3, 実測 ≈ 5.5 (異方性) | ✅ |
| 熱変形パターン | ノーズ先端最大 | 自由端の累積膨張 | ✅ |
| フレーム補剛 | 変位プロファイルに段差 | Tie 拘束の効果 | ✅ |
| 温度勾配 | Outer 120°C > Core 70°C > Inner 20°C | 単調増加, 整合性 OK | ✅ |
| 最大応力レベル | ~94 MPa | CFRP 許容 ~700 MPa の 13% → 安全 | ✅ |
| Void 領域 | σ ≈ 0, T = 0°C, u ≈ 0 | 構造的穴として機能 | ✅ |
| CTE ミスマッチ | 界面に応力集中 | CFRP 2e-6 vs Al 23e-6 | ✅ |
| 底面 BC | y=0 で u=0 | 変位プロファイル原点 = 0 | ✅ |

### 8.2 実機との対応

| モデルパラメータ | 本モデル値 | H3 推定値 | 整合性 |
|---|---|---|:---:|
| 直径 | φ5,200 mm | φ5,200 mm | ✅ |
| 全長 | 10,400 mm | ~10,400 mm (Type-S) | ✅ |
| パネル厚 | 40 mm (1+38+1) | ~40 mm (KHI公表) | ✅ |
| ノーズ形状 | タンジェントオジーブ | オジーブ (KHI) | ✅ |
| 積層 | [45/0/-45/90]s | QI 推定 | ✅ |
| AccessDoor | φ1,300 mm | φ1,000–1,300 mm | ✅ |
| Ring Frame 間隔 | 500 mm | 推定 500–1,000 mm | ✅ |

---

## 9. Abaqus 実装上の注意点 (Lessons Learned)

### 9.1 FaceArray vs Python list

```python
# ❌ これはエラーになる
assembly.Surface(side1Faces=python_list_of_faces, name='...')

# ✅ findAt() で FaceArray を取得
pts = tuple((f.pointOn[0],) for f in matching_faces)
face_seq = inst.faces.findAt(*pts)
assembly.Surface(side1Faces=face_seq, name='...')
```

Abaqus Python API の `Surface()`, `Set()` はネイティブの `FaceArray` / `CellArray` 型のみ受け付ける。Python リストは拒否される。

### 9.2 未セクション要素の罠

```
*** ERROR: 37671 elements have missing property definitions
```

Abaqus 2024 は全 geometry face/cell を強制的にメッシュ化する。
セクション未割当の face があると上記エラーで solver が停止。
→ **Void Section** で開口領域にもセクションを割り当てる必要がある。

### 9.3 異方性材料と MaterialOrientation

```
*** ERROR: Anisotropic material properties without a local orientation system
```

`LAMINA`, `ENGINEERING_CONSTANTS` 型の材料は **MaterialOrientation** が必須。
Core (ENGINEERING_CONSTANTS) にも以下が必要:

```python
p_core.MaterialOrientation(
    region=region, orientationType=GLOBAL,
    axis=AXIS_3, additionalRotationType=ROTATION_NONE
)
```

### 9.4 Thermal Load の INP パッチ

Abaqus Python CAE API は `*Initial Conditions, type=TEMPERATURE` の直接設定に制約がある。
`scripts/patch_inp_thermal.py` で INP ファイルに後付けで温度条件を注入:

```
*Initial Conditions, type=TEMPERATURE
PART-OUTERSKIN-1.Set-All, 20.0
PART-INNERSKIN-1.Set-All, 20.0
PART-CORE-1.Set-All, 20.0
```

---

## 10. Usage

```bash
# Phase 1: AccessDoor + 6 Ring Frames
cd abaqus_work
abaqus cae noGUI=../src/generate_realistic_fairing.py -- --job Job-Realistic-P1 --phase 1 --no_run
python ../scripts/patch_inp_thermal.py Job-Realistic-P1.inp
abaqus job=Job-Realistic-P1 input=Job-Realistic-P1.inp cpus=4

# Phase 2: All Openings + 4 Ring Frames
abaqus cae noGUI=../src/generate_realistic_fairing.py -- --job Job-Realistic-P2 --phase 2 --no_run
python ../scripts/patch_inp_thermal.py Job-Realistic-P2.inp
abaqus job=Job-Realistic-P2 input=Job-Realistic-P2.inp cpus=4

# Extract results
abaqus python ../src/extract_odb_results.py --odb Job-Realistic-P1.odb --output ../dataset_realistic/phase1

# 2D visualization
python scripts/visualize_realistic_results.py

# 3D visualization (PyVista)
python scripts/visualize_realistic_3d.py
```

---

## 11. File Map

| ファイル | 役割 |
|----------|------|
| `src/generate_realistic_fairing.py` | Abaqus Python スクリプト (942 行) |
| `src/extract_odb_results.py` | ODB → CSV 抽出 (変更不要) |
| `scripts/patch_inp_thermal.py` | INP 熱条件パッチ |
| `scripts/visualize_realistic_results.py` | matplotlib 2D 可視化 (9 枚) |
| `scripts/visualize_realistic_3d.py` | PyVista 3D 可視化 (16 枚) |
| `dataset_realistic/phase1/` | Phase 1 抽出結果 (nodes.csv, elements.csv, metadata.csv) |
| `dataset_realistic/phase2/` | Phase 2 抽出結果 |
| `figures/realistic_fairing/` | 2D 図 |
| `figures/realistic_fairing_3d/` | 3D 図 |
