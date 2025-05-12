# aws

## initial

- AdministratorAccessのポリシーを持ったアカウントを作成
- awsの鍵を発行

## aws cli

### インストール

https://docs.aws.amazon.com/ja_jp/cli/latest/userguide/install-cliv2.html

```
$ curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o "AWSCLIV2.pkg"
$ sudo installer -pkg AWSCLIV2.pkg -target /
$ aws configure
```

### ログを見る

https://dev.classmethod.jp/articles/tail-cloudwatch-logs-group/

## 環境作成

- iamの設定
- route53の設定
- [コードで学ぶAWS入門](https://tomomano.github.io/learn-aws-by-coding/)
- [AWS のアーキテクチャ図サンプル](https://aws.amazon.com/jp/builders-flash/202204/way-to-draw-architecture/?awsf.filter-name=*all)
- [業務でAWSを利用する時に知っておくべきポイント10選](https://qiita.com/mczki/items/4a423c7a4fac8bbde554)

## awsログ

- [AWS ログ管理のベースライン](https://mazyu36.hatenablog.com/entry/2023/03/17/184805)
- [AWSにおけるアプリケーションのログ記録のベストプラクティス](https://qiita.com/hasmukhrathod_nttdintellilink/items/f05529cd7e6ad5a50a06)