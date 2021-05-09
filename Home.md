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

`config/stg.json` のパラメータを編集。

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


# サービスのデプロイ

## ServerLessサービスのデプロイ

`$ npm run deploy`

※ 初回の展開には5分ぐらいかかる

```
user1@ubuntu:~/remote-patient-monitoring-api/config$ npm run deploy
Serverless: Packaging service...
Serverless: Creating Stack...
Serverless: Checking Stack create progress...
CloudFormation - CREATE_IN_PROGRESS - AWS::CloudFormation::Stack - remote-patient-monitoring-dynamoDb-dev
CloudFormation - CREATE_IN_PROGRESS - AWS::S3::Bucket - ServerlessDeploymentBucket
CloudFormation - CREATE_IN_PROGRESS - AWS::S3::Bucket - ServerlessDeploymentBucket
CloudFormation - CREATE_COMPLETE - AWS::S3::Bucket - ServerlessDeploymentBucket
CloudFormation - CREATE_IN_PROGRESS - AWS::S3::BucketPolicy - ServerlessDeploymentBucketPolicy
CloudFormation - CREATE_IN_PROGRESS - AWS::S3::BucketPolicy - ServerlessDeploymentBucketPolicy
CloudFormation - CREATE_COMPLETE - AWS::S3::BucketPolicy - ServerlessDeploymentBucketPolicy
CloudFormation - CREATE_COMPLETE - AWS::CloudFormation::Stack - remote-patient-monitoring-dynamoDb-dev
Serverless: Stack create finished...
Serverless: Uploading CloudFormation file to S3...
Serverless: Uploading artifacts...
Serverless: Validating template...
Serverless: Updating Stack...
Serverless: Checking Stack update progress...
CloudFormation - UPDATE_IN_PROGRESS - AWS::CloudFormation::Stack - remote-patient-monitoring-dynamoDb-dev
CloudFormation - CREATE_IN_PROGRESS - AWS::IAM::Role - RPMGetCentersRole
CloudFormation - CREATE_IN_PROGRESS - AWS::DynamoDB::Table - RemotePatientMonitoringNurseTable
CloudFormation - CREATE_IN_PROGRESS - AWS::IAM::Role - RPMPatientTableRole
CloudFormation - CREATE_IN_PROGRESS - AWS::IAM::Role - RPMPostAdminLoginRole
CloudFormation - CREATE_IN_PROGRESS - AWS::IAM::Role - RPMGetCenterRole
CloudFormation - CREATE_IN_PROGRESS - AWS::DynamoDB::Table - RemotePatientMonitoringPatientTable
CloudFormation - CREATE_IN_PROGRESS - AWS::IAM::Role - RPMPutCenterRole
CloudFormation - CREATE_IN_PROGRESS - AWS::DynamoDB::Table - RemotePatientMonitoringTempLoginTable
CloudFormation - CREATE_IN_PROGRESS - AWS::IAM::Role - RPMNurseTableRole
CloudFormation - CREATE_IN_PROGRESS - AWS::DynamoDB::Table - RemotePatientMonitoringCenterTable
CloudFormation - CREATE_IN_PROGRESS - AWS::IAM::Role - RPMPostCenterRole
CloudFormation - CREATE_IN_PROGRESS - AWS::DynamoDB::Table - RemotePatientMonitoringPatientTable
CloudFormation - CREATE_IN_PROGRESS - AWS::DynamoDB::Table - RemotePatientMonitoringNurseTable
CloudFormation - CREATE_IN_PROGRESS - AWS::IAM::Role - RPMPatientTableRole
CloudFormation - CREATE_IN_PROGRESS - AWS::DynamoDB::Table - RemotePatientMonitoringTempLoginTable
CloudFormation - CREATE_IN_PROGRESS - AWS::DynamoDB::Table - RemotePatientMonitoringCenterTable
CloudFormation - CREATE_IN_PROGRESS - AWS::IAM::Role - RPMPostAdminLoginRole
CloudFormation - CREATE_IN_PROGRESS - AWS::IAM::Role - RPMPutCenterRole
CloudFormation - CREATE_IN_PROGRESS - AWS::IAM::Role - RPMGetCenterRole
CloudFormation - CREATE_IN_PROGRESS - AWS::IAM::Role - RPMPostCenterRole
CloudFormation - CREATE_IN_PROGRESS - AWS::IAM::Role - RPMGetCentersRole
CloudFormation - CREATE_IN_PROGRESS - AWS::IAM::Role - RPMNurseTableRole
CloudFormation - CREATE_COMPLETE - AWS::IAM::Role - RPMPostCenterRole
CloudFormation - CREATE_COMPLETE - AWS::IAM::Role - RPMPutCenterRole
CloudFormation - CREATE_COMPLETE - AWS::IAM::Role - RPMGetCentersRole
CloudFormation - CREATE_COMPLETE - AWS::IAM::Role - RPMNurseTableRole
CloudFormation - CREATE_COMPLETE - AWS::IAM::Role - RPMGetCenterRole
CloudFormation - CREATE_COMPLETE - AWS::IAM::Role - RPMPostAdminLoginRole
CloudFormation - CREATE_COMPLETE - AWS::IAM::Role - RPMPatientTableRole
CloudFormation - CREATE_COMPLETE - AWS::DynamoDB::Table - RemotePatientMonitoringPatientTable
CloudFormation - CREATE_COMPLETE - AWS::DynamoDB::Table - RemotePatientMonitoringNurseTable
CloudFormation - CREATE_COMPLETE - AWS::DynamoDB::Table - RemotePatientMonitoringCenterTable
CloudFormation - CREATE_COMPLETE - AWS::DynamoDB::Table - RemotePatientMonitoringTempLoginTable
CloudFormation - UPDATE_COMPLETE_CLEANUP_IN_PROGRESS - AWS::CloudFormation::Stack - remote-patient-monitoring-dynamoDb-dev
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


****************************************************************************
Serverless: Update available. Run "npm install serverless@^2.40.0" to update
****************************************************************************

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
Serverless: Creating Stack...
Serverless: Checking Stack create progress...
CloudFormation - CREATE_IN_PROGRESS - AWS::CloudFormation::Stack - remote-patient-monitoring-dev
CloudFormation - CREATE_IN_PROGRESS - AWS::S3::Bucket - ServerlessDeploymentBucket
CloudFormation - CREATE_IN_PROGRESS - AWS::S3::Bucket - ServerlessDeploymentBucket
CloudFormation - CREATE_COMPLETE - AWS::S3::Bucket - ServerlessDeploymentBucket
CloudFormation - CREATE_IN_PROGRESS - AWS::S3::BucketPolicy - ServerlessDeploymentBucketPolicy
CloudFormation - CREATE_IN_PROGRESS - AWS::S3::BucketPolicy - ServerlessDeploymentBucketPolicy
CloudFormation - CREATE_COMPLETE - AWS::S3::BucketPolicy - ServerlessDeploymentBucketPolicy
CloudFormation - CREATE_COMPLETE - AWS::CloudFormation::Stack - remote-patient-monitoring-dev
Serverless: Stack create finished...
Serverless: Uploading CloudFormation file to S3...
Serverless: Uploading artifacts...
Serverless: Uploading service remote-patient-monitoring.zip file to S3 (4.32 MB)...
Serverless: Validating template...
Serverless: Updating Stack...
Serverless: Checking Stack update progress...
CloudFormation - UPDATE_IN_PROGRESS - AWS::CloudFormation::Stack - remote-patient-monitoring-dev
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - PostCenterLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - GetCentersLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - PostPatientLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - PostSendLoginURLPolicyLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - DeleteStatusLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - PostStatusLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - GetNurseLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - PutCenterLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - GetStatusesLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - GetNursesLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - PostNurseLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - PutNurseLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - PostAcceptPolicyLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - PostNurseLoginLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - GetPatientLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - GetPatientsLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - PostPatientLoginLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - PostAdminLoginLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - GetCenterLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - PutPatientLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - PostInitializePatientLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - GetCentersLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - PostCenterLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - GetNursesLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - DeleteStatusLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - PostPatientLogGroup
CloudFormation - CREATE_COMPLETE - AWS::Logs::LogGroup - GetCentersLogGroup
CloudFormation - CREATE_COMPLETE - AWS::Logs::LogGroup - PostCenterLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - PostSendLoginURLPolicyLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - GetCenterLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - PostAdminLoginLogGroup
CloudFormation - CREATE_COMPLETE - AWS::Logs::LogGroup - GetNursesLogGroup
CloudFormation - CREATE_COMPLETE - AWS::Logs::LogGroup - DeleteStatusLogGroup
CloudFormation - CREATE_COMPLETE - AWS::Logs::LogGroup - PostSendLoginURLPolicyLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - GetStatusesLogGroup
CloudFormation - CREATE_COMPLETE - AWS::Logs::LogGroup - PostPatientLogGroup
CloudFormation - CREATE_COMPLETE - AWS::Logs::LogGroup - GetCenterLogGroup
CloudFormation - CREATE_COMPLETE - AWS::Logs::LogGroup - PostAdminLoginLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - PutPatientLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - PostInitializePatientLogGroup
CloudFormation - CREATE_COMPLETE - AWS::Logs::LogGroup - GetStatusesLogGroup
CloudFormation - CREATE_COMPLETE - AWS::Logs::LogGroup - PutPatientLogGroup
CloudFormation - CREATE_COMPLETE - AWS::Logs::LogGroup - PostInitializePatientLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - GetCentersLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - PostCenterLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - GetNursesLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - DeleteStatusLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - PostSendLoginURLPolicyLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - GetCenterLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - PostAdminLoginLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - GetCentersLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - PostPatientLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - GetStatusesLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - PutPatientLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - PostCenterLambdaFunction
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Function - GetCentersLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - PostInitializePatientLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - DeleteStatusLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - GetNursesLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - PostAdminLoginLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - PostSendLoginURLPolicyLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - GetStatusesLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - GetCenterLambdaFunction
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Function - PostCenterLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - PostPatientLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - PutPatientLambdaFunction
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Function - DeleteStatusLambdaFunction
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Function - GetNursesLambdaFunction
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Function - PostAdminLoginLambdaFunction
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Function - PostSendLoginURLPolicyLambdaFunction
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Function - GetStatusesLambdaFunction
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Function - GetCenterLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - PostInitializePatientLambdaFunction
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Function - PostPatientLambdaFunction
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Function - PutPatientLambdaFunction
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Function - PostInitializePatientLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetCentersLambdaVersionTXVaRQ2VnaNdr6RYPsssBl4vFtuZNHFbxMF5CC8o
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostCenterLambdaVersionsqaEO0xpmdyAtKZeQLhr3bPBxpA6fKnCXS5KWfw8k
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetCentersLambdaVersionTXVaRQ2VnaNdr6RYPsssBl4vFtuZNHFbxMF5CC8o
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostSendLoginURLPolicyLambdaVersion9jhyzxoGdg4tdaKlBdOQnnYkuRPfq1rPtTn8AbavY
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetStatusesLambdaVersionpaIMQYN3G4SEzpEyfyaLlM5eBZNgEgfC9GxZxm1s
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostAdminLoginLambdaVersionMSr4cxXN0CXX95wX6DDYz8lLTZzudoFKBwao3Z61k
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetNursesLambdaVersion5qodiDAhryj5qUQjrPxrlUz3upRUsDFdiSSVx15TY
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - DeleteStatusLambdaVersionp3BX1AHtmYKznhdoFq0D5t1Izely7uJ4bpLyGIaJPz4
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostCenterLambdaVersionsqaEO0xpmdyAtKZeQLhr3bPBxpA6fKnCXS5KWfw8k
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - GetCentersLambdaVersionTXVaRQ2VnaNdr6RYPsssBl4vFtuZNHFbxMF5CC8o
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetCenterLambdaVersionXdOQKnXzJV6vUt9w9hVshS4uNk9OattpmwrJ0NJA2Q
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PostCenterLambdaVersionsqaEO0xpmdyAtKZeQLhr3bPBxpA6fKnCXS5KWfw8k
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostSendLoginURLPolicyLambdaVersion9jhyzxoGdg4tdaKlBdOQnnYkuRPfq1rPtTn8AbavY
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetStatusesLambdaVersionpaIMQYN3G4SEzpEyfyaLlM5eBZNgEgfC9GxZxm1s
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostPatientLambdaVersion6TyV3X4bIOKcXvNfRcAWmg1KlLYi9qVPsz7MMZZeg9Q
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostAdminLoginLambdaVersionMSr4cxXN0CXX95wX6DDYz8lLTZzudoFKBwao3Z61k
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - DeleteStatusLambdaVersionp3BX1AHtmYKznhdoFq0D5t1Izely7uJ4bpLyGIaJPz4
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PostSendLoginURLPolicyLambdaVersion9jhyzxoGdg4tdaKlBdOQnnYkuRPfq1rPtTn8AbavY
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetNursesLambdaVersion5qodiDAhryj5qUQjrPxrlUz3upRUsDFdiSSVx15TY
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostInitializePatientLambdaVersionT4FCmdCBFRIGLUAB2J3POhd1plXC0hL0BmP5wi3k
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - GetStatusesLambdaVersionpaIMQYN3G4SEzpEyfyaLlM5eBZNgEgfC9GxZxm1s
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PutPatientLambdaVersionVy6VQ4JbfZGMDi1DDGh2bg0t8ZZD75zZ83SGlls8pc
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetCenterLambdaVersionXdOQKnXzJV6vUt9w9hVshS4uNk9OattpmwrJ0NJA2Q
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PostAdminLoginLambdaVersionMSr4cxXN0CXX95wX6DDYz8lLTZzudoFKBwao3Z61k
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - DeleteStatusLambdaVersionp3BX1AHtmYKznhdoFq0D5t1Izely7uJ4bpLyGIaJPz4
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostPatientLambdaVersion6TyV3X4bIOKcXvNfRcAWmg1KlLYi9qVPsz7MMZZeg9Q
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - GetNursesLambdaVersion5qodiDAhryj5qUQjrPxrlUz3upRUsDFdiSSVx15TY
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PostPatientLambdaVersion6TyV3X4bIOKcXvNfRcAWmg1KlLYi9qVPsz7MMZZeg9Q
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostInitializePatientLambdaVersionT4FCmdCBFRIGLUAB2J3POhd1plXC0hL0BmP5wi3k
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PutPatientLambdaVersionVy6VQ4JbfZGMDi1DDGh2bg0t8ZZD75zZ83SGlls8pc
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - GetCenterLambdaVersionXdOQKnXzJV6vUt9w9hVshS4uNk9OattpmwrJ0NJA2Q
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PostInitializePatientLambdaVersionT4FCmdCBFRIGLUAB2J3POhd1plXC0hL0BmP5wi3k
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PutPatientLambdaVersionVy6VQ4JbfZGMDi1DDGh2bg0t8ZZD75zZ83SGlls8pc
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - PostNurseLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - PostAcceptPolicyLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - PutNurseLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - PostNurseLoginLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - GetNurseLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - PutCenterLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - GetPatientsLogGroup
CloudFormation - CREATE_COMPLETE - AWS::Logs::LogGroup - PostNurseLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - GetPatientLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - PostStatusLogGroup
CloudFormation - CREATE_COMPLETE - AWS::Logs::LogGroup - PostAcceptPolicyLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Logs::LogGroup - PostPatientLoginLogGroup
CloudFormation - CREATE_COMPLETE - AWS::Logs::LogGroup - PutNurseLogGroup
CloudFormation - CREATE_COMPLETE - AWS::Logs::LogGroup - PostNurseLoginLogGroup
CloudFormation - CREATE_COMPLETE - AWS::Logs::LogGroup - GetNurseLogGroup
CloudFormation - CREATE_COMPLETE - AWS::Logs::LogGroup - GetPatientLogGroup
CloudFormation - CREATE_COMPLETE - AWS::Logs::LogGroup - GetPatientsLogGroup
CloudFormation - CREATE_COMPLETE - AWS::Logs::LogGroup - PutCenterLogGroup
CloudFormation - CREATE_COMPLETE - AWS::Logs::LogGroup - PostStatusLogGroup
CloudFormation - CREATE_COMPLETE - AWS::Logs::LogGroup - PostPatientLoginLogGroup
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - PostNurseLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - GetNurseLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - PostAcceptPolicyLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - GetPatientsLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - PostStatusLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - PutCenterLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - PutNurseLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - PostPatientLoginLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - GetPatientLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - PostNurseLoginLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - PostNurseLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - GetNurseLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - PostAcceptPolicyLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - GetPatientsLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - PostStatusLambdaFunction
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Function - PostNurseLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - PutCenterLambdaFunction
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Function - GetNurseLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - PutNurseLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - PostPatientLoginLambdaFunction
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Function - GetPatientsLambdaFunction
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Function - PostAcceptPolicyLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - PostNurseLoginLambdaFunction
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Function - PostStatusLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Function - GetPatientLambdaFunction
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Function - PutCenterLambdaFunction
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Function - PutNurseLambdaFunction
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Function - PostNurseLoginLambdaFunction
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Function - PostPatientLoginLambdaFunction
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Function - GetPatientLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetNurseLambdaVersionEAfWbGVzNrKFvPk2KZky0jPTDom3Z09Vi4xlZLI
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostNurseLambdaVersionqMFptQT7q86DEj2YWNTLvZ1PLop3ZVOIODA5jgRixKk
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostStatusLambdaVersionB2NQteRuUW7RCKU0EcvpnIP7MCwf5EZyx0OFM3U
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostAcceptPolicyLambdaVersionp6PWoDO9Ztr8nNZJdFITyh5wanBvDfUddqVkUVgpFM
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetPatientsLambdaVersionRhbUfJNT01fuj52kBeOvZWfyj7l1nPdLDGNt6Mvpgg
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetNurseLambdaVersionEAfWbGVzNrKFvPk2KZky0jPTDom3Z09Vi4xlZLI
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PutCenterLambdaVersiongRn2TpGE04J9XPKxBpL8YgQGqcErolmOhy59Q389g
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostNurseLambdaVersionqMFptQT7q86DEj2YWNTLvZ1PLop3ZVOIODA5jgRixKk
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostNurseLoginLambdaVersionEcielb9uS4bcJSX4zAId9OlT0UCXx517I4oAPHh8
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - GetNurseLambdaVersionEAfWbGVzNrKFvPk2KZky0jPTDom3Z09Vi4xlZLI
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PutNurseLambdaVersionHSXgjdtsss0ZWR80Ml2jSqgkjCHYSAnmYuVROUSE
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostStatusLambdaVersionB2NQteRuUW7RCKU0EcvpnIP7MCwf5EZyx0OFM3U
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetPatientLambdaVersionhoGSNJ7XTH8X7jcNroYPHKhYchouMwyDnyn10m4fs
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostPatientLoginLambdaVersionbu34APtoojiWz3edzD88ewjvBnRmICD28Lh1Uw1lE
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PostNurseLambdaVersionqMFptQT7q86DEj2YWNTLvZ1PLop3ZVOIODA5jgRixKk
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PutCenterLambdaVersiongRn2TpGE04J9XPKxBpL8YgQGqcErolmOhy59Q389g
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetPatientsLambdaVersionRhbUfJNT01fuj52kBeOvZWfyj7l1nPdLDGNt6Mvpgg
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PostStatusLambdaVersionB2NQteRuUW7RCKU0EcvpnIP7MCwf5EZyx0OFM3U
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostNurseLoginLambdaVersionEcielb9uS4bcJSX4zAId9OlT0UCXx517I4oAPHh8
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PutNurseLambdaVersionHSXgjdtsss0ZWR80Ml2jSqgkjCHYSAnmYuVROUSE
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostAcceptPolicyLambdaVersionp6PWoDO9Ztr8nNZJdFITyh5wanBvDfUddqVkUVgpFM
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PutCenterLambdaVersiongRn2TpGE04J9XPKxBpL8YgQGqcErolmOhy59Q389g
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostPatientLoginLambdaVersionbu34APtoojiWz3edzD88ewjvBnRmICD28Lh1Uw1lE
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - GetPatientsLambdaVersionRhbUfJNT01fuj52kBeOvZWfyj7l1nPdLDGNt6Mvpgg
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PutNurseLambdaVersionHSXgjdtsss0ZWR80Ml2jSqgkjCHYSAnmYuVROUSE
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetPatientLambdaVersionhoGSNJ7XTH8X7jcNroYPHKhYchouMwyDnyn10m4fs
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PostAcceptPolicyLambdaVersionp6PWoDO9Ztr8nNZJdFITyh5wanBvDfUddqVkUVgpFM
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PostPatientLoginLambdaVersionbu34APtoojiWz3edzD88ewjvBnRmICD28Lh1Uw1lE
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PostNurseLoginLambdaVersionEcielb9uS4bcJSX4zAId9OlT0UCXx517I4oAPHh8
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - GetPatientLambdaVersionhoGSNJ7XTH8X7jcNroYPHKhYchouMwyDnyn10m4fs
CloudFormation - UPDATE_COMPLETE_CLEANUP_IN_PROGRESS - AWS::CloudFormation::Stack - remote-patient-monitoring-dev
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
PostNurseLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-postNurse-dev:1
GetNursesLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-getNurses-dev:1
PostSendLoginURLPolicyLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-postSendLoginURL-dev:1
GetPatientLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-getPatient-dev:1
PostAdminLoginLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-postAdminLogin-dev:1
GetCentersLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-getCenters-dev:1
PostInitializePatientLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-postInitializePatient-dev:1
GetStatusesLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-getStatuses-dev:1
PostCenterLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-postCenter-dev:1
DeleteStatusLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-deleteStatus-dev:1
ServerlessDeploymentBucketName: remote-patient-monitorin-serverlessdeploymentbuck-14jejnr0z9jc6
PostStatusLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-postStatus-dev:1
PostPatientLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-postPatient-dev:1
PutCenterLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-putCenter-dev:1
GetCenterLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-getCenter-dev:1
GetPatientsLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-getPatients-dev:1
PostAcceptPolicyLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-postAcceptPolicy-dev:1
PutNurseLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-putNurse-dev:1
PutPatientLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-putPatient-dev:1
GetNurseLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-getNurse-dev:1
PostNurseLoginLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-postNurseLogin-dev:1
PostPatientLoginLambdaFunctionQualifiedArn: arn:aws:lambda:ap-northeast-1:331693148708:function:remote-patient-monitoring-postPatientLogin-dev:1


***********************************************************************************************
Serverless: Announcing Metrics, CI/CD, Secrets and more built into Serverless Framework. Run "serverless login" to activate for free..
***********************************************************************************************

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
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostPatientApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostPatientLoginApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostPatientApiPermission
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - GetCentersLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::S3::Bucket - SwaggerBucket
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostAcceptPolicyApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::UserPool - RPMPatientUserPool
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostNurseApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::UserPool - RPMAdminUserPool
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostSendLoginURLPermission
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - PostCenterLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PutCenterApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - GetNursesApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostStatusApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - GetPatientsApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostInitializePatientApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostNurseLoginApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostAdminLoginApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - GetCentersApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - GettNurseApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - DeleteStatusApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PutPatientApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostPatientLoginApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostAcceptPolicyApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostSendLoginURLPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PutCenterApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - GetCenterApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostInitializePatientApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - GetNursesApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostNurseApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - GetPatientsApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostAdminLoginApiPermission
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - GetNursesLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PutPatientApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - GetStatusesApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - DeleteStatusApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostNurseLoginApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - GettNurseApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PutNurseApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostCenterApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - GetCentersApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostStatusApiPermission
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - GetStatusesLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - GetCenterApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - GettPatientApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - GetStatusesApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PutNurseApiPermission
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - DeleteStatusLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - GettPatientApiPermission
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - GetCenterLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Permission - PostCenterApiPermission
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::UserPool - RPMNurseUserPool
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - GetPatientLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - PutCenterLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::S3::Bucket - SwaggerBucket
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - GetCentersLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - PostCenterLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - GetNursesLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - GetStatusesLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - GetCenterLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - GetPatientLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - DeleteStatusLambdaFunction
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::UserPool - RPMPatientUserPool
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::UserPool - RPMAdminUserPool
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - PutCenterLambdaFunction
CloudFormation - CREATE_COMPLETE - AWS::Cognito::UserPool - RPMPatientUserPool
CloudFormation - CREATE_COMPLETE - AWS::Cognito::UserPool - RPMAdminUserPool
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostCenterLambdaVersionEgA66WnAPij0hEfpmg1dX967EPsofHbLkQBERE8xms
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetCentersLambdaVersionLR5xfrOVmsjvLFFbjFVr8Sn25Zdjy7plqtIYqN6z0
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetNursesLambdaVersionr3nNkWhQMh2zRJdjJzlsq3Zz6mBZogvxWF4GFhh60
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetStatusesLambdaVersionVzUaBbGeAqMUO5DhsbTaUY4fNKh0yUN22EEU5kKHqc
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetCentersLambdaVersionLR5xfrOVmsjvLFFbjFVr8Sn25Zdjy7plqtIYqN6z0
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PostCenterLambdaVersionEgA66WnAPij0hEfpmg1dX967EPsofHbLkQBERE8xms
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetPatientLambdaVersiond0lAOOZhw6inXTgStGpZd00llPgngmgwvXw2vpvcWMc
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetCenterLambdaVersiongwaPypRbbsNfEQwqgrikNqz4RHAJilc0gThSx1K4Q
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetNursesLambdaVersionr3nNkWhQMh2zRJdjJzlsq3Zz6mBZogvxWF4GFhh60
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - DeleteStatusLambdaVersionNEL7Xa79356t9ktb7gA5hvVXutHgqZofy0Y82dyvw
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - GetCentersLambdaVersionLR5xfrOVmsjvLFFbjFVr8Sn25Zdjy7plqtIYqN6z0
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetStatusesLambdaVersionVzUaBbGeAqMUO5DhsbTaUY4fNKh0yUN22EEU5kKHqc
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PostCenterLambdaVersionEgA66WnAPij0hEfpmg1dX967EPsofHbLkQBERE8xms
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - GetNursesLambdaVersionr3nNkWhQMh2zRJdjJzlsq3Zz6mBZogvxWF4GFhh60
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PutCenterLambdaVersion6qG7BLCCG442b9tsIrtz86Xtwl2aJuu04KnwMRxenxY
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetPatientLambdaVersiond0lAOOZhw6inXTgStGpZd00llPgngmgwvXw2vpvcWMc
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::UserPoolDomain - PatientUserPoolDomain
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - GetStatusesLambdaVersionVzUaBbGeAqMUO5DhsbTaUY4fNKh0yUN22EEU5kKHqc
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - DeleteStatusLambdaVersionNEL7Xa79356t9ktb7gA5hvVXutHgqZofy0Y82dyvw
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - GetCenterLambdaVersiongwaPypRbbsNfEQwqgrikNqz4RHAJilc0gThSx1K4Q
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - GetPatientLambdaVersiond0lAOOZhw6inXTgStGpZd00llPgngmgwvXw2vpvcWMc
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::UserPoolDomain - AdminUserPoolDomain
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - GetCenterLambdaVersiongwaPypRbbsNfEQwqgrikNqz4RHAJilc0gThSx1K4Q
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - DeleteStatusLambdaVersionNEL7Xa79356t9ktb7gA5hvVXutHgqZofy0Y82dyvw
CloudFormation - CREATE_IN_PROGRESS - AWS::Lambda::Version - PutCenterLambdaVersion6qG7BLCCG442b9tsIrtz86Xtwl2aJuu04KnwMRxenxY
CloudFormation - CREATE_IN_PROGRESS - AWS::Cognito::UserPool - RPMNurseUserPool
CloudFormation - CREATE_COMPLETE - AWS::Lambda::Version - PutCenterLambdaVersion6qG7BLCCG442b9tsIrtz86Xtwl2aJuu04KnwMRxenxY
CloudFormation - CREATE_COMPLETE - AWS::Cognito::UserPool - RPMNurseUserPool
CloudFormation - CREATE_FAILED - AWS::Cognito::UserPoolDomain - PatientUserPoolDomain
CloudFormation - CREATE_FAILED - AWS::Cognito::UserPoolDomain - AdminUserPoolDomain
CloudFormation - CREATE_FAILED - AWS::Lambda::Permission - PostCenterApiPermission
CloudFormation - CREATE_FAILED - AWS::Lambda::Permission - GetCenterApiPermission
CloudFormation - CREATE_FAILED - AWS::Lambda::Permission - GetPatientsApiPermission
CloudFormation - CREATE_FAILED - AWS::Lambda::Permission - PostSendLoginURLPermission
CloudFormation - CREATE_FAILED - AWS::Lambda::Permission - PostStatusApiPermission
CloudFormation - CREATE_FAILED - AWS::Lambda::Permission - PutCenterApiPermission
CloudFormation - CREATE_FAILED - AWS::Lambda::Permission - DeleteStatusApiPermission
CloudFormation - CREATE_FAILED - AWS::Lambda::Permission - PostInitializePatientApiPermission
CloudFormation - CREATE_FAILED - AWS::Lambda::Permission - GettPatientApiPermission
CloudFormation - CREATE_FAILED - AWS::Lambda::Permission - GetNursesApiPermission
CloudFormation - CREATE_FAILED - AWS::Lambda::Permission - PostPatientApiPermission
CloudFormation - CREATE_FAILED - AWS::Lambda::Permission - PutPatientApiPermission
CloudFormation - CREATE_FAILED - AWS::Lambda::Permission - PostAdminLoginApiPermission
CloudFormation - CREATE_FAILED - AWS::Lambda::Permission - GetStatusesApiPermission
CloudFormation - CREATE_FAILED - AWS::Lambda::Permission - GetCentersApiPermission
CloudFormation - CREATE_FAILED - AWS::Lambda::Permission - PutNurseApiPermission
CloudFormation - CREATE_FAILED - AWS::Lambda::Permission - GettNurseApiPermission
CloudFormation - CREATE_FAILED - AWS::Lambda::Permission - PostPatientLoginApiPermission
CloudFormation - CREATE_FAILED - AWS::Lambda::Permission - PostAcceptPolicyApiPermission
CloudFormation - CREATE_FAILED - AWS::Lambda::Permission - PostNurseLoginApiPermission
CloudFormation - CREATE_FAILED - AWS::S3::Bucket - SwaggerBucket
CloudFormation - CREATE_FAILED - AWS::Lambda::Permission - PostNurseApiPermission
CloudFormation - UPDATE_ROLLBACK_IN_PROGRESS - AWS::CloudFormation::Stack - remote-patient-monitoring-dev
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - DeleteStatusLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - PostCenterLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - GetCenterLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - GetNursesLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - GetCentersLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - PutCenterLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - GetPatientLambdaFunction
CloudFormation - UPDATE_IN_PROGRESS - AWS::Lambda::Function - GetStatusesLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - DeleteStatusLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - PostCenterLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - GetCentersLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - GetCenterLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - GetStatusesLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - GetNursesLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - GetPatientLambdaFunction
CloudFormation - UPDATE_COMPLETE - AWS::Lambda::Function - PutCenterLambdaFunction
CloudFormation - UPDATE_ROLLBACK_COMPLETE_CLEANUP_IN_PROGRESS - AWS::CloudFormation::Stack - remote-patient-monitoring-dev
CloudFormation - DELETE_IN_PROGRESS - AWS::Lambda::Permission - PutCenterApiPermission
CloudFormation - DELETE_IN_PROGRESS - AWS::Lambda::Permission - PostNurseApiPermission
CloudFormation - DELETE_IN_PROGRESS - AWS::Lambda::Permission - GetStatusesApiPermission
CloudFormation - DELETE_IN_PROGRESS - AWS::Lambda::Permission - PostAdminLoginApiPermission
CloudFormation - DELETE_IN_PROGRESS - AWS::S3::Bucket - SwaggerBucket
CloudFormation - DELETE_IN_PROGRESS - AWS::Lambda::Permission - PutNurseApiPermission
CloudFormation - DELETE_IN_PROGRESS - AWS::Lambda::Permission - PutPatientApiPermission
CloudFormation - DELETE_IN_PROGRESS - AWS::Lambda::Permission - GettNurseApiPermission
CloudFormation - DELETE_IN_PROGRESS - AWS::Lambda::Permission - GetCentersApiPermission
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - GetStatusesLambdaVersionVzUaBbGeAqMUO5DhsbTaUY4fNKh0yUN22EEU5kKHqc
CloudFormation - DELETE_IN_PROGRESS - AWS::Lambda::Permission - GetNursesApiPermission
CloudFormation - DELETE_IN_PROGRESS - AWS::Lambda::Permission - PostNurseLoginApiPermission
CloudFormation - DELETE_IN_PROGRESS - AWS::Lambda::Permission - PostAcceptPolicyApiPermission
CloudFormation - DELETE_IN_PROGRESS - AWS::Cognito::UserPool - RPMNurseUserPool
CloudFormation - DELETE_COMPLETE - AWS::Cognito::UserPoolDomain - AdminUserPoolDomain
CloudFormation - DELETE_IN_PROGRESS - AWS::Lambda::Permission - PostCenterApiPermission
CloudFormation - DELETE_IN_PROGRESS - AWS::Lambda::Permission - PostInitializePatientApiPermission
CloudFormation - DELETE_IN_PROGRESS - AWS::Lambda::Permission - DeleteStatusApiPermission
CloudFormation - DELETE_IN_PROGRESS - AWS::Lambda::Permission - PostSendLoginURLPermission
CloudFormation - DELETE_IN_PROGRESS - AWS::Lambda::Permission - GetPatientsApiPermission
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - GetNursesLambdaVersionr3nNkWhQMh2zRJdjJzlsq3Zz6mBZogvxWF4GFhh60
CloudFormation - DELETE_IN_PROGRESS - AWS::Lambda::Permission - PostPatientApiPermission
CloudFormation - DELETE_IN_PROGRESS - AWS::Lambda::Permission - PostStatusApiPermission
CloudFormation - DELETE_IN_PROGRESS - AWS::Lambda::Permission - GetCenterApiPermission
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - GetPatientLambdaVersiond0lAOOZhw6inXTgStGpZd00llPgngmgwvXw2vpvcWMc
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - DeleteStatusLambdaVersionNEL7Xa79356t9ktb7gA5hvVXutHgqZofy0Y82dyvw
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - GetCentersLambdaVersionLR5xfrOVmsjvLFFbjFVr8Sn25Zdjy7plqtIYqN6z0
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - PostCenterLambdaVersionEgA66WnAPij0hEfpmg1dX967EPsofHbLkQBERE8xms
CloudFormation - DELETE_IN_PROGRESS - AWS::Lambda::Permission - GettPatientApiPermission
CloudFormation - DELETE_IN_PROGRESS - AWS::Lambda::Permission - PostPatientLoginApiPermission
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - PutCenterLambdaVersion6qG7BLCCG442b9tsIrtz86Xtwl2aJuu04KnwMRxenxY
CloudFormation - DELETE_SKIPPED - AWS::Lambda::Version - GetCenterLambdaVersiongwaPypRbbsNfEQwqgrikNqz4RHAJilc0gThSx1K4Q
CloudFormation - DELETE_COMPLETE - AWS::Cognito::UserPoolDomain - PatientUserPoolDomain
CloudFormation - DELETE_IN_PROGRESS - AWS::Cognito::UserPool - RPMAdminUserPool
CloudFormation - DELETE_COMPLETE - AWS::S3::Bucket - SwaggerBucket
CloudFormation - DELETE_IN_PROGRESS - AWS::Cognito::UserPool - RPMPatientUserPool
CloudFormation - DELETE_COMPLETE - AWS::Cognito::UserPool - RPMNurseUserPool
CloudFormation - DELETE_COMPLETE - AWS::Cognito::UserPool - RPMAdminUserPool
CloudFormation - DELETE_COMPLETE - AWS::Cognito::UserPool - RPMPatientUserPool
CloudFormation - DELETE_COMPLETE - AWS::Lambda::Permission - PostAdminLoginApiPermission
CloudFormation - DELETE_COMPLETE - AWS::Lambda::Permission - PutCenterApiPermission
CloudFormation - DELETE_COMPLETE - AWS::Lambda::Permission - PutPatientApiPermission
CloudFormation - DELETE_COMPLETE - AWS::Lambda::Permission - GetStatusesApiPermission
CloudFormation - DELETE_COMPLETE - AWS::Lambda::Permission - PutNurseApiPermission
CloudFormation - DELETE_COMPLETE - AWS::Lambda::Permission - GettNurseApiPermission
CloudFormation - DELETE_COMPLETE - AWS::Lambda::Permission - PostNurseApiPermission
CloudFormation - DELETE_COMPLETE - AWS::Lambda::Permission - GetCentersApiPermission
CloudFormation - DELETE_COMPLETE - AWS::Lambda::Permission - GetNursesApiPermission
CloudFormation - DELETE_COMPLETE - AWS::Lambda::Permission - PostNurseLoginApiPermission
CloudFormation - DELETE_COMPLETE - AWS::Lambda::Permission - PostSendLoginURLPermission
CloudFormation - DELETE_COMPLETE - AWS::Lambda::Permission - PostStatusApiPermission
CloudFormation - DELETE_COMPLETE - AWS::Lambda::Permission - GetCenterApiPermission
CloudFormation - DELETE_COMPLETE - AWS::Lambda::Permission - GetPatientsApiPermission
CloudFormation - DELETE_COMPLETE - AWS::Lambda::Permission - PostInitializePatientApiPermission
CloudFormation - DELETE_COMPLETE - AWS::Lambda::Permission - PostPatientApiPermission
CloudFormation - DELETE_COMPLETE - AWS::Lambda::Permission - PostAcceptPolicyApiPermission
CloudFormation - DELETE_COMPLETE - AWS::Lambda::Permission - PostPatientLoginApiPermission
CloudFormation - DELETE_COMPLETE - AWS::Lambda::Permission - PostCenterApiPermission
CloudFormation - DELETE_COMPLETE - AWS::Lambda::Permission - GettPatientApiPermission
CloudFormation - DELETE_COMPLETE - AWS::Lambda::Permission - DeleteStatusApiPermission
CloudFormation - UPDATE_ROLLBACK_COMPLETE - AWS::CloudFormation::Stack - remote-patient-monitoring-dev
Serverless: Operation failed!
Serverless: View the full error output: https://ap-northeast-1.console.aws.amazon.com/cloudformation/home?region=ap-northeast-1#/stack/detail?stackId=arn%3Aaws%3Acloudformation%3Aap-northeast-1%3A331693148708%3Astack%2Fremote-patient-monitoring-dev%2Fe2fe0c20-aef6-11eb-999c-061d271b7a1f

  Serverless Error ---------------------------------------

  An error occurred: PatientUserPoolDomain - Domain already associated with another user pool. (Service: AWSCognitoIdentityProviderService; Status Code: 400; Error Code: InvalidParameterException; Request ID: 57bec6c7-8d43-4044-8140-c262e9bfa788; Proxy: null).

  Get Support --------------------------------------------
     Docs:          docs.serverless.com
     Bugs:          github.com/serverless/serverless/issues
     Issues:        forum.serverless.com

  Your Environment Information ---------------------------
     Operating System:          linux
     Node Version:              12.22.1
     Framework Version:         2.16.1 (local)
     Plugin Version:            4.3.0
     SDK Version:               2.3.2
     Components Version:        3.4.3

user1@ubuntu:~/remote-patient-monitoring-api/config$
```

ここまでのメモ：deploy実行時に以下の個所でCREATE_FAILEDになる
```
CloudFormation - CREATE_FAILED - AWS::Cognito::UserPoolDomain - PatientUserPoolDomain
CloudFormation - CREATE_FAILED - AWS::Cognito::UserPoolDomain - AdminUserPoolDomain
CloudFormation - CREATE_FAILED - AWS::Lambda::Permission - PostCenterApiPermission
CloudFormation - CREATE_FAILED - AWS::Lambda::Permission - GetCenterApiPermission
```

Domainが重複しているっぽい。`dev.json`を修正していないからかも。
```
  Serverless Error ---------------------------------------

  An error occurred: PatientUserPoolDomain - Domain already associated with another user pool. (Service: AWSCognitoIdentityProviderService; Status Code: 400; Error Code: InvalidParameterException; Request ID: 57bec6c7-8d43-4044-8140-c262e9bfa788; Proxy: null).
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