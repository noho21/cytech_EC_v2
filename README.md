# Cytech EC

Java / Spring Boot を使用して作成したECサイトです。  
ユーザー登録、ログイン、商品一覧、商品詳細、カート、注文処理など、ECサイトの基本機能を実装しています。

## 公開URL

https://cytechecv2-production.up.railway.app/cytechEC/login

## 使用技術

- Java
- Spring Boot
- Spring Security
- Thymeleaf
- MySQL
- JPA / Hibernate
- HTML / CSS / JavaScript
- Railway
- Git / GitHub

## 主な機能

- ユーザー登録
- ログイン / ログアウト
- 商品一覧表示
- 商品詳細表示
- 口コミ投稿
- カート追加
- 注文処理
- セール商品の表示

## 工夫した点

- Spring Securityを使用し、ログイン必須ページと未ログインでも閲覧できるページを分けました。
- Controller、Service、Repositoryを分け、役割を意識した構成にしました。
- Thymeleafを使用し、DBから取得した商品情報を画面に表示できるようにしました。
- MySQLと連携し、ユーザー情報や商品情報を永続化しました。
- Railwayを使用してアプリケーションとデータベースをデプロイしました。

## 苦労した点

デプロイ時に、ローカル環境と本番環境でDB接続設定が異なる点に苦労しました。  
Railwayの環境変数を使用して、Spring Bootから本番用MySQLへ接続できるように修正しました。

