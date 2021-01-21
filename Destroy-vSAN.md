ネステッド vSphere / vSAN クラスタの削除

* vSAN セットアップ時に指定したパラメータ ファイルを、削除でも使用する。
* vSAN クラスタ ～ ESXi VM まで削除。
* Witness Host は vCenter インベントリから削除して、Witness VA はディスクから削除する。

```
PowerCLI> cd ./deploy-1box-vsan/
PowerCLI> ./lab_setup.ps1 ./configs/cluster/conf_lab-vc-01_vsan-cluster-01_Hybrid.ps1 delete
```
