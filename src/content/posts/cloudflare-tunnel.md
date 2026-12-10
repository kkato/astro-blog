---
title: "Cloudflare Tunnelを使っておうちk8sクラスタにアクセスする"
date: 2026-03-01T13:27:12+09:00
category: "kubernetes"
draft: false
tags: ["kubernetes", "cloudflare", "argocd"]
---

Cloudflare Tunnelを使うと、パブリックIPやポート開放なしにKubernetesクラスタ上のサービスをインターネットに公開できます。
今回はCloudflare Tunnelの作成から、cloudflare-tunnel-ingress-controllerを使ってKubernetesのIngressリソースで自動的にトンネル経由の公開を行う設定までをまとめました。

### Cloudflare Tunnelの仕組み

通常、クラスタ内のサービスを外部に公開するにはパブリックIPの取得やルーターのポート開放が必要です。Cloudflare Tunnelを使うとクラスタ側からCloudflareへアウトバウンド接続を張るだけで、Cloudflare経由で外部からのアクセスを受けられるようになります。

cloudflare-tunnel-ingress-controllerを使うと、KubernetesのIngressリソースを作成するだけで自動的にCloudflare Tunnelのルーティングが設定されます。通常のIngress Controllerと同じ使い勝手でトンネル経由の公開が可能です。

### Cloudflare Tunnelの作成

Cloudflareダッシュボードからトンネルを作成します。

**ネットワーク > Tunnels** に移動し、「トンネルを作成」をクリックします。

![](/images/cloudflare-tunnel/create-cloudflare-tunnel1.png)

トンネル名を入力します。ここでは `kkato.app` としました。

![](/images/cloudflare-tunnel/create-cloudflare-tunnel2.png)

トンネルが作成されると、環境のセットアップ画面が表示されます。今回はKubernetes側から接続するため、この画面でのコマンド実行は不要です。

![](/images/cloudflare-tunnel/create-cloudflare-tunnel3.png)

作成が完了するとトンネルの概要が表示されます。

![](/images/cloudflare-tunnel/create-cloudflare-tunnel4.png)

### Cloudflare APIトークンの作成

cloudflare-tunnel-ingress-controllerがCloudflare APIを操作するためのトークンを作成します。

[Cloudflareダッシュボード](https://dash.cloudflare.com/profile/api-tokens)のAPIトークンページにアクセスし、「Create Token」から「Create Custom Token」を選択します。

以下の権限を設定します。

- **Account** / **Cloudflare Tunnel** / **Edit**
- **Zone** / **DNS** / **Edit**

### Secretの作成

APIトークン、アカウントID、トンネル名をKubernetesのSecretに登録します。先にnamespaceを作成しておきます。

```bash
kubectl create namespace cloudflare-tunnel-ingress-controller

kubectl create secret generic cloudflare-credentials \
  -n cloudflare-tunnel-ingress-controller \
  --from-literal=api_token='<your-api-token>' \
  --from-literal=account_id='<your-account-id>' \
  --from-literal=tunnel_name='kkato.app'
```

アカウントIDはCloudflareダッシュボードで確認できます。トンネル名は先ほど作成した名前に合わせます。

### cloudflare-tunnel-ingress-controllerのインストール

Argo CD Applicationとして定義します。Helm Chartと、values.yamlを置いたGitリポジトリを指定します。

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: cloudflare-tunnel-ingress-controller
  namespace: argocd
spec:
  project: default
  sources:
    - repoURL: https://helm.strrl.dev
      chart: cloudflare-tunnel-ingress-controller
      targetRevision: 0.0.22
      helm:
        valueFiles:
          - $values/addons/cloudflare-tunnel-ingress-controller/values.yaml
    - repoURL: git@github.com:kkato/k8s
      targetRevision: main
      ref: values
  destination:
    server: https://kubernetes.default.svc
    namespace: cloudflare-tunnel-ingress-controller
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

values.yamlでは、先ほど作成したSecretを参照します。

```yaml
cloudflare:
  secretRef:
    name: cloudflare-credentials
    accountIDKey: account_id
    tunnelNameKey: tunnel_name
    apiTokenKey: api_token
```

### Ingressリソースでサービスを公開する

cloudflare-tunnel-ingress-controllerが動作していれば、`ingressClassName: cloudflare-tunnel` を指定したIngressリソースを作成するだけでサービスが公開されます。

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-app
spec:
  ingressClassName: cloudflare-tunnel
  rules:
    - host: my-app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: my-app
                port:
                  number: 80
```

Ingressを適用するとcloudflare-tunnel-ingress-controllerが自動的にCloudflare Tunnel側のルーティングを設定してくれます。DNSレコードもCloudflareに自動登録されるため、追加の設定は不要です。
