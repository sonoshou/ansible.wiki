# Ansibleの導入

## 概要

**Ansible**は構成管理ツールの一つ。  
**Chef**や**Puppet**などと並んで、**Infrastructure as a Code**の文脈で語られることが多い。

主な特徴として、

- エージェントレス
  - 構築対象にエージェントは不要。
- シンプル
  - 設定ファイルが少なく、yamlで読みやすく、シンプル
- パワフル
  - Pythonがインストールされていれば動作可能

## インストール

CentOS 7にインストールする

### yumでインストール

```shell
sudo yum install epel-release
sudo yum install ansible
```

## フォルダ構成

以下の２つに大別される。

1. inventory
   - サーバに接続するための設定ファイル
2. playbook
   - 実際の設定ファイル

本プロジェクトは、  
ローカルですべて作業を実施する。

したがって、 `inventory` ファイルは使用しない。

### Playbookのフォルダ構成

#### site.yml

WebサーバやDBサーバなど用途が分かれていて、  
読み込むPlaybookリストが異なる場合、 `site.yml` 内で設定する。

#### server.yml

読み込むrolesリストを指定する。  
共通項目の`common` のほか、 `webservers` や `dbservers` など  
サーバ毎に役割が異なる場合は、サーバ名にすることが多い。

本プロジェクトは、  
１つしかサーバを用いないため、役割名を具体的に指定している。

### rolesフォルダ

5つのフォルダで構成される。

- `roles/*/tasks/main.yml`があればそこに書かれているtaskが自動でinclude
- `roles/*/handlers/main.yml` があればそこに書かれているhandlersが自動でinclude
- `roles/*/vars/main.yml`があればそこに書かれているvarsが自動でinclude
- copy taskは、`roles/*/files/`以下のファイルをパス指定なしで参照できる
- template taskは、`roles/*/templates`以下のファイルをパス指定なしで参照できる

#### roles/*/tasks

メインの処理を記述する。

#### roles/*/handlers

- 主に、ミドルウェアなどの実行の処理を記述する際に使用する。  
- tasksの設定の中で`notify`で指定した動作を受けることができる。
- handlerは`notify`の直後ではなく、全task完了後となる。

#### roles/*/vars

- role毎に設定する変数を定義するファイルを置く。

#### roles/*/files

- ファイル関連モジュール（copy）で`src`として使うファイルを置く。

#### roles/*/templates

- templateモジュールで使用するテンプレートファイルを置く。 
- 繰り返しや条件分岐などを記述することができる。
- `Jinja2`というテンプレートエンジンが使われている。