# devops-course-2026

Учебный Ansible-проект для **выделенной одноразовой Ubuntu Server 24.04 amd64**. Не применять inventory и отказные сценарии к рабочим серверам.

## Схема

Artix Control → Host-only SSH:22 → Ubuntu Target → Nginx:80 → 127.0.0.1:5000 → контейнер:5000.
Отдельный исходящий NAT нужен Target для APT/GHCR; входящих перенаправлений и общих каталогов нет. Адреса inventory относятся только к выделенному учебному сегменту.

## Подготовка и применение

На Control: Python3.12, ansible-core2.19.3; установить закреплённые коллекции из `ansible/requirements.yml`. Публичный ключ `~/.ssh/devops_vm.pub` устанавливается ролью ssh; закрытый ключ и проверенный по консоли host key хранятся вне Git. Начальная VM содержит student, но не devops, Docker или настройки ролей.

```sh
export ANSIBLE_COLLECTIONS_PATH="$PWD/.ansible/collections"
cd ansible
ansible-inventory -i inventory/bootstrap.ini --graph
ansible-inventory -i inventory/prod.ini --graph
ansible-playbook site.yml --syntax-check
ansible-playbook -i inventory/bootstrap.ini site.yml --ask-pass --ask-become-pass
ansible -i inventory/prod.ini vm -m ping
ansible-playbook -i inventory/prod.ini site.yml
ansible-playbook -i inventory/prod.ini verify.yml
```

Пароли student/SSO вводятся человеком интерактивно; в Git, журналы и аргументы команд не помещаются. После bootstrap используется devops по ключу и sudo без пароля; парольный SSH и root запрещаются только после установки ключа/sudoers. `force_handlers=True` сохраняет выполнение уже уведомлённых обработчиков при последующем отказе задачи.

Роли: base (официальный Docker deb822 APT), ssh (user/key/sudo/hardening/UFW), nginx (шаблон и проверка перед reload), app (pull до изменения контейнера, запуск, direct health). Nginx снаружи проверяется отдельно с Control. Ожидается немедленный повтор `changed=0`.

Образ закреплён полным SHA в `ansible/group_vars/all.yml`: `ghcr.io/i-fyod/devops-ci-app:da3142730e89cfa1526f3f8a0fcbae9a06d24d28`. Он ранее опубликован и проверен вне CI; применимость к этой VM подтверждается реальным запуском и /health, не новым именем тега.

## Только внутри учебной VM

1. Удалить собственный контейнер и изменить upstream5000→5001, проверить502, восстановить только `site.yml` и проверить200.
2. В group_vars заменить app_tag на40 нулей: pull должен упасть до docker_container, сохранив прежний ID и200. Выполнить git restore и повторить с корректным SHA.
3. Дважды выполнить read-only verify с changed0; остановить собственный контейнер, получить failed audit; восстановить site и повторить audit.

Скриншоты, отчёты, seed, диски, ключи и пароли не публикуются. Фактические результаты и состояние сдачи фиксируются вне Git.
