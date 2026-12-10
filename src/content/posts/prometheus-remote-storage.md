---
title: "Prometheusリモートストレージの比較"
date: 2026-03-14T12:00:00+09:00
category: "kubernetes"
draft: false
tags: ["kubernetes", "prometheus"]
---

Prometheusはデフォルトでローカルディスクにメトリクスを保存しますが、長期保存のためにはリモートストレージが必要になります。代表的な選択肢としてThanos・Cortex・Mimirの3つがあり、業務で検討する機会があったので比較してまとめました。

### 比較表

| | [Thanos](https://thanos.io/) | [Cortex](https://cortexmetrics.io/) | [Mimir](https://grafana.com/oss/mimir/) |
|---|---|---|---|
| 開発主体 | コミュニティ | コミュニティ | Grafana Labs中心 |
| ライセンス | Apache 2.0 | Apache 2.0 | AGPL-3.0 |
| CNCF | Incubating | Incubating | - |
| 連携方式 | Sidecar / remote_write | remote_write | remote_write |
| 主な用途 | 既存のPrometheusに長期保存を追加 | 複数チームのメトリクスを集約 | 大規模なメトリクス基盤 |

連携方式は、Prometheusと同じPodにコンテナを追加するSidecar方式と、Prometheusからメトリクスを送信するremote_write方式があります。Thanosは両方に対応しており、CortexとMimirはremote_writeでデータを受け取ります。

### 各プロジェクトの特徴

#### Thanos

コミュニティ主導でCNCF Incubatingプロジェクトになっています。最大の特徴はSidecar方式で、既存のPrometheusに手を加えずに横に並べる形でデプロイできます。長期保存に加えて、複数クラスタのメトリクスを横断して検索することもできます。

既存のPrometheusをそのまま活かせる点が最大の強みで、段階的に導入できます。

#### Cortex

Thanosと同じくCNCF Incubatingプロジェクトで、ライセンスはApache 2.0です。複数チームのメトリクスを分離しながら、共通の基盤に集約できるのが特徴です。

Mimirの分岐後もコミュニティによる開発が続いており、2025年には[公式ブログ](https://cortexmetrics.io/blog/)も始まっています。

#### Grafana Mimir

Grafana LabsがCortexをベースに公開したプロジェクトです。Grafana Cloudでの運用経験が開発に反映されており、大規模なメトリクス基盤を想定しています。開発はGrafana Labsが主導しています。

ライセンスがAGPL-3.0である点は注意が必要です。内部利用であれば問題になりにくいですが、Mimirを組み込んだサービスを外部に提供する場合はソースコードの開示義務が生じます。

### まとめ

既存のPrometheusに手を加えずに長期保存だけ追加したい場合はThanosが最も低リスクです。新しく大規模な監視基盤を作る場合はMimirが有力だと思います。ただしMimirのAGPLライセンスが組織のポリシーに合わない場合は、Apache 2.0のThanosかCortexが選択肢になります。
