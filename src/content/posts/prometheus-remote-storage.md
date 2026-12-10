---
title: "Prometheusリモートストレージの比較"
date: 2026-03-14T12:00:00+09:00
category: "kubernetes"
draft: false
tags: ["kubernetes", "prometheus"]
---

Prometheusのメトリクスを長期保存するための選択肢として、Thanos・Cortex・Mimirがあります。業務で検討する機会があったので、それぞれの特徴やコミュニティの動向を簡単にまとめました。

### 比較表

| | [Thanos](https://thanos.io/) | [Cortex](https://cortexmetrics.io/) | [Mimir](https://grafana.com/oss/mimir/) |
|---|---|---|---|
| 開発主体 | コミュニティ | コミュニティ | Grafana Labs中心 |
| ライセンス | Apache 2.0 | Apache 2.0 | AGPL-3.0 |
| CNCF | Incubating | Incubating | - |
| 連携方式 | Sidecar / remote_write | remote_write | remote_write |
| 主な用途 | 既存のPrometheusに長期保存を追加 | 複数チームのメトリクスを集約 | 大規模なメトリクス基盤 |

連携方式は、Prometheusと同じPodにコンテナを追加するSidecar方式と、Prometheusからメトリクスを送信するremote_write方式があります。Thanosは両方に対応し、CortexとMimirはremote_writeを使います。

### 各プロジェクトの特徴

#### Thanos

既存のPrometheusを活かしながら長期保存や複数クラスタの横断検索を追加できるプロジェクトです。Sidecar方式で段階的に導入できるので、今の監視環境を拡張したい場合に向いています。

CNCFのIncubatingプロジェクトで、コミュニティ主導で開発されています。公開ミーティングやPrometheusコミュニティとの交流もあり、既存環境をベースに長く運用する候補として検討しやすいと思います。[コミュニティの活動](https://thanos.io/tip/contributing/community.md/)も公開されています。

#### Cortex

複数チームのメトリクスを分離しながら、共通の基盤に集約する用途に向いています。Thanosと同じくCNCFのIncubatingプロジェクトで、Apache 2.0ライセンスです。

Mimirの分岐後もコミュニティによる開発が続いています。2025年には[公式ブログ](https://cortexmetrics.io/blog/)が始まり、機能改善や運用ノウハウも発信されています。共通の監視基盤を作りたい場合に、ライセンスも含めて比較したい選択肢です。

#### Grafana Mimir

Grafana LabsがCortexをベースに公開したプロジェクトで、大規模なメトリクス基盤に向いています。Grafana Cloudでの運用経験を開発に反映している点が特徴です。[公式サイト](https://grafana.com/oss/mimir/)でも、Grafana Labsが開発を主導する方針を示しています。

商用サービスと並行して開発されているため、継続的な改善を期待しやすいと思います。新しく共通の監視基盤を作るなら有力な候補ですが、ライセンスはAGPL-3.0です。

### まとめ

既存のPrometheusに長期保存を追加するならThanos、新しく大規模な監視基盤を作るならMimirを中心に検討するのが良さそうです。Apache 2.0のライセンスで複数チームのメトリクスを集約したい場合は、Cortexも候補になります。
