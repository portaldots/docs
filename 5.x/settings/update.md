---
description: セキュリティのため、PortalDotsは定期的にアップデートすることをおすすめします。
---

# PortalDotsのアップデート

## PortalDotsのアップデートを行う <a href="#update" id="update"></a>

{% hint style="warning" %}
**PortalDots 5.1.0 以降へアップデートする場合（PHP 8.3 以上が必要）**

PortalDots 5.1.0 から必要な PHP バージョンが 8.3 以上になりました。アップデート作業を始める前に、次の2点を先に切り替えてください。

1. サーバーのコントロールパネルで、Web サイトの PHP バージョンを **8.3 以上** に切り替える。
2. メール一斉配信などのために CRON を設定している場合は、設置済みの CRON スクリプトや CRON コマンドで指定している PHP のパスも **PHP 8.3 以上** に変更する（例: ロリポップ！レンタルサーバーの `cron/lolipop.sh` は `/usr/local/bin/php8.3`、コアサーバー V2 の CRON コマンドは `/opt/alt/php83/usr/bin/php`）。

Web 側の PHP だけを切り替えて CRON 側を変更しない場合、画面は開けてもメールの一斉配信などの定期処理が停止します。また、PHP 8.3 未満のままアップデートすると PortalDots を開けなくなります。
{% endhint %}

PortalDotsのアップデートを行うには、以下の手順に従ってください。

1. 「スタッフモード」を開きます。
2. メニューから「PortalDotsのアップデートの確認」を選びます。
3. アップデートが可能な場合、PortalDotsをアップデートする方法が表示されます。画面の指示に従ってPortalDotsをアップデートしてください。

{% hint style="warning" %}
メジャーバージョンをまたぐアップデート（PortalDots 4からPortalDots 5へのアップデートなど）はできません。メジャーバージョンをまたいでアップデートした場合、PortalDotsは動作しません。
{% endhint %}

## アップデート後、PortalDotsが開けなくなった場合 <a href="#cannot-open" id="cannot-open"></a>

アップデートを行ったことでPortalDotsを開けなくなってしまった場合、以下の記事を参照してPortalDotsを再インストールしてください。

{% content-ref url="./cannot-open.md" %}
[./cannot-open.md](./cannot-open.md)
{% endcontent-ref %}