Welcome to the deploy-1box-vsan wiki!  
ネステッド vSAN ラボを構築するための工夫

## 想定環境

* vSphere 7.0 - 8.0
* PowerCLI 13.x
* Windows 10 (PowerShell 5.1) / PowerShell Core 7.4 / Linux (Docker vmware/powerclicore)
* ハードウェアは、Intel NUC 1台から（CPU: Core i5、SSD: 500GB 程度～）

## 実行方法

* [環境準備](https://github.com/gowatana/deploy-1box-vsan/wiki/Base-Setup)
* [vSAN クラスタのセットアップ](https://github.com/gowatana/deploy-1box-vsan/wiki/vSAN-Setup)
* [vSAN クラスタのセットアップ (Linux 版)](https://github.com/gowatana/deploy-1box-vsan/wiki/vSAN-Setup-from-Linux)
* [vSAN クラスタの削除](https://github.com/gowatana/deploy-1box-vsan/wiki/Destroy-vSAN)

説明[ブログ](https://github.com/gowatana/deploy-1box-vsan/wiki/Blogs)はこちら。

***
自動化ツールのイメージ
![vSAN-Lab-Image](./images/vsan-deploy-tool-image.png)
VM テンプレートのクローン
![ESXi-VM-Clone-Image](./images/esxi-vm-template.png)