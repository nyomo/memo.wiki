
## rootのパスワードを変える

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

### rootの初期パスワードの変更はansibleのmysql_userからだと期限切れと言われるので

```
mysql -u root -p'{{ mysqld_root_init_pass.stdout }}' --connect-expired-password -e "set password for root@'localhost'=password('{{ mysql_root_password }}');"
```

### パスワードの難しさチェックに通らなかった場合
```
fatal: [docker]: FAILED! => {"changed": true, "cmd": "mysql -u root -p'*YY&8(vaaY*g' --connect-expired-password -e \"set password for root@'localhost'=password('hogehoge');\"\n", "delta": "0:00:00.202041", "end": "2021-09-23 04:45:20.046665", "msg": "non-zero return code", "rc": 1, "start": "2021-09-23 04:45:19.844624", "stderr": "mysql: [Warning] Using a password on the command line interface can be insecure.\nERROR 1819 (HY000) at line 1: Your password does not satisfy the current policy requirements", "stderr_lines": ["mysql: [Warning] Using a password on the command line interface can be insecure.", "ERROR 1819 (HY000) at line 1: Your password does not satisfy the current policy requirements"], "stdout": "", "stdout_lines": []}
```

### パスワードがすでに変更済みだった場合
```
fatal: [docker]: FAILED! => {"changed": true, "cmd": "mysql -u root -p'*YY&8(vaaY*g' --connect-expired-password -e \"set password for root@'localhost'=password('hogehoge');\"\n", "delta": "0:00:00.212633", "end": "2021-09-23 04:50:23.894588", "msg": "non-zero return code", "rc": 1, "start": "2021-09-23 04:50:23.681955", "stderr": "mysql: [Warning] Using a password on the command line interface can be insecure.\nERROR 1045 (28000): Access denied for user 'root'@'localhost' (using password: YES)", "stderr_lines": ["mysql: [Warning] Using a password on the command line interface can be insecure.", "ERROR 1045 (28000): Access denied for user 'root'@'localhost' (using password: YES)"], "stdout": "", "stdout_lines": []}
```


## Dockerで起動する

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
