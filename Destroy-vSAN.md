vSAN ラボの初期化

* vSAN セットアップ時のコンフィグ ファイルを、初期化でも使用する。
* vSAN クラスタ ～ ESXi VM まで削除。
* Witness Host は vCenter インベントリから削除する。
* Witness VA もディスクから削除する。

```
PowerCLI> cd ./deploy-1box-vsan/
PowerCLI> ./lab_setup.ps1 ./configs/cluster/conf_lab-vc-01_vsan-cluster-01_Hybrid.ps1 delete
```
