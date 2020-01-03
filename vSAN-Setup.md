# vSAN Cluster

ラボ環境にあわせて、設定情報を config_vSAN-Cluster-01.ps1 のようなファイルを作成。

* $args[0]: デプロイ先ラボ環境のパラメータ ファイル
  * 例: ./configs/base-env/env_home-lab-01.ps1
* $args[1]: デプロイする vSAN クラスタのパラメータ ファイル
  * 例: ./configs/cluster/conf_vSAN-Cluster-01_Hybrid.ps1

```
PowerCLI> ./setup_vSAN-Cluster.ps1 ./configs/base-env/env_home-lab-01.ps1 ./configs/cluster/conf_vSAN-Cluster-01_Hybrid.ps1
```

or

```
PowerCLI> ./setup_vSAN-Cluster.ps1 ./configs/base-env/env_home-lab-01.ps1 ./configs/cluster/conf_vSAN-Cluster-02_AllFlash.ps1
```

# vSAN Witness VA and 2-Node vSAN

* 事前に Witness VA の .ova ファイルをデプロイしておく。
* Witness VA のクローン / ネットワーク設定 / VC 登録が実行される。
* 2-Node vSAN が WTS 構成でセットアップされる。

```
PowerCLI> cd ./deploy-1box-vsan/
PowerCLI> ./setup_vSAN-Cluster.ps1 ./configs/base-env/env_home-lab-01.ps1 ./configs/cluster/conf_vSAN-Cluster-04_WTS.ps1
```

# vSAN Witness VA Only

* 事前に Witness VA の .ova ファイルをデプロイしておく。
* Witness VA のクローン / ネットワーク設定 / VC 登録が実行される。
* ストレッチクラスタ作成時に、監視ホストとしてこの Witness VA を指定する。

```
PowerCLI> cd ./deploy-1box-vsan/
PowerCLI> ./setup_vSAN-Cluster.ps1 ./configs/base-env/env_home-lab-01.ps1 ./configs/witness/conf_Witness-VA_192.168.1.37.ps1
```
