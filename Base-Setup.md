# 環境準備

## vcsa-deploy での VCSA デプロイ

CLI で VCSA をデプロイする。
* PowerShell で実行。（cmd でも可）
* コマンドラインの例は、ISOマウントが F: ドライブ。
* .json ファイルのパスは適宜変更する。
* JSON は VCSA65 でも利用できる形式で記載。

```
PS> F:/vcsa-cli-installer/win32/vcsa-deploy.exe install `
--no-esx-ssl-verify --accept-eula --precheck-only `
./deploy-1box-vsan/setup/lab-vcsa-67u3.json

PS> F:\vcsa-cli-installer\win32\vcsa-deploy.exe install `
--no-esx-ssl-verify --accept-eula `
./deploy-1box-vsan/setup/lab-vcsa-67u3.json
```

## PowerCLIでのVCへの接続

例での 192.168.1.30 は VCSA。

```
PowerCLI> cd ./deploy-1box-vsan
PowerCLI> Connect-VIServer 192.168.1.30 -User administrator@vsphere.local -Password VMware1! -Force
```

## VCインベントリの準備

設定情報は config_Base-ESXi.ps1 ファイルに記載する。

```
PowerCLI> cd ./setup/
PowerCLI> ./step_1_create-base-inventory.ps1 ./config_Base-ESXi.ps1
```

ポートグループの作成

```
PowerCLI> ./step_2_create-nested-pg.ps1 ./config_Base-ESXi.ps1
```

ESXi VM の作成

```
PowerCLI> ./step_3_create-esxi-vm.ps1 ./config_Base-ESXi.ps1
PowerCLI> cd ..
```
