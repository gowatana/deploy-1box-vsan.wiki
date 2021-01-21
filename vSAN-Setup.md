# vSAN Cluster

ラボ環境にあわせて、設定情報を記載した conf_lab-vc-01_vsan-cluster-01_Hybrid.ps1 のようなファイルを作成。

* $args[0]: デプロイする vSAN クラスタのパラメータ ファイル
  * 例: ./configs/cluster/conf_lab-vc-01_vsan-cluster-01_Hybrid.ps1
  * このファイルから、他のパラメータ ファイルも読み込む。
* $args[0]: セットアップは create。（pretest / create /delete を指定可能)

前提環境の確認。

```
PowerCLI> cd ./deploy-1box-vsan/
PowerCLI> ./lab_setup.ps1 ./configs/cluster/conf_lab-vc-01_vsan-cluster-01_Hybrid.ps1 pretest
```

ネステッド vSphere / vSAN クラスタの作成。

```
PowerCLI> ./lab_setup.ps1 ./configs/cluster/conf_lab-vc-01_vsan-cluster-01_Hybrid.ps1 create
```

# 2-Node vSAN (WTS) の例

* 事前に Witness VA の .ova ファイルをデプロイしておく。
* Witness VA のクローン / ネットワーク設定 / VC 登録が実行される。
* 2-Node vSAN が WTS 構成でセットアップされる。

```
PowerCLI> cd ./deploy-1box-vsan/
PowerCLI> ./setup_vSAN-Cluster.ps1 ./configs/cluster/conf_lab-vc-01_vsan-cluster-04-WTS.ps1 create
```
