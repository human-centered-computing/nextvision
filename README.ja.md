[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextVision

**状況：計画とリポジトリのひな型のみ。実装、デプロイ、研究成果、調達の実績を示すものではありません。初回パイロットは機関と倫理の承認を前提にハラン大学を予定し、まず合成データを用い、その後農業者に任意参加を呼びかけます。**

## 目的
独立して再利用できる画像・動画処理基盤。農場専用でも NextView の複製でもない。

## 構成と対象範囲
画質改善（RetinexTapetum）、検出、セグメンテーション、分類、追跡、動画分析（Tapetum Sentinel）、OCR、データセット・モデル学習、評価、バージョン管理された推論 API。

## 議論・研究上の問い
- 低照度の補正は見た目だけでなく後続の検出や追跡を改善するか。
- 実験室、温室、校内、季節ごとの光、ドローン画像の間でデータ漏えいなく汎化するにはどうするか。
- エッジ推論と集中推論の精度、遅延、計算資源、プライバシー、誤警報にはどんなトレードオフがあるか。

## 境界と責任
視覚処理ジョブ、モデル・パイプラインの版、空間出力を担当する。NextAI は API 経由で提供元やモデルに接続し、NextIoT はカメラ・機器のメタデータと取り込み、NextStorage は許可済み媒体、NextGeo は地理参照を担当する。運用上の解釈は利用側が担う。Tapetum 各事業の独立性、履歴、ライセンスを保ち、レビュー済みのアダプターのみを再利用する。生体監視や未審査の健康・疾患診断を行わない。

## 最初のマイルストーン案
合成または利用許可のある画像を用いる再現可能なジョブ。元画像と改善画像を比較し、物体検出、必要に応じて追跡を行う。API で状態とモデル・しきい値メタデータ、レビュー済みラベル、目視確認できる出力を提供する。まずバッチ、動画とエッジは後で扱う。

## 評価と受け入れ基準の案
ベースラインと改善処理で同じ保留データを使用する。正解データがあれば PSNR/SSIM/LPIPS、適用に応じて mAP、適合率と再現率、誤報、追跡 IDF1、p95 遅延、画像あたりの資源を測る。テナント間の媒体アクセスは禁止。信頼度と失敗例を報告し、測定なしで効果を主張しない。

## 設計上の依存先（実行時の連携ではない）
[NextIoT](https://github.com/human-centered-computing/nextiot) · [NextAI](https://github.com/human-centered-computing/nextai) · [NextStorage](https://github.com/human-centered-computing/nextstorage) · [NextData](https://github.com/human-centered-computing/nextdata) · [NextRole](https://github.com/human-centered-computing/nextrole) · [NextEthics](https://github.com/human-centered-computing/nextethics) · [NextGeo](https://github.com/human-centered-computing/nextgeo) · [NextNotify](https://github.com/human-centered-computing/nextnotify)

**想定利用先:** [NextAgro](https://github.com/human-centered-computing/nextagro) · [NextEnergy](https://github.com/human-centered-computing/nextenergy) · [NextWater](https://github.com/human-centered-computing/nextwater) · [NextGeo](https://github.com/human-centered-computing/nextgeo)

## 関連する取り組みと参考資料
- 独立した製品リポジトリ: [NextVision](https://github.com/human-centered-computing/nextvision)
- 正本となる分析: [NVISION-A01](https://github.com/human-centered-computing/nextroadmap/blob/main/NextVision/ANALYSIS.md)
- 研究の議論: [NextAgora / NextVision](https://github.com/human-centered-computing/nextagora/tree/main/discussions/next-vision)
- フレームワーク仕様: [NextVision](https://github.com/human-centered-computing/nextlife-framework/tree/main/NextVision)

関連する文書のプルリクエストが一通りレビュー・マージされた後、main の正本へのリンクが利用可能になります。

**参考資料（2026-12-06に確認。候補であり承認済みの版ではない）:**
- [RetinexTapetum / tapetum-framework](https://github.com/human-centered-computing/tapetum-framework)
- [Tapetum Sentinel](https://github.com/human-centered-computing/tapetum-sentinel)
- [OpenCV](https://opencv.org/about/)

実装前に、責任を負うメンテナーと独立したレビュアーを記録します。AI の支援を利用して作成しました。研究上の問いと受け入れ目標は提案であり、研究結果ではありません。

HCC のソフトウェアの既定ライセンスは AGPL-3.0 です。モデル、データセット、取り込む素材には別のライセンスや許可が適用される場合があります。第三者のコードやデータは複製していません。
