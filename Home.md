ディレクトリ構造
----------------------------------

本リポジトリのディレクトリ構造の概要は以下の通りです

```
/
├ Vagrantfile => Vagrantの設定ファイル
├ provision/
│   ├ LAMP.yml => LAMP環境構築用のメイン処理
│   ├ _secret.yml => Cloudflareの設定情報
│   ├ group_vars
│   │   └  all.yml => 共通の変数定義ファイル
│   ├ host_vars
│   │   └  default.yml => 各仮想マシン専用の変数定義ファイル
│   │                      (※利用方法に合わせてこのファイルを編集)
│   └ roles/
│        ├ apache/ => Apacheのインストールおよびセットアップ
│        ├ common/ => 共通処理
│        ├ mailcatcher/ => MailCatcherのインストールおよびセットアップ
│        ├ mysql/  => MySQLのインストールおよびセットアップ
│        ├ php/ => PHPのインストールおよびセットアップ
│        ├ phpmyadmin/ => phpMyAdminのインストールおよびセットアップ
│        └ wp-cli/ => WP-CLIのインストール
└ public/  => Webサーバーのドキュメントルートとして割り当て(※初期値)
```


Windows 10でのセットアップ(例)
----------------------------------

### PCのセットアップ

1. セキュリティポリシーの設定を変更  
  `Set-ExecutionPolicy -ExecutionPolicy Unrestricted`

2. [Chocolatey](https://chocolatey.org/)のインストール  
  `iwr https://chocolatey.org/install.ps1 -UseBasicParsing | iex`  
  ※インストール方法の詳細は[公式サイト](https://chocolatey.org/install)を参照  
  ※要PowerShellを管理者モードで開く

3. [Vagrant](https://www.vagrantup.com/)のインストール  
  `choco install vagrant -y`

4. [rsync(cwRsync Free Edition)](https://www.itefix.net/content/cwrsync-free-edition)のインストール  
  `choco install rsync -y`

5. **Check!** ユーザープロファイルのフォルダ名を確認   
　エクスプローラーのパスに `%HOMEPATH%` を入力して開いてください   
　フォルダの最後のフォルダ名が半角英数字以外の場合には、 **6.** に進んでください  
　その他の場合には、 **8.** に進んでください   
　※「ファイル名を指定して実行」に`%HOMEPATH%`を入力すると、異なるパスで開いてしまうので注意

6. .vagrant.dフォルダを移動する   
　`%HOMEPATH%`の中にある`.vagrant.d`フォルダを`C:\`に移動します。   
　`%HOMEPATH%\.vagrant.d` -> `C:\.vagrant.d`   

7. 環境変数に追加する    
  `PC`を右クリック -> `プロパティ`をクリック -> `システムの詳細設定`をクリック    
　　-> `詳細設定`タブをクリック -> `環境変数`をクリック -> `システム環境変数`の`新規`ボタンをクリック    
　　-> 変数名に`VAGRANT_HOME` 変数値に`c:\.vagrant.d`を入力 -> `OK`をクリック x3回    

7. パスを有効にするために再起動

8. [Vagrant Sakura Provider](https://github.com/tsahara/vagrant-sakura)のインストール  
    `vagrant plugin install vagrant-sakura`

※インストール方法の詳細などは各アプリのサイトを参照してください  
※ Chocolateyを利用してアプリをインストールする場合は、  
  PowerShellを右クリックし、「管理者として実行」より起動してください


### あれば便利なもの

* 独自ドメイン + [Cloudflare](https://www.cloudflare.com/)のアカウント
  * Cloudflareでの準備に時間がかかるので、使用する場合には前もって準備しておく必要があります
* [Vagrant Host Manager](https://github.com/devopsgroup-io/vagrant-hostmanager)
  * hostsファイルの書換を行う
  * 独自ドメイン + Cloudflareを利用しない場合の代替えとして利用
* [WinSCP](https://winscp.net/eng/docs/lang:jp)  
  * Chocolateyを利用したインストール
    * `choco install winscp -y`
  * PC側のファイルの変更を監視して、リアルタイムにサーバーに同期させる
    * [SFTPを使ってファイルをアップロードする(WinSCP編) | Conoha](https://www.conoha.jp/guide/sftpwinscp.php)
    * [WinSCPでPCとサーバーの同期とミラーリングアップロードの使い方 | 9ineBB](http://9-bb.com/winscp%E3%81%A7pc%E3%81%A8%E3%82%B5%E3%83%BC%E3%83%90%E3%83%BC%E3%81%AE%E5%90%8C%E6%9C%9F%E3%81%A8%E3%83%9F%E3%83%A9%E3%83%BC%E3%83%AA%E3%83%B3%E3%82%B0%E3%82%A2%E3%83%83%E3%83%97%E3%83%AD%E3%83%BC/)
* [Rapid Environment Editor](https://www.rapidee.com/en/about)
  * Chocolateyを利用したインストール
    * `choco install rapidee -y --ignore-checksums`
    * ※なぜかチェックサムが一致しない・・
  * さくらクラウドのAPI情報を環境変数に設定する
    * [環境変数を編集するなら Rapid Environment Editor がオススメ](http://blogs.osdn.jp/2016/04/07/rapidee.html)


### こんなときは

* ` TASK [php : install composer] ` で ` FAILED! ` が発生する

gitでクローンした際に改行コードが自動変換されている可能性があります。   

AutoCRLFにinputを設定してから、再度クローンを行ってください。   

` git config --global core.autocrlf input `

* ` Waiting for SSH to become available... ` でフリーズしてしまう

~/.ssh/vagrant のファイルと、Vagrantファイルに記載のさくらクラウドの公開鍵のリソースIDが一致していない可能性があります。   

OpenSSHに登録されている公開鍵、もしくはフィンガープリントを確認してください。
