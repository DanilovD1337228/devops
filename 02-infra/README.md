# 02-infra: сервер как код

Один VPS на Ubuntu 24.04. Плейбук Ansible приводит его из состояния «чистая
система» в состояние «nginx проксирует приложение, наружу открыты только 22 и
80, доступ по ключу». Второй раз настраивать сервер руками мне было лень,
поэтому всё, что делал в консоли, перенёс в задачи. Повторный прогон
заканчивается `changed=0`.

## Что настраивает

- базовые пакеты: curl, htop, nano, wget, обновление кеша apt
- пользователь `deploy`: ключ из `~/.ssh/id_ed25519.pub`, sudo без пароля
  (`community.general.sudoers`), группа `docker`
- sshd: `PasswordAuthentication no`, `PermitRootLogin no`; конфиг проверяется
  через `sshd -t` перед записью, после изменения рестарт
- ufw: правила 22/80/443 циклом по списку, затем `state: enabled`
- nginx: пакет, шаблон `lab.conf`, симлинк в `sites-enabled`, дефолтный сайт
  удаляется, конфиг перечитывается через handler
- docker: `docker.io`, `docker-compose-v2`, `docker-buildx`, сервис enabled
- приложение из `01-docker/hello-nginx`: каталог, копирование файлов, `.env`
  из шаблона (пароль из vault), запуск через compose

Наружу слушает только nginx на 80, приложение — на `127.0.0.1:8080`. Docker
публикует порты в обход ufw, поэтому порт приложения привязан к loopback.

## Как запустить

Нужен Ansible и доступ по SSH на сервер.

1. `cp inventory.example.ini inventory.ini` и вписать адрес. Сам `inventory.ini`
   лежит в `.gitignore`: в нём адреса конкретных машин.
2. Пароль postgres хранится в `group_vars/lab/vault.yml` зашифрованным. Для
   запуска нужен пароль vault — интерактивно или файлом:
   `printf '%s' 'пароль' > ~/.vault_pass && chmod 600 ~/.vault_pass`.
3. Запуск:

   ```bash
   ansible-playbook -i inventory.ini site.yml -K --ask-vault-pass
   ```

   `-K` спрашивает sudo-пароль пользователя из инвентаря. Под `deploy` (sudo
   без пароля) `-K` не нужен, а пароль vault можно отдать переменной:
   `ANSIBLE_VAULT_PASSWORD_FILE=~/.vault_pass`.

Проверка после прогона:

```bash
curl -s 127.0.0.1 | head -5                     # страница из контейнера
cd /var/www/lab/app && sudo docker compose ps   # четыре сервиса, db healthy
```

Второй прогон подряд должен дать `changed=0`.

## Как устроено

```
site.yml                    задачи по порядку, become: true
ansible.cfg                 ускорение: pipelining, ControlPersist, кеш фактов
inventory.example.ini       шаблон инвентаря
group_vars/all.yml          порт, домен, путь сайта, имя и база postgres
group_vars/lab/vault.yml    пароль postgres, зашифрован ansible-vault
tasks/common.yml            apt и базовые пакеты
tasks/users.yml             пользователь deploy и sudoers
tasks/ssh.yml               ключ, конфиг sshd с validate
tasks/firewall.yml          ufw и правила
tasks/nginx.yml             пакет, конфиг, симлинк, дефолтный сайт
tasks/docker.yml            docker, compose, buildx, группа
tasks/app.yml               деплой приложения из 01-docker
templates/site.conf.j2      server-блок с proxy_pass
templates/env.j2            .env для compose
handlers/main.yml           рестарт ssh, reload nginx
```

Первый прогон шёл 2 минуты 11 секунд. Время уходило на новое SSH-соединение к
серверу для каждой задачи. С `pipelining` и `ControlPersist` в `ansible.cfg`
прогон занимает около 43 секунд.

## Грабли

- Файл в `group_vars/`, имя которого не совпадает с именем группы, Ansible
  просто не загружает. `vault.yml` рядом с `all.yml` не подхватывался,
  переменная была undefined, при этом `ansible-vault view` файл открывал.
  Теперь он лежит в `group_vars/lab/vault.yml`, потому что хост в группе `lab`.
- `nginx -T` показывает конфиг с диска, а не тот, что загружен в память. После
  упавшего прогона шаблон на диске уже был новый, хендлер не сработал, и nginx
  продолжал отдавать старую статику. Проверять только `curl`.
- `build: always` в `docker_compose_v2` пересобирает образ на каждом прогоне,
  поэтому задача всегда `changed`. Нужен `build: policy`.
- `password_hash('sha512')` без соли даёт новый хеш на каждом прогоне, и задача
  `user` каждый раз переписывает `/etc/shadow`. Пользователю с доступом по
  ключу пароль не нужен.
- В `docker.io` из Ubuntu нет плагина buildx, compose ругается на Bake и
  откатывается на старый сборщик. Лечится пакетом `docker-buildx`.
