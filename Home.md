# はじめに
本テキストは遠隔患者モニタリングシステム (https://github.com/codeforjapan/remote-patient-monitoring-api) のインストールの作業ログとなります。
INSTALL.mdの代わりとしてどなたかのお役に立てば幸いです。

## このメモでやっていること

* ServerLessアプリケーションのデプロイ用環境の構築
* ServerLessアプリケーション(遠隔患者モニタリングシステムのAPIサーバ)のAWSへのデプロイ
* APIサーバの動作確認

## このメモで(まだ)やっていないこと

* 遠隔患者モニタリングシステムのダッシュボードのデプロイ
* 遠隔患者モニタリングシステムのダッシュボードのクライアントの実行

***

* リポジトリ
https://github.com/codeforjapan/remote-patient-monitoring-api
このメモはcommit　ID [8df0369](https://github.com/codeforjapan/remote-patient-monitoring-api/commit/8df03696d04982bc620dedcc4881a2f62269270c) を使用して書かれた。

* 参考ドキュメント
https://github.com/codeforjapan/remote-patient-monitoring-api/blob/develop/docs/DEVELOPMENT.md

# AWSアクセスキー発行
TBD

# 環境構築
（以下、DEVELOPMENT.md に従ってデプロイ環境を構築していく）

https://github.com/codeforjapan/remote-patient-monitoring-api/blob/develop/docs/DEVELOPMENT.md

OS環境としてUbuntu 20.04.1 LTSを用意。

`20.04.1 LTS (GNU/Linux 5.4.0-72-generic x86_64)`

Dependencyとして以下4つのソフトウェアが挙げられているので順次インストールしていく。
* jq
* node version 12.x
* Serverless
* sed (Ubuntuではプリインストール)

AWSへのデプロイ作業のために以下のソフトウェアのインストールも必要になる。
* aws-cli
* npm-run-all (デプロイに必要)
* typescript (デプロイに必要)

## jqのインストール
(JSONデータ加工)

`$ sudo apt-get install jq`
```
user1@ubuntu:~$ sudo apt-get install jq
[sudo] password for user1:
Reading package lists... Done
Building dependency tree
Reading state information... Done
The following NEW packages will be installed:
  jq
0 upgraded, 1 newly installed, 0 to remove and 3 not upgraded.
Need to get 0 B/50.2 kB of archives.
After this operation, 99.3 kB of additional disk space will be used.
Selecting previously unselected package jq.
(Reading database ... 71287 files and directories currently installed.)
Preparing to unpack .../jq_1.6-1ubuntu0.20.04.1_amd64.deb ...
Unpacking jq (1.6-1ubuntu0.20.04.1) ...
Setting up jq (1.6-1ubuntu0.20.04.1) ...
Processing triggers for man-db (2.9.1-1) ...
user1@ubuntu:~$
```

## node.jsのインストール
(サーバサイドjavascriptランタイム)

現時点でのLTS最新版は`14.16.1`だが、システム要件に従い`12.x`をインストールする。

NodeSourceのバイナリディストリビューションを使用する。(nvmを使用してもよい)
https://github.com/nodesource/distributions/blob/master/README.md

### NodeSource 12.xリポジトリの有効化
`$ curl -fsSL https://deb.nodesource.com/setup_12.x | sudo bash -`

```
user1@ubuntu:~$ curl -fsSL https://deb.nodesource.com/setup_12.x | sudo bash -
[sudo] password for user1:

## Installing the NodeSource Node.js 12.x repo...


## Populating apt-get cache...

+ apt-get update
Hit:1 http://ca.archive.ubuntu.com/ubuntu focal InRelease
Get:2 http://ca.archive.ubuntu.com/ubuntu focal-updates InRelease [114 kB]
Get:3 http://ca.archive.ubuntu.com/ubuntu focal-backports InRelease [101 kB]
Get:4 http://ca.archive.ubuntu.com/ubuntu focal-security InRelease [109 kB]
Get:5 http://ca.archive.ubuntu.com/ubuntu focal-updates/main amd64 Packages [955 kB]
Get:6 http://ca.archive.ubuntu.com/ubuntu focal-updates/universe amd64 Packages [768 kB]
Fetched 2,046 kB in 1s (1,419 kB/s)
Reading package lists... Done

## Confirming "focal" is supported...

+ curl -sLf -o /dev/null 'https://deb.nodesource.com/node_12.x/dists/focal/Release'

## Adding the NodeSource signing key to your keyring...

+ curl -s https://deb.nodesource.com/gpgkey/nodesource.gpg.key | gpg --dearmor | tee /usr/share/keyrings/nodesource.gpg >/dev/null

## Creating apt sources list file for the NodeSource Node.js 12.x repo...

+ echo 'deb [signed-by=/usr/share/keyrings/nodesource.gpg] https://deb.nodesource.com/node_12.x focal main' > /etc/apt/sources.list.d/nodesource.list
+ echo 'deb-src [signed-by=/usr/share/keyrings/nodesource.gpg] https://deb.nodesource.com/node_12.x focal main' >> /etc/apt/sources.list.d/nodesource.list

## Running `apt-get update` for you...

+ apt-get update
Hit:1 http://ca.archive.ubuntu.com/ubuntu focal InRelease
Hit:2 http://ca.archive.ubuntu.com/ubuntu focal-updates InRelease
Get:3 http://ca.archive.ubuntu.com/ubuntu focal-backports InRelease [101 kB]
Get:4 http://ca.archive.ubuntu.com/ubuntu focal-security InRelease [109 kB]
Get:5 https://deb.nodesource.com/node_12.x focal InRelease [4,583 B]
Get:6 https://deb.nodesource.com/node_12.x focal/main amd64 Packages [766 B]
Fetched 215 kB in 1s (279 kB/s)
Reading package lists... Done

## Run `sudo apt-get install -y nodejs` to install Node.js 12.x and npm
## You may also need development tools to build native addons:
     sudo apt-get install gcc g++ make
## To install the Yarn package manager, run:
     curl -sL https://dl.yarnpkg.com/debian/pubkey.gpg | gpg --dearmor | sudo tee /usr/share/keyrings/yarnkey.gpg >/dev/null
     echo "deb [signed-by=/usr/share/keyrings/yarnkey.gpg] https://dl.yarnpkg.com/debian stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
     sudo apt-get update && sudo apt-get install yarn


user1@ubuntu:~$
```

### nodejsのインストール
`$ sudo apt-get install -y nodejs`

```
user1@ubuntu:~$ sudo apt-get install -y nodejs
Reading package lists... Done
Building dependency tree
Reading state information... Done
The following NEW packages will be installed:
  nodejs
0 upgraded, 1 newly installed, 0 to remove and 3 not upgraded.
Need to get 18.1 MB of archives.
After this operation, 93.6 MB of additional disk space will be used.
Get:1 https://deb.nodesource.com/node_12.x focal/main amd64 nodejs amd64 12.22.1-deb-1nodesource1 [18.1 MB]
Fetched 18.1 MB in 2s (12.0 MB/s)
Selecting previously unselected package nodejs.
(Reading database ... 71294 files and directories currently installed.)
Preparing to unpack .../nodejs_12.22.1-deb-1nodesource1_amd64.deb ...
Unpacking nodejs (12.22.1-deb-1nodesource1) ...
Setting up nodejs (12.22.1-deb-1nodesource1) ...
Processing triggers for man-db (2.9.1-1) ...
user1@ubuntu:~$
```

## Serverlessフレームワークのインストール

### スタンドアロンバイナリとしてインストール
`$ curl -o- -L https://slss.io/install | sudo bash`

```
user1@ubuntu:~$ curl -o- -L https://slss.io/install | sudo bash
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   178  100   178    0     0    936      0 --:--:-- --:--:-- --:--:--   936
  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
100  3897  100  3897    0     0   2135      0  0:00:01  0:00:01 --:--:--  3672

 Installing Serverless!

 Downloading binary for version 2.40.0...
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   626  100   626    0     0   2086      0 --:--:-- --:--:-- --:--:--  2086
100  154M  100  154M    0     0  12.9M      0  0:00:11  0:00:11 --:--:-- 15.0M

 Added the following to /root/.bashrc:

# Added by serverless binary installer
export PATH="$HOME/.serverless/bin:$PATH"

 Added the following to /root/.profile:

# Added by serverless binary installer
export PATH="$HOME/.serverless/bin:$PATH"

   lqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqk
   x                                                                                     x
   x   Serverless Framework successfully installed!                                      x
   x                                                                                     x
   x   To start your first project, please open another terminal and run 都erverless・   x
   x                                                                                     x
   x   You can uninstall at anytime by running 都erverless uninstall・                   x
   x                                                                                     x
   mqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqj

user1@ubuntu:~$
```

### 参考：npmを使用した場合エラーが出る
※ npmを使用してインストールするといくつかエラーを吐く。nodeのメジャーバージョンが古いため？

`$ npm install -g serverless`

```
user1@ubuntu:~$ sudo npm install -g serverless
npm WARN deprecated request-promise-native@1.0.9: request-promise-native has been deprecated because it extends the now deprecated request package, see https://github.com/request/request/issues/3142
npm WARN deprecated request@2.88.2: request has been deprecated, see https://github.com/request/request/issues/3142
npm WARN deprecated har-validator@5.1.5: this library is no longer supported
/usr/bin/serverless -> /usr/lib/node_modules/serverless/bin/serverless.js
/usr/bin/sls -> /usr/lib/node_modules/serverless/bin/serverless.js

> snappy@6.3.5 install /usr/lib/node_modules/serverless/node_modules/snappy
> prebuild-install || node-gyp rebuild

prebuild-install WARN install EACCES: permission denied, access '/root/.npm'
gyp WARN EACCES current user ("nobody") does not have permission to access the dev dir "/root/.cache/node-gyp/12.22.1"
gyp WARN EACCES attempting to reinstall using temporary dev dir "/usr/lib/node_modules/serverless/node_modules/snappy/.node-gyp"
gyp WARN install got an error, rolling back install
gyp WARN install got an error, rolling back install
gyp ERR! configure error
gyp ERR! stack Error: EACCES: permission denied, mkdir '/usr/lib/node_modules/serverless/node_modules/snappy/.node-gyp'
gyp ERR! System Linux 5.4.0-72-generic
gyp ERR! command "/usr/bin/node" "/usr/lib/node_modules/npm/node_modules/node-gyp/bin/node-gyp.js" "rebuild"
gyp ERR! cwd /usr/lib/node_modules/serverless/node_modules/snappy
gyp ERR! node -v v12.22.1
gyp ERR! node-gyp -v v5.1.0
gyp ERR! not ok

> protobufjs@6.11.2 postinstall /usr/lib/node_modules/serverless/node_modules/protobufjs
> node scripts/postinstall


> aws-sdk@2.902.0 postinstall /usr/lib/node_modules/serverless/node_modules/aws-sdk
> node scripts/check-node-version.js


> serverless@2.40.0 postinstall /usr/lib/node_modules/serverless
> node ./scripts/postinstall.js


   lqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqk
   x                                                   x
   x   Serverless Framework successfully installed!    x
   x                                                   x
   x   To start your first project run 'serverless'.   x
   x                                                   x
   mqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqj

npm WARN optional SKIPPING OPTIONAL DEPENDENCY: fsevents@~2.3.1 (node_modules/serverless/node_modules/chokidar/node_modules/fsevents):
npm WARN notsup SKIPPING OPTIONAL DEPENDENCY: Unsupported platform for fsevents@2.3.2: wanted {"os":"darwin","arch":"any"} (current: {"os":"linux","arch":"x64"})
npm WARN optional SKIPPING OPTIONAL DEPENDENCY: snappy@6.3.5 (node_modules/serverless/node_modules/snappy):
npm WARN optional SKIPPING OPTIONAL DEPENDENCY: snappy@6.3.5 install: `prebuild-install || node-gyp rebuild`
npm WARN optional SKIPPING OPTIONAL DEPENDENCY: Exit status 1

+ serverless@2.40.0
added 602 packages from 422 contributors in 45.596s
user1@ubuntu:~$
```

## aws-cliのインストール

https://docs.aws.amazon.com/ja_jp/cli/latest/userguide/install-cliv2.html
インストールファイルがzip形式で提供されているため、まずunzipをインストールしておく。

### unzipのインストール
`$ sudo apt-get install unzip`

```
user1@ubuntu:~$ sudo apt-get install unzip
Reading package lists... Done
Building dependency tree
Reading state information... Done
Suggested packages:
  zip
The following NEW packages will be installed:
  unzip
0 upgraded, 1 newly installed, 0 to remove and 3 not upgraded.
Need to get 169 kB of archives.
After this operation, 593 kB of additional disk space will be used.
Get:1 http://ca.archive.ubuntu.com/ubuntu focal/main amd64 unzip amd64 6.0-25ubuntu1 [169 kB]
Fetched 169 kB in 0s (512 kB/s)
Selecting previously unselected package unzip.
(Reading database ... 76179 files and directories currently installed.)
Preparing to unpack .../unzip_6.0-25ubuntu1_amd64.deb ...
Unpacking unzip (6.0-25ubuntu1) ...
Setting up unzip (6.0-25ubuntu1) ...
Processing triggers for mime-support (3.64ubuntu1) ...
Processing triggers for man-db (2.9.1-1) ...
user1@ubuntu:~$
```

### AWS CLIのインストール

`$ curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"`

`$ unzip awscliv2.zip`

`$ sudo ./aws/install`

```
user1@ubuntu:~$ curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 41.4M  100 41.4M    0     0  10.4M      0  0:00:03  0:00:03 --:--:-- 10.4M
user1@ubuntu:~$ ls
awscliv2.zip  node_modules  package-lock.json
user1@ubuntu:~$
```

```
user1@ubuntu:~$ unzip awscliv2.zip
Archive:  awscliv2.zip
   creating: aws/
   creating: aws/dist/
  inflating: aws/THIRD_PARTY_LICENSES
  inflating: aws/install
    <中略>
  inflating: aws/dist/botocore/data/resourcegroupstaggingapi/2017-01-26/service-2.json
  inflating: aws/dist/botocore/data/resourcegroupstaggingapi/2017-01-26/paginators-1.json
user1@ubuntu:~$
```

```
user1@ubuntu:~$ sudo ./aws/install
You can now run: /usr/local/bin/aws --version
user1@ubuntu:~$
user1@ubuntu:~$ /usr/local/bin/aws --version
aws-cli/2.2.3 Python/3.8.8 Linux/5.4.0-72-generic exe/x86_64.ubuntu.20 prompt/off
user1@ubuntu:~$
```

### AWS CLIのプロファイル設定

AWS CLIのプロファイルを設定する。
`$ aws configure --profile your-profile-name`

シェル環境変数に使用するプロファイル名を設定する。
`$ export AWS_PROFILE="your-profile-name"`
※ ログアウトや機器再起動でこのシェル環境変数は消滅するので、必要な場合は$HOME/.bashrcなどに追加しておく。

```
user1@ubuntu:~$ aws configure --profile my_profile
AWS Access Key ID [None]: XXXXXXXXXXX (キーIDを入力)
AWS Secret Access Key [None]: XXXXXXXXXXXXXXXXXXXXXX (アクセスキーを入力)
Default region name [None]:
Default output format [None]:
user1@ubuntu:~$
user1@ubuntu:~$ export AWS_PROFILE="my_profile"
user1@ubuntu:~$
```
※ Default region nameに何も指定しなければ、以降の手順では自動的に `ap-northeast-1` が選択される

## npm-run-allのインストール

serverlessのデプロイ中で`npm-run-all`が使用されているためインストールが必要。

`$ sudo npm install -g npm-run-all`

```
user1@ubuntu:~$ sudo npm install -g npm-run-all
/usr/bin/run-p -> /usr/lib/node_modules/npm-run-all/bin/run-p/index.js
/usr/bin/run-s -> /usr/lib/node_modules/npm-run-all/bin/run-s/index.js
/usr/bin/npm-run-all -> /usr/lib/node_modules/npm-run-all/bin/npm-run-all/index.js
+ npm-run-all@4.1.5
added 69 packages from 40 contributors in 3.239s
user1@ubuntu:~$
```
(メモ:グローバルではなくローカルインストールの方が良さそう）

## typescriptのインストール

serverlessのデプロイ中で`tsc`が使用されているためインストールが必要。

`$ sudo npm install -g typescript`

```
user1@ubuntu:~$ sudo npm install -g typescript
/usr/bin/tsc -> /usr/lib/node_modules/typescript/bin/tsc
/usr/bin/tsserver -> /usr/lib/node_modules/typescript/bin/tsserver
+ typescript@4.2.4
added 1 package from 1 contributor in 2.109s
user1@ubuntu:~$
```
(メモ:グローバルではなくローカルインストールの方が良さそう）


# remote-patient-monitoring-apiのデプロイ

## gitリポジトリのダウンロード

遠隔患者モニタリングシステム (https://github.com/codeforjapan/remote-patient-monitoring-api) をServerLessサービスとしてダウンロード

`serverless install -u https://github.com/your-url-to-the-serverless-service`

```
user1@ubuntu:~$ serverless install -u https://github.com/codeforjapan/remote-patient-monitoring-api.git
Serverless: Running "serverless" installed locally (in service node_modules)
Serverless: Downloading and installing "remote-patient-monitoring-api"...
Serverless: Successfully installed "remote-patient-monitoring-api"
user1@ubuntu:~$
```

実行ディレクトリ直下に remote-patient-monitoring-api/ というディレクトリツリーができる。

```
user1@ubuntu:~$ tree --charset=o -L 1 remote-patient-monitoring-api/
remote-patient-monitoring-api/
|-- config
|-- docs
|-- jest.config.js
|-- -jest-dynamodb-config.js
|-- LICENSE
|-- migrations
|-- package.json
|-- package-lock.json
|-- README.md
|-- serverless-dynamodb.yml
|-- serverless-lambda.yml
|-- serverless.yml
|-- src
|-- swagger.ts.old
|-- templates
|-- test
|-- tsconfig.eslint.json
|-- tsconfig-jest.json
|-- tsconfig.json
|-- tsconfig-swagger.json
|-- util
|-- webpack.config.js
`-- webpack-lambda.config.js

7 directories, 16 files
user1@ubuntu:~$
```

## ServerLessサービスの環境設定

### `config` ディレクトリ配下のファイルを修正

```
user1@ubuntu:~$ tree --charset=o -L 1 remote-patient-monitoring-api/config/
remote-patient-monitoring-api/config/
|-- configtype.d.ts
|-- dev.json
`-- stg.json.sample

0 directories, 3 files
user1@ubuntu:~$
```

#### プロダクション環境の設定ファイル作成 prd.json

ステージング環境用のサンプルファイル `stg.json.sample` を `prd.json` としてコピー。
`user1@ubuntu:~/remote-patient-monitoring-api/config$ cp stg.json.sample prd.json`

本番環境の設定ファイル `config/prd.json` のパラメータを編集。

`prd.json`
```
{
  "AuthAdminUserPoolDomain": "rpm-admin",                        # rpmの部分を変更する。AWSリージョン内で一意な名前である必要がある。
  "AuthNurseUserPoolDomain": "rpm-nurse",                        # rpmの部分を変更する。AWSリージョン内で一意な名前である必要がある。
  "AuthPatientUserPoolDomain": "rpm-patient",                    # rpmの部分を変更する。AWSリージョン内で一意な名前である必要がある。
  "OauthCallbackURL": "https://stg.remotepatientmonitoring.jp",  # FQDNの部分を公開URLのFQDNに変更する。（OAUTHを使わなければ不要？）
  "OauthSignoutURL": "https://stg.remotepatientmonitoring.jp",   # FQDNの部分を公開URLのFQDNに変更する。（OAUTHを使わなければ不要？）
  "Bucket": "remote-patient-monitoring",                         # remote-patient-monitoring-stgの部分を変更する。AWS上で一意な名前である必要がある。
  "DebugMode": "on",
  "DBPrefix": "STGRPM-",                                         # STGRPMの部分を変更する。
  "AdminUserEmail": "example@example.com",                       # 管理者のメールアドレスに変更する。
  "AdminUserName": "admin",
  "SMS_ENDPOINT":"https://sms-host-setting",                     # 要確認。認証用SMSゲートウェイの設定?
  "SMS_SECURITYKEY": "your_securitykey",                         # 要確認。認証用SMSゲートウェイの設定?
  "SMS_ACCESSKEY": "your_access_key",                            # 要確認。認証用SMSゲートウェイの設定?
  "LOGINURL": "https://client.rms.stopcovid19.jp//login/"        # 要確認。患者のログイン用公開URLの設定?
}
```

#### 開発環境の設定ファイル編集 dev.json

開発環境の設定ファイル `config/dev.json` のパラメータを編集。

`dev.json`
```
{
  "AuthAdminUserPoolDomain": "dev-icecake-rpm-admin",
  "AuthNurseUserPoolDomain": "dev-icecake-rpm-nurse",
  "AuthPatientUserPoolDomain": "dev-icecake-patient",
  "OauthCallbackURL": "https://dev.icecake-remotepatientmonitoring.jp",
  "OauthSignoutURL": "https://dev.icecake-remotepatientmonitoring.jp",
  "Bucket": "icecake-remote-patient-monitoring-dev",
  "DebugMode": "on",
  "DBPrefix": "ICECAKERPM-",
  "AdminUserEmail": "icecake0141@users.noreply.github.com",
  "AdminUserName": "admin",
  "SMS_ENDPOINT":"https://sms-host-setting",
  "SMS_SECURITYKEY": "your_securitykey",
  "SMS_ACCESSKEY": "your_access_key",
  "LOGINURL": "https://client.dev.icecake-remotepatientmonitoring.jp/login/"
}
```

#### ステージング環境の設定ファイル編集 stg.json

テスト環境の設定ファイル `config/stg.json` のパラメータを編集。

`stg.json`
```
{
  "AuthAdminUserPoolDomain": "stg-icecake-rpm-admin",
  "AuthNurseUserPoolDomain": "stg-icecake-rpm-nurse",
  "AuthPatientUserPoolDomain": "stg-icecake-patient",
  "OauthCallbackURL": "https://stg.icecake-remotepatientmonitoring.jp",
  "OauthSignoutURL": "https://stg.icecake-remotepatientmonitoring.jp",
  "Bucket": "icecake-remote-patient-monitoring-stg",
  "DebugMode": "on",
  "DBPrefix": "ICECAKERPM-",
  "AdminUserEmail": "icecake0141@users.noreply.github.com",
  "AdminUserName": "admin",
  "SMS_ENDPOINT":"https://sms-host-setting",
  "SMS_SECURITYKEY": "your_securitykey",
  "SMS_ACCESSKEY": "your_access_key",
  "LOGINURL": "https://client.stg.icecake-remotepatientmonitoring.jp/login/"
}
```


# アプリケーションのデプロイ

## ServerLessアプリケーションのデプロイ

`$ npm run deploy`

※ 初回のデプロイには5分ぐらいかかる

```
user1@ubuntu:~/remote-patient-monitoring-api/config$ npm run deploy
Serverless: Packaging service...
Serverless: Uploading CloudFormation file to S3...
Serverless: Uploading artifacts...
Serverless: Validating template...
Serverless: Updating Stack...
Serverless: Checking Stack update progress...
CloudFormation - UPDATE_IN_PROGRESS - AWS::CloudFormation::Stack - remote-patient-monitoring-dynamoDb-dev
CloudFormation - UPDATE_IN_PROGRESS - AWS::IAM::Role - RPMPutCenterRole
CloudFormation - UPDATE_IN_PROGRESS - AWS::IAM::Role - RPMPatientTableRole
CloudFormation - UPDATE_IN_PROGRESS - AWS::IAM::Role - RPMGetCentersRole
CloudFormation - UPDATE_IN_PROGRESS - AWS::IAM::Role - RPMGetCenterRole
CloudFormation - UPDATE_IN_PROGRESS - AWS::IAM::Role - RPMPostCenterRole
CloudFormation - UPDATE_IN_PROGRESS - AWS::IAM::Role - RPMPostAdminLoginRole
CloudFormation - UPDATE_IN_PROGRESS - AWS::IAM::Role - RPMNurseTableRole
CloudFormation - UPDATE_IN_PROGRESS - AWS::DynamoDB::Table - RemotePatientMonitoringNurseTable
CloudFormation - UPDATE_IN_PROGRESS - AWS::DynamoDB::Table - RemotePatientMonitoringTempLoginTable
CloudFormation - UPDATE_IN_PROGRESS - AWS::DynamoDB::Table - RemotePatientMonitoringPatientTable
CloudFormation - UPDATE_IN_PROGRESS - AWS::DynamoDB::Table - RemotePatientMonitoringCenterTable
CloudFormation - UPDATE_IN_PROGRESS - AWS::DynamoDB::Table - RemotePatientMonitoringNurseTable
CloudFormation - UPDATE_IN_PROGRESS - AWS::DynamoDB::Table - RemotePatientMonitoringPatientTable
CloudFormation - UPDATE_IN_PROGRESS - AWS::DynamoDB::Table - RemotePatientMonitoringTempLoginTable
CloudFormation - UPDATE_IN_PROGRESS - AWS::DynamoDB::Table - RemotePatientMonitoringCenterTable
CloudFormation - UPDATE_COMPLETE - AWS::IAM::Role - RPMGetCentersRole
CloudFormation - UPDATE_COMPLETE - AWS::IAM::Role - RPMPostCenterRole
CloudFormation - UPDATE_COMPLETE - AWS::IAM::Role - RPMNurseTableRole
CloudFormation - UPDATE_COMPLETE - AWS::IAM::Role - RPMPutCenterRole
CloudFormation - UPDATE_COMPLETE - AWS::IAM::Role - RPMGetCenterRole
CloudFormation - UPDATE_COMPLETE - AWS::IAM::Role - RPMPostAdminLoginRole
CloudFormation - UPDATE_COMPLETE - AWS::IAM::Role - RPMPatientTableRole
CloudFormation - UPDATE_COMPLETE - AWS::DynamoDB::Table - RemotePatientMonitoringNurseTable
CloudFormation - UPDATE_COMPLETE - AWS::DynamoDB::Table - RemotePatientMonitoringPatientTable
CloudFormation - UPDATE_COMPLETE - AWS::DynamoDB::Table - RemotePatientMonitoringTempLoginTable
CloudFormation - UPDATE_COMPLETE - AWS::DynamoDB::Table - RemotePatientMonitoringCenterTable
CloudFormation - UPDATE_COMPLETE_CLEANUP_IN_PROGRESS - AWS::CloudFormation::Stack - remote-patient-monitoring-dynamoDb-dev
CloudFormation - DELETE_IN_PROGRESS - AWS::DynamoDB::Table - RemotePatientMonitoringPatientTable
CloudFormation - DELETE_IN_PROGRESS - AWS::DynamoDB::Table - RemotePatientMonitoringTempLoginTable
CloudFormation - DELETE_IN_PROGRESS - AWS::DynamoDB::Table - RemotePatientMonitoringNurseTable
CloudFormation - DELETE_IN_PROGRESS - AWS::DynamoDB::Table - RemotePatientMonitoringCenterTable
CloudFormation - DELETE_COMPLETE - AWS::DynamoDB::Table - RemotePatientMonitoringPatientTable
CloudFormation - DELETE_COMPLETE - AWS::DynamoDB::Table - RemotePatientMonitoringCenterTable
CloudFormation - DELETE_COMPLETE - AWS::DynamoDB::Table - RemotePatientMonitoringNurseTable
CloudFormation - DELETE_COMPLETE - AWS::DynamoDB::Table - RemotePatientMonitoringTempLoginTable
CloudFormation - UPDATE_COMPLETE - AWS::CloudFormation::Stack - remote-patient-monitoring-dynamoDb-dev
Serverless: Stack update finished...
Service Information
service: remote-patient-monitoring-dynamoDb
stage: dev
region: ap-northeast-1
stack: remote-patient-monitoring-dynamoDb-dev
resources: 13
api keys:
  None
endpoints:
  None
functions:
  None
layers:
  None

Stack Outputs
ServerlessDeploymentBucketName: remote-patient-monitorin-serverlessdeploymentbuck-1pczxswzrpxk7

Serverless: Compiling with Typescript...
Serverless: Using local tsconfig.json
Serverless: Typescript compiled.
Serverless: Packaging service...
Serverless: Excluding development dependencies...
Serverless: serverless-cloudformation-sub-variables: Converting AWS CloudFormation Sub variables...
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMPostAdminLoginRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMPostAdminLoginRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMPostAdminLoginRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMPostAdminLoginRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMPostAdminLoginRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMPostAdminLoginRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMGetCentersRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMGetCentersRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMGetCenterRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMGetCenterRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMPostCenterRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMPostCenterRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMPutCenterRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMPutCenterRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMNurseTableRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMNurseTableRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMNurseTableRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMNurseTableRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMNurseTableRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMNurseTableRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMNurseTableRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMNurseTableRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMPatientTableRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMPatientTableRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMPatientTableRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMPatientTableRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMPatientTableRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMPatientTableRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMPatientTableRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMPatientTableRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMPatientTableRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMPatientTableRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMPatientTableRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMPatientTableRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMPatientTableRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMPatientTableRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMPatientTableRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMPatientTableRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMPatientTableRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMPatientTableRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMPatientTableRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMPatientTableRole-dev"}'
Serverless: Uploading CloudFormation file to S3...
Serverless: Uploading artifacts...
Serverless: Uploading service remote-patient-monitoring.zip file to S3 (4.32 MB)...
Serverless: Validating template...
Serverless: Updating Stack...
Serverless: Checking Stack update progress...
CloudFormation - UPDATE_IN_PROGRESS - AWS::CloudFormation::Stack - remote-patient-monitoring-dev
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - PostAcceptPolicyLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - PostSendLoginURLPolicyLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - GetCentersLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - GetPatientLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - GetNurseLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - PostStatusLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - PutNurseLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - GetPatientsLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - GetCenterLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - PostPatientLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - PostNurseLoginLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - PostPatientLoginLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - PostAdminLoginLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - PutPatientLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - PostNurseLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - DeleteStatusLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - GetStatusesLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - PostInitializePatientLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - GetNursesLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - PutCenterLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - PostCenterLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - PostAcceptPolicyLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - GetNurseLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - PostSendLoginURLPolicyLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - GetPatientLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - GetNursesLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - PutPatientLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - GetPatientsLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - PostStatusLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - DeleteStatusLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - GetCenterLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - GetStatusesLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - PostNurseLoginLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - PostPatientLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - GetCentersLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - PutNurseLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - PostInitializePatientLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - PostCenterLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - PostPatientLoginLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - PostAdminLoginLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - PutCenterLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - PostNurseLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetPatientLambdaVersion7UlIKkbSPSKR4PCiOOei9kPEbsACTkDvLmT1OXnOqRQ
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetNurseLambdaVersionEM5AvYeg3X46UHbmURosvvRbrfuVk4cIksAVxo
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostAcceptPolicyLambdaVersion1xY8VLidcUOTfQAmnpF95mDLqbo7viJo9mkqlnh6Da8
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostSendLoginURLPolicyLambdaVersionnsx3RumwbpJyo3w5m2doDFzN0aR5PfPVyguP1o8Yww
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetPatientLambdaVersion7UlIKkbSPSKR4PCiOOei9kPEbsACTkDvLmT1OXnOqRQ
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetNurseLambdaVersionEM5AvYeg3X46UHbmURosvvRbrfuVk4cIksAVxo
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetNursesLambdaVersioneGAGM6jYPvi6Z0SVELIGLobUREwmM1OOtAjzFCLXXQ
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - GetPatientLambdaVersion7UlIKkbSPSKR4PCiOOei9kPEbsACTkDvLmT1OXnOqRQ
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostSendLoginURLPolicyLambdaVersionnsx3RumwbpJyo3w5m2doDFzN0aR5PfPVyguP1o8Yww
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostAcceptPolicyLambdaVersion1xY8VLidcUOTfQAmnpF95mDLqbo7viJo9mkqlnh6Da8
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - GetNurseLambdaVersionEM5AvYeg3X46UHbmURosvvRbrfuVk4cIksAVxo
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PostSendLoginURLPolicyLambdaVersionnsx3RumwbpJyo3w5m2doDFzN0aR5PfPVyguP1o8Yww
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PutNurseLambdaVersionoyp5tfFRhgmdeLhfnzxePZWspCw4y19ppdN6qf9IgM
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PutPatientLambdaVersionngDX6QczyedNVfucxA2zvGtomSpdBuicwXRXxa1iQQU
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostNurseLoginLambdaVersion3x1Ky5bVDbSoq4lVi7OVokNZOXKedKrz7HgMNV8DFI
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PostAcceptPolicyLambdaVersion1xY8VLidcUOTfQAmnpF95mDLqbo7viJo9mkqlnh6Da8
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - DeleteStatusLambdaVersionszfvoKyUNOSSq60ZYgzjkQwOeTzHO1cyuBUuF3UXMkc
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetNursesLambdaVersioneGAGM6jYPvi6Z0SVELIGLobUREwmM1OOtAjzFCLXXQ
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostStatusLambdaVersionNTtQisjTPNl1ubxSLCntSkhRWgcsAiHC8HiteXkdCUE
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostPatientLambdaVersion6Yy2JxsHkGKZMERtI2EQkozCcVRfJPAynNhWHCNU
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetStatusesLambdaVersionZpf0LME1WgK8JdaovniSDXr53BPU3TNdND8E3L5odA
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetPatientsLambdaVersionGjygCmspO1PcQ12OXyQCPWI3wLtsP2vIjUavOG5a1E
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetCenterLambdaVersionm1kFQgM7Fhc7nbmbq6ED26sCJdSuZ3XFTGi5x6RcPc
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostCenterLambdaVersion8yRB8WrKcjZeizRWiReS3IkusX0CwIvwJ9KtI3N8KbM
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - GetNursesLambdaVersioneGAGM6jYPvi6Z0SVELIGLobUREwmM1OOtAjzFCLXXQ
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostAdminLoginLambdaVersion0Dbavm0iVW5z7Ty413TaeKcesxzXXm5fYOvvGylWhA
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostInitializePatientLambdaVersionEZjzaAgPGDdKImDBrgOEjoMpzfVS3Zap7cQ5GXNa44U
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostPatientLoginLambdaVersion9R7WDmYOSmBGIxkvgUdAoQIiZxEKOO4UCyzMx9WiNIk
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PutNurseLambdaVersionoyp5tfFRhgmdeLhfnzxePZWspCw4y19ppdN6qf9IgM
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PutPatientLambdaVersionngDX6QczyedNVfucxA2zvGtomSpdBuicwXRXxa1iQQU
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PutCenterLambdaVersionbVdjs4UHH2jKVVNLu20XmWH52le8t5IRI2rEJv56g
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetCentersLambdaVersionv4hDxApMOJ6DztAPnoxq7s5itsW1Kj1jrdqgqe7oxLM
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostNurseLambdaVersionRAwc0sQgWxMmlxlcxNDRxfabuRnJz3DbTAhB1DniQA
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - DeleteStatusLambdaVersionszfvoKyUNOSSq60ZYgzjkQwOeTzHO1cyuBUuF3UXMkc
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostNurseLoginLambdaVersion3x1Ky5bVDbSoq4lVi7OVokNZOXKedKrz7HgMNV8DFI
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PutPatientLambdaVersionngDX6QczyedNVfucxA2zvGtomSpdBuicwXRXxa1iQQU
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostStatusLambdaVersionNTtQisjTPNl1ubxSLCntSkhRWgcsAiHC8HiteXkdCUE
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetStatusesLambdaVersionZpf0LME1WgK8JdaovniSDXr53BPU3TNdND8E3L5odA
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PutNurseLambdaVersionoyp5tfFRhgmdeLhfnzxePZWspCw4y19ppdN6qf9IgM
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetPatientsLambdaVersionGjygCmspO1PcQ12OXyQCPWI3wLtsP2vIjUavOG5a1E
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostCenterLambdaVersion8yRB8WrKcjZeizRWiReS3IkusX0CwIvwJ9KtI3N8KbM
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostPatientLambdaVersion6Yy2JxsHkGKZMERtI2EQkozCcVRfJPAynNhWHCNU
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetCenterLambdaVersionm1kFQgM7Fhc7nbmbq6ED26sCJdSuZ3XFTGi5x6RcPc
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - DeleteStatusLambdaVersionszfvoKyUNOSSq60ZYgzjkQwOeTzHO1cyuBUuF3UXMkc
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PostNurseLoginLambdaVersion3x1Ky5bVDbSoq4lVi7OVokNZOXKedKrz7HgMNV8DFI
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostInitializePatientLambdaVersionEZjzaAgPGDdKImDBrgOEjoMpzfVS3Zap7cQ5GXNa44U
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostPatientLoginLambdaVersion9R7WDmYOSmBGIxkvgUdAoQIiZxEKOO4UCyzMx9WiNIk
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PostStatusLambdaVersionNTtQisjTPNl1ubxSLCntSkhRWgcsAiHC8HiteXkdCUE
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - GetStatusesLambdaVersionZpf0LME1WgK8JdaovniSDXr53BPU3TNdND8E3L5odA
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - GetPatientsLambdaVersionGjygCmspO1PcQ12OXyQCPWI3wLtsP2vIjUavOG5a1E
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostAdminLoginLambdaVersion0Dbavm0iVW5z7Ty413TaeKcesxzXXm5fYOvvGylWhA
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PostCenterLambdaVersion8yRB8WrKcjZeizRWiReS3IkusX0CwIvwJ9KtI3N8KbM
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PutCenterLambdaVersionbVdjs4UHH2jKVVNLu20XmWH52le8t5IRI2rEJv56g
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetCentersLambdaVersionv4hDxApMOJ6DztAPnoxq7s5itsW1Kj1jrdqgqe7oxLM
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PostPatientLambdaVersion6Yy2JxsHkGKZMERtI2EQkozCcVRfJPAynNhWHCNU
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - GetCenterLambdaVersionm1kFQgM7Fhc7nbmbq6ED26sCJdSuZ3XFTGi5x6RcPc
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostNurseLambdaVersionRAwc0sQgWxMmlxlcxNDRxfabuRnJz3DbTAhB1DniQA
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PostInitializePatientLambdaVersionEZjzaAgPGDdKImDBrgOEjoMpzfVS3Zap7cQ5GXNa44U
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PostPatientLoginLambdaVersion9R7WDmYOSmBGIxkvgUdAoQIiZxEKOO4UCyzMx9WiNIk
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PostAdminLoginLambdaVersion0Dbavm0iVW5z7Ty413TaeKcesxzXXm5fYOvvGylWhA
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - GetCentersLambdaVersionv4hDxApMOJ6DztAPnoxq7s5itsW1Kj1jrdqgqe7oxLM
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PutCenterLambdaVersionbVdjs4UHH2jKVVNLu20XmWH52le8t5IRI2rEJv56g
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PostNurseLambdaVersionRAwc0sQgWxMmlxlcxNDRxfabuRnJz3DbTAhB1DniQA
CloudFormation - UPDATE_COMPLETE_CLEANUP_IN_PROGRESS - AWS::CloudFormation::Stack - remote-patient-monitoring-dev
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - PostInitializePatientLambdaVersionT4FCmdCBFRIGLUAB2J3POhd1plXC0hL0BmP5wi3k
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - GetCentersLambdaVersionTXVaRQ2VnaNdr6RYPsssBl4vFtuZNHFbxMF5CC8o
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - PostPatientLambdaVersion6TyV3X4bIOKcXvNfRcAWmg1KlLYi9qVPsz7MMZZeg9Q
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - GetNurseLambdaVersionEAfWbGVzNrKFvPk2KZky0jPTDom3Z09Vi4xlZLI
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - GetCenterLambdaVersionXdOQKnXzJV6vUt9w9hVshS4uNk9OattpmwrJ0NJA2Q
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - PostNurseLoginLambdaVersionEcielb9uS4bcJSX4zAId9OlT0UCXx517I4oAPHh8
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - PutCenterLambdaVersiongRn2TpGE04J9XPKxBpL8YgQGqcErolmOhy59Q389g
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - GetNursesLambdaVersion5qodiDAhryj5qUQjrPxrlUz3upRUsDFdiSSVx15TY
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - PutPatientLambdaVersionVy6VQ4JbfZGMDi1DDGh2bg0t8ZZD75zZ83SGlls8pc
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - PostNurseLambdaVersionqMFptQT7q86DEj2YWNTLvZ1PLop3ZVOIODA5jgRixKk
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - DeleteStatusLambdaVersionp3BX1AHtmYKznhdoFq0D5t1Izely7uJ4bpLyGIaJPz4
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - PostCenterLambdaVersionsqaEO0xpmdyAtKZeQLhr3bPBxpA6fKnCXS5KWfw8k
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - PostStatusLambdaVersionB2NQteRuUW7RCKU0EcvpnIP7MCwf5EZyx0OFM3U
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - PostPatientLoginLambdaVersionbu34APtoojiWz3edzD88ewjvBnRmICD28Lh1Uw1lE
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - PostSendLoginURLPolicyLambdaVersion9jhyzxoGdg4tdaKlBdOQnnYkuRPfq1rPtTn8AbavY
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - PutNurseLambdaVersionHSXgjdtsss0ZWR80Ml2jSqgkjCHYSAnmYuVROUSE
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - PostAcceptPolicyLambdaVersionp6PWoDO9Ztr8nNZJdFITyh5wanBvDfUddqVkUVgpFM
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - PostAdminLoginLambdaVersionMSr4cxXN0CXX95wX6DDYz8lLTZzudoFKBwao3Z61k
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - GetStatusesLambdaVersionpaIMQYN3G4SEzpEyfyaLlM5eBZNgEgfC9GxZxm1s
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - GetPatientLambdaVersionhoGSNJ7XTH8X7jcNroYPHKhYchouMwyDnyn10m4fs
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - GetPatientsLambdaVersionRhbUfJNT01fuj52kBeOvZWfyj7l1nPdLDGNt6Mvpgg
CloudFormation - UPDATE_COMPLETE - AWS::CloudFormation::Stack - remote-patient-monitoring-dev
Serverless: Stack update finished...
Service Information
service: remote-patient-monitoring
stage: dev
region: ap-northeast-1
stack: remote-patient-monitoring-dev
resources: 65
api keys:
  None
endpoints:
  None
functions:
  postAdminLogin: remote-patient-monitoring-postAdminLogin-dev
  postNurseLogin: remote-patient-monitoring-postNurseLogin-dev
  postPatientLogin: remote-patient-monitoring-postPatientLogin-dev
  getCenters: remote-patient-monitoring-getCenters-dev
  getCenter: remote-patient-monitoring-getCenter-dev
  postCenter: remote-patient-monitoring-postCenter-dev
  putCenter: remote-patient-monitoring-putCenter-dev
  getNurses: remote-patient-monitoring-getNurses-dev
  getNurse: remote-patient-monitoring-getNurse-dev
  postNurse: remote-patient-monitoring-postNurse-dev
  putNurse: remote-patient-monitoring-putNurse-dev
  getPatients: remote-patient-monitoring-getPatients-dev
  getPatient: remote-patient-monitoring-getPatient-dev
  postPatient: remote-patient-monitoring-postPatient-dev
  putPatient: remote-patient-monitoring-putPatient-dev
  postAcceptPolicy: remote-patient-monitoring-postAcceptPolicy-dev
  postInitializePatient: remote-patient-monitoring-postInitializePatient-dev
  postSendLoginURLPolicy: remote-patient-monitoring-postSendLoginURL-dev
  postStatus: remote-patient-monitoring-postStatus-dev
  getStatuses: remote-patient-monitoring-getStatuses-dev
  deleteStatus: remote-patient-monitoring-deleteStatus-dev
layers:
  None

Stack Outputs
PostNurseLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-postNurse-dev:2
GetNursesLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-getNurses-dev:3
PostSendLoginURLPolicyLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-postSendLoginURL-dev:2
GetPatientLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-getPatient-dev:3
PostAdminLoginLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-postAdminLogin-dev:2
GetCentersLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-getCenters-dev:3
PostInitializePatientLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-postInitializePatient-dev:2
GetStatusesLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-getStatuses-dev:3
PostCenterLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-postCenter-dev:3
DeleteStatusLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-deleteStatus-dev:3
ServerlessDeploymentBucketName: remote-patient-monitorin-serverlessdeploymentbuck-14jejnr0z9jc6
PostStatusLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-postStatus-dev:2
PostPatientLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-postPatient-dev:2
PutCenterLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-putCenter-dev:3
GetCenterLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-getCenter-dev:3
GetPatientsLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-getPatients-dev:2
PostAcceptPolicyLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-postAcceptPolicy-dev:2
PutNurseLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-putNurse-dev:2
PutPatientLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-putPatient-dev:2
GetNurseLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-getNurse-dev:2
PostNurseLoginLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-postNurseLogin-dev:2
PostPatientLoginLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-postPatientLogin-dev:2

create swagger config for dev
Serverless: Compiling with Typescript...
Serverless: Using local tsconfig.json
Serverless: Typescript compiled.
Serverless: Packaging service...
Serverless: Excluding development dependencies...
Serverless: serverless-cloudformation-sub-variables: Converting AWS CloudFormation Sub variables...
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMPostAdminLoginRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMPostAdminLoginRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMPostAdminLoginRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMPostAdminLoginRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMPostAdminLoginRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMPostAdminLoginRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMGetCentersRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMGetCentersRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMGetCenterRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMGetCenterRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMPostCenterRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMPostCenterRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMPutCenterRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMPutCenterRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMNurseTableRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMNurseTableRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMNurseTableRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMNurseTableRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMNurseTableRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMNurseTableRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMNurseTableRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMNurseTableRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMPatientTableRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMPatientTableRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMPatientTableRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMPatientTableRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMPatientTableRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMPatientTableRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMPatientTableRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMPatientTableRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMPatientTableRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMPatientTableRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMPatientTableRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMPatientTableRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMPatientTableRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMPatientTableRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMPatientTableRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMPatientTableRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMPatientTableRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMPatientTableRole-dev"}'
Serverless:  - 'arn:aws:iam::#{AWS::AccountId}:role/RPMPatientTableRole-dev' => '{"Fn::Sub": "arn:aws:iam::${AWS::AccountId}:role/RPMPatientTableRole-dev"}'
Serverless:  - 'https://#{SwaggerDistribution.DomainName}' => '{"Fn::Sub": "https://${SwaggerDistribution.DomainName}"}'
Serverless:  - 'https://#{SwaggerDistribution.DomainName}' => '{"Fn::Sub": "https://${SwaggerDistribution.DomainName}"}'
Serverless:  - 'cognito-idp.#{AWS::Region}.amazonaws.com/#{RPMAdminUserPool}' => '{"Fn::Sub": "cognito-idp.${AWS::Region}.amazonaws.com/${RPMAdminUserPool}"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}::/restapis/#{ApiGatewayRestApi}/stages/dev/exports/*' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}::/restapis/${ApiGatewayRestApi}/stages/dev/exports/*"}'
Serverless:  - 'https://#{SwaggerDistribution.DomainName}' => '{"Fn::Sub": "https://${SwaggerDistribution.DomainName}"}'
Serverless:  - 'https://#{SwaggerDistribution.DomainName}' => '{"Fn::Sub": "https://${SwaggerDistribution.DomainName}"}'
Serverless:  - 'cognito-idp.#{AWS::Region}.amazonaws.com/#{RPMNurseUserPool}' => '{"Fn::Sub": "cognito-idp.${AWS::Region}.amazonaws.com/${RPMNurseUserPool}"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}::/restapis/#{ApiGatewayRestApi}/stages/dev/exports/*' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}::/restapis/${ApiGatewayRestApi}/stages/dev/exports/*"}'
Serverless:  - 'https://#{SwaggerDistribution.DomainName}' => '{"Fn::Sub": "https://${SwaggerDistribution.DomainName}"}'
Serverless:  - 'https://#{SwaggerDistribution.DomainName}' => '{"Fn::Sub": "https://${SwaggerDistribution.DomainName}"}'
Serverless:  - 'cognito-idp.#{AWS::Region}.amazonaws.com/#{RPMPatientUserPool}' => '{"Fn::Sub": "cognito-idp.${AWS::Region}.amazonaws.com/${RPMPatientUserPool}"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}::/restapis/#{ApiGatewayRestApi}/stages/dev/exports/*' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}::/restapis/${ApiGatewayRestApi}/stages/dev/exports/*"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:#{AWS::Region}:#{AWS::AccountId}:function:remote-patient-monitoring-postAdminLogin-dev/invocations' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:remote-patient-monitoring-postAdminLogin-dev/invocations"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:#{AWS::Region}:#{AWS::AccountId}:function:remote-patient-monitoring-postNurseLogin-dev/invocations' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:remote-patient-monitoring-postNurseLogin-dev/invocations"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:#{AWS::Region}:#{AWS::AccountId}:function:remote-patient-monitoring-postPatientLogin-dev/invocations' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:remote-patient-monitoring-postPatientLogin-dev/invocations"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:#{AWS::Region}:#{AWS::AccountId}:function:remote-patient-monitoring-postInitializePatient-dev/invocations' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:remote-patient-monitoring-postInitializePatient-dev/invocations"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:#{AWS::Region}:#{AWS::AccountId}:function:remote-patient-monitoring-postSendLoginURL-dev/invocations' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:remote-patient-monitoring-postSendLoginURL-dev/invocations"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:#{AWS::Region}:#{AWS::AccountId}:function:remote-patient-monitoring-getCenters-dev/invocations' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:remote-patient-monitoring-getCenters-dev/invocations"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:#{AWS::Region}:#{AWS::AccountId}:function:remote-patient-monitoring-postCenter-dev/invocations' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:remote-patient-monitoring-postCenter-dev/invocations"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:#{AWS::Region}:#{AWS::AccountId}:function:remote-patient-monitoring-getCenters-dev/invocations' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:remote-patient-monitoring-getCenters-dev/invocations"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:#{AWS::Region}:#{AWS::AccountId}:function:remote-patient-monitoring-getCenter-dev/invocations' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:remote-patient-monitoring-getCenter-dev/invocations"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:#{AWS::Region}:#{AWS::AccountId}:function:remote-patient-monitoring-putCenter-dev/invocations' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:remote-patient-monitoring-putCenter-dev/invocations"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:#{AWS::Region}:#{AWS::AccountId}:function:remote-patient-monitoring-getCenter-dev/invocations' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:remote-patient-monitoring-getCenter-dev/invocations"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:#{AWS::Region}:#{AWS::AccountId}:function:remote-patient-monitoring-getNurses-dev/invocations' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:remote-patient-monitoring-getNurses-dev/invocations"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:#{AWS::Region}:#{AWS::AccountId}:function:remote-patient-monitoring-postNurse-dev/invocations' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:remote-patient-monitoring-postNurse-dev/invocations"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:#{AWS::Region}:#{AWS::AccountId}:function:remote-patient-monitoring-getNurses-dev/invocations' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:remote-patient-monitoring-getNurses-dev/invocations"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:#{AWS::Region}:#{AWS::AccountId}:function:remote-patient-monitoring-getNurse-dev/invocations' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:remote-patient-monitoring-getNurse-dev/invocations"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:#{AWS::Region}:#{AWS::AccountId}:function:remote-patient-monitoring-putNurse-dev/invocations' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:remote-patient-monitoring-putNurse-dev/invocations"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:#{AWS::Region}:#{AWS::AccountId}:function:remote-patient-monitoring-getNurse-dev/invocations' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:remote-patient-monitoring-getNurse-dev/invocations"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:#{AWS::Region}:#{AWS::AccountId}:function:remote-patient-monitoring-getPatients-dev/invocations' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:remote-patient-monitoring-getPatients-dev/invocations"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:#{AWS::Region}:#{AWS::AccountId}:function:remote-patient-monitoring-postPatient-dev/invocations' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:remote-patient-monitoring-postPatient-dev/invocations"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:#{AWS::Region}:#{AWS::AccountId}:function:remote-patient-monitoring-getPatients-dev/invocations' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:remote-patient-monitoring-getPatients-dev/invocations"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:#{AWS::Region}:#{AWS::AccountId}:function:remote-patient-monitoring-postPatient-dev/invocations' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:remote-patient-monitoring-postPatient-dev/invocations"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:#{AWS::Region}:#{AWS::AccountId}:function:remote-patient-monitoring-getPatient-dev/invocations' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:remote-patient-monitoring-getPatient-dev/invocations"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:#{AWS::Region}:#{AWS::AccountId}:function:remote-patient-monitoring-putPatient-dev/invocations' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:remote-patient-monitoring-putPatient-dev/invocations"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:#{AWS::Region}:#{AWS::AccountId}:function:remote-patient-monitoring-getPatient-dev/invocations' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:remote-patient-monitoring-getPatient-dev/invocations"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:#{AWS::Region}:#{AWS::AccountId}:function:remote-patient-monitoring-putPatient-dev/invocations' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:remote-patient-monitoring-putPatient-dev/invocations"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:#{AWS::Region}:#{AWS::AccountId}:function:remote-patient-monitoring-getPatient-dev/invocations' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:remote-patient-monitoring-getPatient-dev/invocations"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:#{AWS::Region}:#{AWS::AccountId}:function:remote-patient-monitoring-getStatuses-dev/invocations' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:remote-patient-monitoring-getStatuses-dev/invocations"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:#{AWS::Region}:#{AWS::AccountId}:function:remote-patient-monitoring-postStatus-dev/invocations' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:remote-patient-monitoring-postStatus-dev/invocations"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:#{AWS::Region}:#{AWS::AccountId}:function:remote-patient-monitoring-deleteStatus-dev/invocations' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:remote-patient-monitoring-deleteStatus-dev/invocations"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:#{AWS::Region}:#{AWS::AccountId}:function:remote-patient-monitoring-getStatuses-dev/invocations' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:remote-patient-monitoring-getStatuses-dev/invocations"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:#{AWS::Region}:#{AWS::AccountId}:function:remote-patient-monitoring-postStatus-dev/invocations' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:remote-patient-monitoring-postStatus-dev/invocations"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:#{AWS::Region}:#{AWS::AccountId}:function:remote-patient-monitoring-deleteStatus-dev/invocations' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:remote-patient-monitoring-deleteStatus-dev/invocations"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:#{AWS::Region}:#{AWS::AccountId}:function:remote-patient-monitoring-getStatuses-dev/invocations' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:remote-patient-monitoring-getStatuses-dev/invocations"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:#{AWS::Region}:#{AWS::AccountId}:function:remote-patient-monitoring-postStatus-dev/invocations' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:remote-patient-monitoring-postStatus-dev/invocations"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:#{AWS::Region}:#{AWS::AccountId}:function:remote-patient-monitoring-deleteStatus-dev/invocations' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:remote-patient-monitoring-deleteStatus-dev/invocations"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:#{AWS::Region}:#{AWS::AccountId}:function:remote-patient-monitoring-postAcceptPolicy-dev/invocations' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}:lambda:path/2015-03-31/functions/arn:aws:lambda:${AWS::Region}:${AWS::AccountId}:function:remote-patient-monitoring-postAcceptPolicy-dev/invocations"}'
Serverless:  - '#{SwaggerBucket.RegionalDomainName}' => '{"Fn::Sub": "${SwaggerBucket.RegionalDomainName}"}'
Serverless:  - 'origin-access-identity/cloudfront/#{SwaggerDistributionOAI}' => '{"Fn::Sub": "origin-access-identity/cloudfront/${SwaggerDistributionOAI}"}'
Serverless:  - 'arn:aws:s3:::#{SwaggerBucket}/*' => '{"Fn::Sub": "arn:aws:s3:::${SwaggerBucket}/*"}'
Serverless:  - 'Access #{SwaggerBucket} bucket' => '{"Fn::Sub": "Access ${SwaggerBucket} bucket"}'
Serverless:  - 'arn:aws:apigateway:#{AWS::Region}::/restapis/#{ApiGatewayRestApi}/stages/dev/exports/*' => '{"Fn::Sub": "arn:aws:apigateway:${AWS::Region}::/restapis/${ApiGatewayRestApi}/stages/dev/exports/*"}'
Serverless: Uploading CloudFormation file to S3...
Serverless: Uploading artifacts...
Serverless: Uploading service remote-patient-monitoring.zip file to S3 (4.32 MB)...
Serverless: Validating template...
Serverless: Updating Stack...
Serverless: Checking Stack update progress...
CloudFormation - UPDATE_IN_PROGRESS - AWS::CloudFormation::Stack - remote-patient-monitoring-dev
CloudFormation - CREATE_IN_PROGRESS - AWS::S3::Bucket - SwaggerBucket
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - GetNursesApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostPatientApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - GettPatientApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::UserPool - RPMNurseUserPool
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostCenterApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - DeleteStatusApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - GetNursesApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostNurseApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - GetStatusesApiPermission
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - DeleteStatusLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PutCenterApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - GettPatientApiPermission
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - GetStatusesLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostStatusApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostPatientApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostPatientLoginApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostCenterApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostSendLoginURLPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - GetCentersApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostNurseLoginApiPermission
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - GetCenterLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - DeleteStatusApiPermission
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - GetCentersLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostNurseApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::UserPool - RPMPatientUserPool
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - GetStatusesApiPermission
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - PutCenterLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PutCenterApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - GetPatientsApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - GetCenterApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostAdminLoginApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostInitializePatientApiPermission
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - PostCenterLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostNurseLoginApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostSendLoginURLPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PutPatientApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostStatusApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PutNurseApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::UserPool - RPMAdminUserPool
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostPatientLoginApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - GetPatientsApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - GetCenterApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - GetCentersApiPermission
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - GetPatientLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostAdminLoginApiPermission
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - GetNursesLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PutNurseApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostInitializePatientApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - GettNurseApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PutPatientApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::S3::Bucket - SwaggerBucket
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - GettNurseApiPermission
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - DeleteStatusLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - PutCenterLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - GetStatusesLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - PostCenterLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - GetPatientLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - GetCenterLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - GetNursesLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::UserPool - RPMNurseUserPool
CloudFormation - CREATE_COMPLETE - AWS::Cognito::UserPool - RPMNurseUserPool
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::UserPool - RPMAdminUserPool
CloudFormation - CREATE_COMPLETE - AWS::Cognito::UserPool - RPMAdminUserPool
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::UserPool - RPMPatientUserPool
CloudFormation - CREATE_COMPLETE - AWS::Cognito::UserPool - RPMPatientUserPool
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetStatusesLambdaVersionjpP1o4tCmLmog6CxgxHsSC4ATKOpdQspxuCp6gC0
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - DeleteStatusLambdaVersion6hSAVfNJoWSnGQM1AhUSRgWkQ1xSmnwUyGyBY3pQo
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PutCenterLambdaVersioncA6TylVo8ZhFVY3EETHzLhYvv8CuBbEkLo2oly97W58
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetCenterLambdaVersionzDLkoTWiKqNfmHIti7SV1yUd19OiMxhcJzHsffbiQM
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetStatusesLambdaVersionjpP1o4tCmLmog6CxgxHsSC4ATKOpdQspxuCp6gC0
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostCenterLambdaVersionVdQL3SJhOyOJ4X4mxHpqiA1kbUXDIEhLtUrlTe0x1Y
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - DeleteStatusLambdaVersion6hSAVfNJoWSnGQM1AhUSRgWkQ1xSmnwUyGyBY3pQo
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetPatientLambdaVersionZT2Saw1zySW8js2xc7mXY6f7H4R9SGAqwJwRpZswc
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - GetStatusesLambdaVersionjpP1o4tCmLmog6CxgxHsSC4ATKOpdQspxuCp6gC0
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PutCenterLambdaVersioncA6TylVo8ZhFVY3EETHzLhYvv8CuBbEkLo2oly97W58
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetNursesLambdaVersionsQMkCovy25Lf2RYqnKRIPcckQqt6PrCyOSo5TCkaR4Y
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - DeleteStatusLambdaVersion6hSAVfNJoWSnGQM1AhUSRgWkQ1xSmnwUyGyBY3pQo
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetCenterLambdaVersionzDLkoTWiKqNfmHIti7SV1yUd19OiMxhcJzHsffbiQM
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PutCenterLambdaVersioncA6TylVo8ZhFVY3EETHzLhYvv8CuBbEkLo2oly97W58
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostCenterLambdaVersionVdQL3SJhOyOJ4X4mxHpqiA1kbUXDIEhLtUrlTe0x1Y
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetPatientLambdaVersionZT2Saw1zySW8js2xc7mXY6f7H4R9SGAqwJwRpZswc
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::UserPoolDomain - NurseUserPoolDomain
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - GetCenterLambdaVersionzDLkoTWiKqNfmHIti7SV1yUd19OiMxhcJzHsffbiQM
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PostCenterLambdaVersionVdQL3SJhOyOJ4X4mxHpqiA1kbUXDIEhLtUrlTe0x1Y
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - GetPatientLambdaVersionZT2Saw1zySW8js2xc7mXY6f7H4R9SGAqwJwRpZswc
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetNursesLambdaVersionsQMkCovy25Lf2RYqnKRIPcckQqt6PrCyOSo5TCkaR4Y
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::UserPoolDomain - AdminUserPoolDomain
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - GetCentersLambdaFunction
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - GetNursesLambdaVersionsQMkCovy25Lf2RYqnKRIPcckQqt6PrCyOSo5TCkaR4Y
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::UserPoolDomain - PatientUserPoolDomain
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::UserPoolDomain - NurseUserPoolDomain
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::UserPoolDomain - AdminUserPoolDomain
CloudFormation - CREATE_COMPLETE - AWS::Cognito::UserPoolDomain - NurseUserPoolDomain
CloudFormation - CREATE_COMPLETE - AWS::Cognito::UserPoolDomain - AdminUserPoolDomain
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::UserPoolDomain - PatientUserPoolDomain
CloudFormation - CREATE_COMPLETE - AWS::Cognito::UserPoolDomain - PatientUserPoolDomain
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetCentersLambdaVersion1NnSGczRsrgoKCNG0XCSyfRKCV6iN6TPGK4KthgJs
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetCentersLambdaVersion1NnSGczRsrgoKCNG0XCSyfRKCV6iN6TPGK4KthgJs
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Permission - GetNursesApiPermission
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Permission - GettPatientApiPermission
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Permission - PostCenterApiPermission
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - GetCentersLambdaVersion1NnSGczRsrgoKCNG0XCSyfRKCV6iN6TPGK4KthgJs
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Permission - PostPatientApiPermission
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Permission - PutCenterApiPermission
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Permission - GetStatusesApiPermission
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Permission - DeleteStatusApiPermission
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Permission - PostNurseApiPermission
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Permission - PostStatusApiPermission
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Permission - PostSendLoginURLPermission
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Permission - PostNurseLoginApiPermission
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Permission - GetCenterApiPermission
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Permission - GetPatientsApiPermission
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Permission - PostPatientLoginApiPermission
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Permission - GetCentersApiPermission
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Permission - PostAdminLoginApiPermission
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Permission - PutPatientApiPermission
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Permission - PostInitializePatientApiPermission
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Permission - PutNurseApiPermission
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Permission - GettNurseApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostAcceptPolicyApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostAcceptPolicyApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::ApiGateway::RestApi - ApiGatewayRestApi
CloudFormation - CREATE_IN_PROGRESS - AWS::ApiGateway::RestApi - ApiGatewayRestApi
CloudFormation - CREATE_COMPLETE - AWS::S3::Bucket - SwaggerBucket
CloudFormation - CREATE_COMPLETE - AWS::ApiGateway::RestApi - ApiGatewayRestApi
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Permission - PostAcceptPolicyApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::CloudFront::CloudFrontOriginAccessIdentity - SwaggerDistributionOAI
CloudFormation - CREATE_IN_PROGRESS - AWS::ApiGateway::Deployment - ApiGatewayDeployment
CloudFormation - CREATE_IN_PROGRESS - AWS::CloudFront::CloudFrontOriginAccessIdentity - SwaggerDistributionOAI
CloudFormation - CREATE_COMPLETE - AWS::CloudFront::CloudFrontOriginAccessIdentity - SwaggerDistributionOAI
CloudFormation - CREATE_IN_PROGRESS - AWS::ApiGateway::Deployment - ApiGatewayDeployment
CloudFormation - CREATE_COMPLETE - AWS::ApiGateway::Deployment - ApiGatewayDeployment
CloudFormation - CREATE_IN_PROGRESS - AWS::CloudFront::Distribution - SwaggerDistribution
CloudFormation - CREATE_IN_PROGRESS - AWS::S3::BucketPolicy - SwaggerBucketCloudFrontAccessPolicy
CloudFormation - CREATE_IN_PROGRESS - AWS::S3::BucketPolicy - SwaggerBucketCloudFrontAccessPolicy
CloudFormation - CREATE_COMPLETE - AWS::S3::BucketPolicy - SwaggerBucketCloudFrontAccessPolicy
CloudFormation - CREATE_IN_PROGRESS - AWS::CloudFront::Distribution - SwaggerDistribution
CloudFormation - CREATE_COMPLETE - AWS::CloudFront::Distribution - SwaggerDistribution
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::UserPoolClient - RPMAdminAppClient
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::UserPoolClient - RPMPatientAppClient
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::UserPoolClient - RPMNurseAppClient
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::UserPoolClient - RPMAdminAppClient
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::UserPoolClient - RPMPatientAppClient
CloudFormation - CREATE_COMPLETE - AWS::Cognito::UserPoolClient - RPMAdminAppClient
CloudFormation - CREATE_COMPLETE - AWS::Cognito::UserPoolClient - RPMPatientAppClient
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::UserPoolClient - RPMNurseAppClient
CloudFormation - CREATE_COMPLETE - AWS::Cognito::UserPoolClient - RPMNurseAppClient
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::IdentityPool - RPMAdminIdentityProvider
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::IdentityPool - RPMPatientIdentityProvider
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - PostAdminLoginLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - PostSendLoginURLPolicyLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - PostInitializePatientLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::IdentityPool - RPMNurseIdentityProvider
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - PutPatientLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - PostNurseLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - PostPatientLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - PostPatientLoginLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - GetPatientsLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - PostAcceptPolicyLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - PutNurseLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - PostStatusLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - GetNurseLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - PostNurseLoginLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - PostAdminLoginLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - PostInitializePatientLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::IdentityPool - RPMAdminIdentityProvider
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - PostSendLoginURLPolicyLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - PutPatientLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - PostPatientLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - PostNurseLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - PostPatientLoginLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - PostAcceptPolicyLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - GetPatientsLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - PutNurseLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - PostStatusLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::IdentityPool - RPMPatientIdentityProvider
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - PostNurseLoginLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - GetNurseLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::IdentityPool - RPMNurseIdentityProvider
CloudFormation - CREATE_COMPLETE - AWS::Cognito::IdentityPool - RPMAdminIdentityProvider
CloudFormation - CREATE_COMPLETE - AWS::Cognito::IdentityPool - RPMPatientIdentityProvider
CloudFormation - CREATE_COMPLETE - AWS::Cognito::IdentityPool - RPMNurseIdentityProvider
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostAdminLoginLambdaVersionUiOTNAoUajiDCgwQsYEbn0Q08g8oboSmtWWOBVOvIU
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostInitializePatientLambdaVersionkQw0y3QFJ1hQUti2gmY2yTezBQNthYHOVirwXOkpM
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostPatientLoginLambdaVersionVTcV4oVVoz8Mm6LVDnl18gOmyc6hgx3VmEBSvX0Pk
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostNurseLambdaVersionFmz9HjB5Qg6KLbkY2pFjKYP459l4OWd1HLSJULDCA
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostSendLoginURLPolicyLambdaVersionoAQtfvz40vQHNXl4iFEecm5F4ImpelmALtp9BJNWqyg
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostPatientLambdaVersionkpouVHwVbn17S05f4hftIEDrOfP8luFxmhlWTzXvUs
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PutNurseLambdaVersionfFxI5XctM30IJs7vYEl1iwofmTE1AoPcNp2thwhM6Y0
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostNurseLoginLambdaVersionJxwfSz3zwnybpqt4j584ZS2zz8JfBsvXlX0Fnbdk
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostAcceptPolicyLambdaVersionGDii8Ua7tMK8zIpuOvhzERePQlnVpwVs08MlrrzcA8
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PutPatientLambdaVersionz1mgRDk8DP3eYNoTtx8L6bww8lMp6bMBDdNdVajA
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostStatusLambdaVersionJclPXGlf0J18dQKT5o7CI651WyOXbeqbROIxoGSZ8uM
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostAdminLoginLambdaVersionUiOTNAoUajiDCgwQsYEbn0Q08g8oboSmtWWOBVOvIU
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostInitializePatientLambdaVersionkQw0y3QFJ1hQUti2gmY2yTezBQNthYHOVirwXOkpM
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostPatientLoginLambdaVersionVTcV4oVVoz8Mm6LVDnl18gOmyc6hgx3VmEBSvX0Pk
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetPatientsLambdaVersionf2QeaOoEkNRNHoVFdcmESZcdMdh94iwkliJR3eoT7LE
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetNurseLambdaVersioncLTnW21ymxJT78st9UcJ6FtmTtWjfrcmDalAdk1uc
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostNurseLambdaVersionFmz9HjB5Qg6KLbkY2pFjKYP459l4OWd1HLSJULDCA
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostSendLoginURLPolicyLambdaVersionoAQtfvz40vQHNXl4iFEecm5F4ImpelmALtp9BJNWqyg
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostPatientLambdaVersionkpouVHwVbn17S05f4hftIEDrOfP8luFxmhlWTzXvUs
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PostInitializePatientLambdaVersionkQw0y3QFJ1hQUti2gmY2yTezBQNthYHOVirwXOkpM
CloudFormation - CREATE_IN_PROGRESS - AWS::IAM::Role - RPMAdminAuthRole
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PostAdminLoginLambdaVersionUiOTNAoUajiDCgwQsYEbn0Q08g8oboSmtWWOBVOvIU
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PostPatientLoginLambdaVersionVTcV4oVVoz8Mm6LVDnl18gOmyc6hgx3VmEBSvX0Pk
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostAcceptPolicyLambdaVersionGDii8Ua7tMK8zIpuOvhzERePQlnVpwVs08MlrrzcA8
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PutPatientLambdaVersionz1mgRDk8DP3eYNoTtx8L6bww8lMp6bMBDdNdVajA
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PostPatientLambdaVersionkpouVHwVbn17S05f4hftIEDrOfP8luFxmhlWTzXvUs
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostNurseLoginLambdaVersionJxwfSz3zwnybpqt4j584ZS2zz8JfBsvXlX0Fnbdk
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostStatusLambdaVersionJclPXGlf0J18dQKT5o7CI651WyOXbeqbROIxoGSZ8uM
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PostSendLoginURLPolicyLambdaVersionoAQtfvz40vQHNXl4iFEecm5F4ImpelmALtp9BJNWqyg
CloudFormation - CREATE_IN_PROGRESS - AWS::IAM::Role - RPMPatientAuthRole
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PutNurseLambdaVersionfFxI5XctM30IJs7vYEl1iwofmTE1AoPcNp2thwhM6Y0
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PostNurseLambdaVersionFmz9HjB5Qg6KLbkY2pFjKYP459l4OWd1HLSJULDCA
CloudFormation - CREATE_IN_PROGRESS - AWS::IAM::Role - RPMAdminAuthRole
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PostAcceptPolicyLambdaVersionGDii8Ua7tMK8zIpuOvhzERePQlnVpwVs08MlrrzcA8
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetPatientsLambdaVersionf2QeaOoEkNRNHoVFdcmESZcdMdh94iwkliJR3eoT7LE
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PutPatientLambdaVersionz1mgRDk8DP3eYNoTtx8L6bww8lMp6bMBDdNdVajA
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PostNurseLoginLambdaVersionJxwfSz3zwnybpqt4j584ZS2zz8JfBsvXlX0Fnbdk
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PutNurseLambdaVersionfFxI5XctM30IJs7vYEl1iwofmTE1AoPcNp2thwhM6Y0
CloudFormation - CREATE_IN_PROGRESS - AWS::IAM::Role - SwaggerUIAuthRole
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PostStatusLambdaVersionJclPXGlf0J18dQKT5o7CI651WyOXbeqbROIxoGSZ8uM
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetNurseLambdaVersioncLTnW21ymxJT78st9UcJ6FtmTtWjfrcmDalAdk1uc
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - GetPatientsLambdaVersionf2QeaOoEkNRNHoVFdcmESZcdMdh94iwkliJR3eoT7LE
CloudFormation - CREATE_IN_PROGRESS - AWS::IAM::Role - RPMPatientAuthRole
CloudFormation - CREATE_IN_PROGRESS - AWS::IAM::Role - SwaggerUIAuthRole
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - GetNurseLambdaVersioncLTnW21ymxJT78st9UcJ6FtmTtWjfrcmDalAdk1uc
CloudFormation - CREATE_IN_PROGRESS - AWS::IAM::Role - RPMNurseAuthRole
CloudFormation - CREATE_IN_PROGRESS - AWS::IAM::Role - RPMNurseAuthRole
CloudFormation - CREATE_COMPLETE - AWS::IAM::Role - SwaggerUIAuthRole
CloudFormation - CREATE_COMPLETE - AWS::IAM::Role - RPMPatientAuthRole
CloudFormation - CREATE_COMPLETE - AWS::IAM::Role - RPMNurseAuthRole
CloudFormation - CREATE_COMPLETE - AWS::IAM::Role - RPMAdminAuthRole
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::IdentityPoolRoleAttachment - RPMPatientIdentityProviderRoles
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::IdentityPoolRoleAttachment - RPMAdminIdentityProviderRoles
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::IdentityPoolRoleAttachment - RPMNurseIdentityProviderRoles
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::IdentityPoolRoleAttachment - RPMPatientIdentityProviderRoles
CloudFormation - CREATE_COMPLETE - AWS::Cognito::IdentityPoolRoleAttachment - RPMPatientIdentityProviderRoles
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::IdentityPoolRoleAttachment - RPMNurseIdentityProviderRoles
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::IdentityPoolRoleAttachment - RPMAdminIdentityProviderRoles
CloudFormation - CREATE_COMPLETE - AWS::Cognito::IdentityPoolRoleAttachment - RPMNurseIdentityProviderRoles
CloudFormation - CREATE_COMPLETE - AWS::Cognito::IdentityPoolRoleAttachment - RPMAdminIdentityProviderRoles
CloudFormation - UPDATE_COMPLETE_CLEANUP_IN_PROGRESS - AWS::CloudFormation::Stack - remote-patient-monitoring-dev
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - GetCentersLambdaVersionv4hDxApMOJ6DztAPnoxq7s5itsW1Kj1jrdqgqe7oxLM
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - GetStatusesLambdaVersionZpf0LME1WgK8JdaovniSDXr53BPU3TNdND8E3L5odA
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - GetPatientsLambdaVersionGjygCmspO1PcQ12OXyQCPWI3wLtsP2vIjUavOG5a1E
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - PostPatientLambdaVersion6Yy2JxsHkGKZMERtI2EQkozCcVRfJPAynNhWHCNU
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - PostStatusLambdaVersionNTtQisjTPNl1ubxSLCntSkhRWgcsAiHC8HiteXkdCUE
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - GetNursesLambdaVersioneGAGM6jYPvi6Z0SVELIGLobUREwmM1OOtAjzFCLXXQ
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - PostSendLoginURLPolicyLambdaVersionnsx3RumwbpJyo3w5m2doDFzN0aR5PfPVyguP1o8Yww
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - DeleteStatusLambdaVersionszfvoKyUNOSSq60ZYgzjkQwOeTzHO1cyuBUuF3UXMkc
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - PostInitializePatientLambdaVersionEZjzaAgPGDdKImDBrgOEjoMpzfVS3Zap7cQ5GXNa44U
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - PostCenterLambdaVersion8yRB8WrKcjZeizRWiReS3IkusX0CwIvwJ9KtI3N8KbM
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - PutCenterLambdaVersionbVdjs4UHH2jKVVNLu20XmWH52le8t5IRI2rEJv56g
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - PostAdminLoginLambdaVersion0Dbavm0iVW5z7Ty413TaeKcesxzXXm5fYOvvGylWhA
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - PutNurseLambdaVersionoyp5tfFRhgmdeLhfnzxePZWspCw4y19ppdN6qf9IgM
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - GetCenterLambdaVersionm1kFQgM7Fhc7nbmbq6ED26sCJdSuZ3XFTGi5x6RcPc
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - PostNurseLambdaVersionRAwc0sQgWxMmlxlcxNDRxfabuRnJz3DbTAhB1DniQA
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - PostPatientLoginLambdaVersion9R7WDmYOSmBGIxkvgUdAoQIiZxEKOO4UCyzMx9WiNIk
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - GetPatientLambdaVersion7UlIKkbSPSKR4PCiOOei9kPEbsACTkDvLmT1OXnOqRQ
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - PostNurseLoginLambdaVersion3x1Ky5bVDbSoq4lVi7OVokNZOXKedKrz7HgMNV8DFI
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - PutPatientLambdaVersionngDX6QczyedNVfucxA2zvGtomSpdBuicwXRXxa1iQQU
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - PostAcceptPolicyLambdaVersion1xY8VLidcUOTfQAmnpF95mDLqbo7viJo9mkqlnh6Da8
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - GetNurseLambdaVersionEM5AvYeg3X46UHbmURosvvRbrfuVk4cIksAVxo
CloudFormation - UPDATE_COMPLETE - AWS::CloudFormation::Stack - remote-patient-monitoring-dev
Serverless: Stack update finished...
Running javascript file: ./.lib/src/plugins/generateConfigFile.js
mergeConfigResources
Running command: ./node_modules/.bin/webpack --mode production --progress
Hash: 06447ce9552ae0165c99
Version: webpack 4.44.2
Time: 64869ms
Built at: 05/09/2021 1:33:31 AM
        Asset       Size  Chunks                          Chunk Names
    bundle.js   3.07 MiB       0  [emitted]        [big]  main
bundle.js.map   8.29 MiB       0  [emitted] [dev]         main
   index.html  312 bytes          [emitted]
Entrypoint main [big] = bundle.js bundle.js.map
  [7] (webpack)/buildin/global.js 472 bytes {0} [built]
 [18] (webpack)/buildin/module.js 497 bytes {0} [built]
 [80] fs (ignored) 15 bytes {0} [built]
 [81] ./node_modules/@aws-sdk/util-utf8-browser/dist/es/index.js + 2 modules 13.2 KiB {0} [built]
      |    3 modules
 [82] ./node_modules/css-loader/dist/cjs.js!./src/webpack/style.css 1.96 KiB {0} [built]
[169] ./src/webpack/config.json 622 bytes {0} [built]
[239] buffer (ignored) 15 bytes {0} [optional] [built]
[241] buffer (ignored) 15 bytes {0} [optional] [built]
[242] crypto (ignored) 15 bytes {0} [optional] [built]
[247] util (ignored) 15 bytes {0} [built]
[249] util (ignored) 15 bytes {0} [built]
[255] buffer (ignored) 15 bytes {0} [optional] [built]
[288] buffer (ignored) 15 bytes {0} [optional] [built]
[291] buffer (ignored) 15 bytes {0} [optional] [built]
[364] ./src/webpack/index.ts + 150 modules 937 KiB {0} [built]
      | ./src/webpack/index.ts 734 bytes [built]
      | ./src/webpack/style.css 332 bytes [built]
      | ./src/webpack/auth.ts 1.5 KiB [built]
      | ./src/webpack/swagger.ts 1.47 KiB [built]
      | ./src/webpack/config.ts 153 bytes [built]
      |     + 146 hidden modules
    + 389 hidden modules
Child HtmlWebpackCompiler:
     1 asset
    Entrypoint HtmlWebpackPlugin_0 = __child-HtmlWebpackPlugin_0
    [0] ./node_modules/html-webpack-plugin/lib/loader.js!./src/webpack/index.ejs 655 bytes {0} [built]
Service Information
service: remote-patient-monitoring
stage: dev
region: ap-northeast-1
stack: remote-patient-monitoring-dev
resources: 111
api keys:
  None
endpoints:
  None
functions:
  postAdminLogin: remote-patient-monitoring-postAdminLogin-dev
  postNurseLogin: remote-patient-monitoring-postNurseLogin-dev
  postPatientLogin: remote-patient-monitoring-postPatientLogin-dev
  getCenters: remote-patient-monitoring-getCenters-dev
  getCenter: remote-patient-monitoring-getCenter-dev
  postCenter: remote-patient-monitoring-postCenter-dev
  putCenter: remote-patient-monitoring-putCenter-dev
  getNurses: remote-patient-monitoring-getNurses-dev
  getNurse: remote-patient-monitoring-getNurse-dev
  postNurse: remote-patient-monitoring-postNurse-dev
  putNurse: remote-patient-monitoring-putNurse-dev
  getPatients: remote-patient-monitoring-getPatients-dev
  getPatient: remote-patient-monitoring-getPatient-dev
  postPatient: remote-patient-monitoring-postPatient-dev
  putPatient: remote-patient-monitoring-putPatient-dev
  postAcceptPolicy: remote-patient-monitoring-postAcceptPolicy-dev
  postInitializePatient: remote-patient-monitoring-postInitializePatient-dev
  postSendLoginURLPolicy: remote-patient-monitoring-postSendLoginURL-dev
  postStatus: remote-patient-monitoring-postStatus-dev
  getStatuses: remote-patient-monitoring-getStatuses-dev
  deleteStatus: remote-patient-monitoring-deleteStatus-dev
layers:
  None

Stack Outputs
PostNurseLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-postNurse-dev:3
GetNursesLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-getNurses-dev:4
PostSendLoginURLPolicyLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-postSendLoginURL-dev:3
GetPatientLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-getPatient-dev:4
PostAdminLoginLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-postAdminLogin-dev:3
GetCentersLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-getCenters-dev:4
PostInitializePatientLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-postInitializePatient-dev:3
GetStatusesLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-getStatuses-dev:4
PostCenterLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-postCenter-dev:4
DeleteStatusLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-deleteStatus-dev:4
ServerlessDeploymentBucketName: remote-patient-monitorin-serverlessdeploymentbuck-14jejnr0z9jc6
PostStatusLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-postStatus-dev:3
PostPatientLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-postPatient-dev:3
PutCenterLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-putCenter-dev:4
SwaggerBucketName: remote-patient-monitoring-dev-swaggerbucket-psbn5pg3dajq
GetCenterLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-getCenter-dev:4
GetPatientsLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-getPatients-dev:3
PostAcceptPolicyLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-postAcceptPolicy-dev:3
PutNurseLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-putNurse-dev:3
PutPatientLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-putPatient-dev:3
GetNurseLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-getNurse-dev:3
Id: 0wl04yeh4a
PostNurseLoginLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-postNurseLogin-dev:3
PostPatientLoginLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-postPatientLogin-dev:3

Serverless: Sync bucket: remote-patient-monitoring-dev-swaggerbucket-psbn5pg3dajq:
Serverless: Path: dist
Serverless:     File:  bundle.js (application/javascript)
Serverless:     File:  bundle.js.map (application/json)
Serverless:     File:  index.html (text/html)
user1@ubuntu:~/remote-patient-monitoring-api/config$
```


# AWSのコスト確認方法

個人で試していて課金が心配な人向けに役立つかもしれないリンク。
※ 基本、AWSの無料クレジット枠内に収まるはず。

* AWSの料金体系とコストの確認方法について
https://service.plan-b.co.jp/blog/creative/7312/

* AWS から請求書を受け取り、その課金されているリソースが見つからないときはどうすればいいですか?
https://aws.amazon.com/jp/premiumsupport/knowledge-center/resources-unexpected-charges/

* AWS の予想請求額をモニタリングする請求アラームの作成
https://docs.aws.amazon.com/ja_jp/AmazonCloudWatch/latest/monitoring/monitor_estimated_charges_with_cloudwatch.html

# そのほか参考にしたサイト

* 本家
https://docs.google.com/document/d/1ctorno5OTSYuyB7PsYhzPf0cWpjVYZmUWK8StfRoN6Q/edit

* しうまいうまー さんの remote-patient-monitoring-api インストールメモ

https://note.com/siumaiuma/n/n2dd3f3d9a8ab

* ガラスボー さんの Code for Japanの遠隔療養者モニタリングシステムをAWSにデプロイしてみた

https://zenn.dev/garasubo/articles/4336405b222c7b9de1b2