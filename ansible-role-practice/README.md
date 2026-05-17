# ansible-role-practice

## 概要

Ansibleを用いた構成管理の学習用プロジェクトです。

Role・template・handlers・inventory・group_vars を使用し、
nginx設定ファイル生成およびLinuxユーザ作成を自動化しました。

Ansibleの基本構成から、Role分割・変数管理・変更検知（handler）までを学習しています。

---

# 学習内容

- Ansible Role
- template module
- handlers
- inventory
- group_vars
- become
- user module
- 冪等性（idempotency）

---

# ディレクトリ構成

```text
ansible-role-practice/
├── group_vars/
│   └── web.yml
├── inventory.ini
├── playbook.yml
└── roles/
    ├── nginx/
    │   ├── handlers/
    │   │   └── main.yml
    │   ├── tasks/
    │   │   └── main.yml
    │   ├── templates/
    │   │   └── nginx.conf.j2
    │   └── vars/
    │       └── main.yml
    │
    └── user/
        └── tasks/
            └── main.yml
```

---

# 実施内容

## nginx Role

### template module を使用した設定ファイル生成

`nginx.conf.j2` を template module で `/tmp/nginx.conf` に配布。

### group_vars を使用した変数管理

```yaml
nginx_port: 9999
```

変数を group_vars/web.yml で管理。

### handlers による変更検知

設定ファイル変更時のみ handler を実行。

```yaml
notify:
  - restart nginx
```

変更がない場合は handler が実行されないことを確認。

---

## user Role

### Linuxユーザ作成

```yaml
- name: appuser 作成
  user:
    name: appuser
    state: present
```

Ansibleの user module を使用して Linux ユーザを作成。

### become による権限昇格

```yaml
become: yes
```

sudo 権限を利用してユーザ作成を実施。

---

# 実行コマンド

```bash
ansible-playbook -i inventory.ini playbook.yml --ask-become-pass
```

---

# 確認内容

## nginx.conf生成確認

```bash
cat /tmp/nginx.conf
```

出力例：

```text
server {
    listen 9999;

    location / {
        return 200 'Hello Ansible Template';
    }
}
```

---

## Linuxユーザ確認

```bash
cat /etc/passwd | grep appuser
```

出力例：

```text
appuser:x:1001:1001::/home/appuser:/bin/sh
```

---

# 学んだこと

- Roleによる責務分離
- templateによる設定ファイル管理
- handlersによる変更検知
- inventory/group_varsによる環境管理
- becomeを利用した権限昇格
- 冪等性（同じ状態なら変更しない）の重要性

---

# 今後の学習予定

- Docker Role 作成
- 複数Host管理
- host_vars
- AWX
- Kubernetes自動化
- CI/CD連携
