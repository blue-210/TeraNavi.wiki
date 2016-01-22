# 手順

1. いつものようにmasterから最新のを引っ張ってきます。
2. Vagrantfileを更新します。
3. TeraNaviAdminをローカルにクローンしてきます。（C:\GitHub\TeraNaviAdmin)
3. vagrant reloadします。
4. vagrant provisionします。
5. TeraNaviAdminにcdして、mvn packageします。
6. http://192.168.33.10/TeraNaviAdmin/indexにアクセス！