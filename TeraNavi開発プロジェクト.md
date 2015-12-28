# ローカル仮想環境でのビルド手順

1. 古いVagrantfileを使って仮想環境を立ち上げている場合、リポジトリから最新のものをコピーしておく
2. 仮想環境を立ち上げる（コードを書く前に立ち上げておくことをおすすめします）
3. コードを書く
4. Teratermを使って仮想環境にログイン後、以下の操作を行う
 * `cd /vagrant_data/TeraNavi`
 *` mvn clean package`や`mvn test`など。
 * もう1つ接続して別タブで以下のコマンドを入力
 * `sudo tail -f -n 100 /usr/lib/tomcat7/logs/catalina.out` （WindowsでいつもみてるログをCentOS上でも見られます）

## Vagrantの共有フォルダについて
* Vagrantには共有フォルダ機能があり、Windows上のC:\GitHub\TeraNaviと仮想マシン上の/vagrant_data/TeraNaviが自動でシンクされています。
* したがって、Windows上でコードなどを編集→仮想マシン上でビルド、といったことが可能になります。

**Windows上でビルドするとtargetフォルダ関連でいろいろめんどくさいこと（コンフリクトとか）が発生するのでやめましょう！！**

*「いや、もう遅いんだけど・・・」という人は、
 1. GitHub DeskTopアプリでTeraNaviリポジトリを選択
 2. 右クリック→Open in Git shell
 3. 以下のコマンドを入力
 4. `git clean -x`
