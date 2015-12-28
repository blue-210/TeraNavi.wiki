　**最初にVagrantとVirtualBoxをインストールしてください**
* Vagrant [ダウンロードはこちら](https://releases.hashicorp.com/vagrant/1.7.4/vagrant_1.7.4.msi)
* VirtualBox version5.0.10 r104061 [ダウンロードはこちら](https://www.virtualbox.org/wiki/Downloads)

Vagrantは仮想環境の構築と開発・テスト環境の構築をまとめておこなってくれるツールです。（VirtualBoxを内部的に使っています)

    ・仮想環境を立ち上げる→vagrant up --provision
    ・仮想環境のいろいろな設定をやりなおす→vagrant provision
    ・仮想環境を停止する→vagrant halt
    ・仮想環境をぶっ壊す→vagrant destroy ※なお、もう一回vagrant upすればきれいな環境をつくってくれます。
