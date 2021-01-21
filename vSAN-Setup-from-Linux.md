# 実行環境

## PowerCLI の実行環境

OS

```
root@vm01 [ ~ ]# cat /etc/photon-release
VMware Photon OS 3.0
PHOTON_BUILD_NUMBER=26156e2
```

カレント ディレクトリ

```
root@vm01 [ ~ ]# pwd
/root
```

Docker の起動

```
root@vm01 [ ~ ]# systemctl enable docker
root@vm01 [ ~ ]# systemctl start docker
```

スクリプトの取得

```
root@vm01 [ ~ ]# tdnf install -y git
root@vm01 [ ~ ]# git clone https://github.com/gowatana/deploy-1box-vsan.git
```

PowerCLI の起動

```
root@vm01 [ ~ ]# docker run -it --rm -v /root/deploy-1box-vsan:/deploy-1box-vsan -w /deploy-1box-vsan vmware/powerclicore
PowerShell 6.2.3
Copyright (c) Microsoft Corporation. All rights reserved.

https://aka.ms/pscore6-docs
Type 'help' to get help.

PS /deploy-1box-vsan>
```

## PowerCLI

バージョン

```
PS /deploy-1box-vsan> Get-Module -ListAvailable VMware.PowerCLI | select Version

Version
-------
11.5.0.14912921

```

クラスタの作成

```
PS /deploy-1box-vsan> ./lab_setup.ps1 ./configs/cluster/conf_lab-vc-01_vsan-cluster-01_Hybrid.ps1 pretest
PS /deploy-1box-vsan> ./lab_setup.ps1 ./configs/cluster/conf_lab-vc-01_vsan-cluster-01_Hybrid.ps1 create
```
