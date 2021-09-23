
### rootのパスワードを変える

rootの初期パスワードが初回起動時に勝手に作られるのでログからそれを探してくる
```
cat /var/log/mysqld.log | grep 'temporary password is generated for root'|tail -1 |cut -d '@' -f 2|cut -d ' ' -f 2
```
こう？

ansibleでこうすると
```
- name: get mysql initial root password
  shell: cat /var/log/mysqld.log | grep 'temporary password is generated for root'|tail -1 |cut -d '@' -f 2|cut -d ' ' -f 2
  register: mysqld_root_init_pass
  changed_when: no
- name: debug
  debug: var=mysqld_root_init_pass
```
mysqld_root_init_pass.stdoutに初期パスワードが入ってる

### Dockerで起動する

AnsibleでMySQL5.7をインストールする奴をMoleculeで動作チェックしたいけどDockerだからsystemdが動かない

systemdでmysqlを起動させる為のファイル探し
`repoquery --list mysql-community-server | systemd`

/usr/lib/systemd/system/mysqld.service っぽい

雑に ExecStartのコマンドを実行したら怒られた

```
/usr/sbin/mysqld --daemonize --pid-file=/var/run/mysqld/mysqld.pid 
2021-09-23T02:29:37.998292Z 0 [Warning] TIMESTAMP with implicit DEFAULT value is deprecated. Please use --explicit_defaults_for_timestamp server option (see documentation for more details).
2021-09-23T02:29:37.999061Z 0 [Note] /usr/sbin/mysqld (mysqld 5.7.35) starting as process 353 ...
2021-09-23T02:29:38.011087Z 0 [ERROR] Fatal error: Please read "Security" section of the manual to find out how to run mysqld as root!

2021-09-23T02:29:38.011123Z 0 [ERROR] Aborting

2021-09-23T02:29:38.011152Z 0 [Note] Binlog end
2021-09-23T02:29:38.012213Z 0 [Note] /usr/sbin/mysqld: Shutdown complete

Initialization of mysqld failed: 0
```

- rootで実行するな
- `--explicit_defaults_for_timestamp` オプションを使え

あと、mysqld.serviceを良く見たら `ExecStartPre=/usr/bin/mysqld_pre_systemd` って書いてあったのでまずはこれを実行しないと駄目そうだった
https://qiita.com/shimacpyon/items/50d9a688f88db416d518 がわかりやすかった

1. `/usr/bin/mysqld_pre_systemd`
1. `sudo -u mysql /usr/sbin/mysqld --daemonize --pid-file=/var/run/mysqld/mysqld.pid --explicit_defaults_for_timestamp`

かな
