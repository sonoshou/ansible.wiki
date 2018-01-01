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




# Ansibleの記述方法



## whenによる実行操作

冪等性を担保するための `when` の使い方について。

### 0. 定数の記述

`vars/main.yml`に記述する。

```yaml
# vars/main.yml

ruby_version: 2.4.0
```



### 1. shellなどの実行結果をregisterで記録

例

```Yaml
- name: rbenvのパスが通っているかを確認
  shell: cd; bash -lc "rbenv versions"
  register: rbenv_installed
  ignore_errors: yes
```

`register`で実行結果を保存。この場合変数名は`rbenv_installed`。

`ignore_errors`を`yes`にすることで、  
`rbenv`のコマンドがなかった場合にも次に遷移できる。

### 2-1. 特定文字列が入っていなければ処理を実行。

コマンド実行結果に特定文字列が入っていなければ処理する。  
→入っている場合はスキップする。

```yaml
when: "'評価したい文字列' not in command1_result.stdout"
when: 変数名 not in command1_result.stdout
when: command1_result.stdout.find('評価したい文字列') == -1
```

以上のどれでも良い。

### 2-2. 特定文字列が入っていなければ処理を実行しない。 

コマンド実行結果に特定文字列が入っていなければ処理する。  
→入っている場合はスキップする。

```yaml
failed_when: "'評価したい文字列' not in command1_result.stdout"
failed_when: 変数名 not in command1_result.stdout
failed_when: command1_result.stdout.find('評価したい文字列') == -1
```

以上のどれでも良い。

### 2-3. rbenvの例

全体の例は以下。

```yaml
- name: rbenvのパスが通っているかを確認
  shell: cd; bash -lc "rbenv versions"
  register: rbenv_installed
  ignore_errors: yes

- name: .bash_profileにパスを追加
  lineinfile: >
    dest="~/.bash_profile"
    line='export PATH=$HOME/.rbenv/bin:$PATH'
  when: ruby_version not in rbenv_installed.stdout

- name: .bash_prifileにrbenv initを追加
  lineinfile: >
    dest="~/.bash_profile"
    line='eval "$(rbenv init -)"'
  when: ruby_version not in rbenv_installed.stdout
```

`ruby_version`は`vars/main.yml`で記述済。



## yumによるインストール

### 単数のパッケージをインストール

１つだけの場合は以下のように記述する。

```yaml
- name: rubyのbuildに関係するミドルウェアをインストール
  yum: name=git state=present
  become_user: root
```

`state`には以下の３種類のいずれかを指定する。

present：インストールされていること。
latest：最新に更新する。
absent：インストールされていない。

新規インストールをするために、  
`become_user`で`root`を指定する。



### 複数のパッケージをインストール

`with_items`を使って以下のように記述する。

```yaml
- name: rubyのbuildに関係するミドルウェアをインストール
  yum: name="{{ item }}" state=present
  with_items:
    - gcc
    - openssl-devel
    - libyaml-devel
    - readline-devel
    - zlib-devel
    - git
  become_user: root
  tags:
    - yum
```



## Tagについて

タグは指定したrolesだけ実行するときに使う。

### タグのつけ方

```yaml
- name: rubyのbuildに関係するミドルウェアをインストール
  yum: name=git state=present
  become_user: root
  tags:
    - yum
```

### タグをつけたroleを実行

```shell
sudo ansible-playbook site.yml --tags "yum"
```



## debugのについて

実行中にプリントする場合は`debug`を使う。

停止せずに変数や式をデバッグするときに使う。

```yaml
- name: Nginxインストール
  yum: name=nginx state=present
  tags:
    - yum
- name: Nginx起動
  service: name=nginx state=started enabled=yes
- name: Nginxの起動確認
  shell: ps aux | grep nginx
  register: ps_result
  changed_when: false
- debug: var=ps_result.stdout_lines
  when: ps_result | success
```



### changed_when

`command`は強力だが、サーバの状態を変更する可能性があるため、`changed`を返す。

しかし、冪等性を確認するために使用する場合は、`changed_when: False`を指定することで、必ず`ok`を返却するようにできる。

### failed_when

結果コードに関係なく成功にするときに使用する。

### stdout_lines

`stdout_lines`をつけることで、結果を整形して出力してくれる。



## gitモジュール

`git clone https://github.com/sstephenson/rbenv.git ~/.rbenv`

以上は以下とほぼ同義である。（パラメータによって多少異なる。）

```Yams
- name: git clone rbenv.git ~/.rbenv
  git:
    repo: 'https://github.com/sstephenson/rbenv.git'
    dest: ~/.rbenv
    version: master
    update: yes
```