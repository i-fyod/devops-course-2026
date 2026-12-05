# Учебный сервер

## 10. Ansible

Проект: `devops-course-2026/ansible`. Управляющий узел — Artix Linux с Python3.12 и ansible-core2.19.3; управляемый — отдельная чистая Ubuntu Server24.04 amd64 в QEMU/KVM. Host-only сегмент: Control192.168.77.1 → Target192.168.77.2:22. Второй интерфейс VM имеет только исходящий NAT; пробросов портов и общих каталогов нет. Рабочие серверы не используются.

`inventory/bootstrap.ini` подключается как student; допустимый bootstrap по ключу сопровождается интерактивным `--ask-become-pass`. Временный NOPASSWD student, использованный только при установке пользовательского пароля, удалён до новой baseline01-clean-install. `inventory/prod.ini` подключается как devops по `~/.ssh/devops_vm`. Закрытый ключ находится вне Git, host key проверен по консоли VM; StrictHostKeyChecking не отключается.

Роли выполняются по порядку:

- base: платформа Ubuntu24.04, базовые пакеты, python3-debian/python3-requests, официальный deb822 APT-репозиторий Docker и Docker Engine;
- ssh: devops, каталог/ключ, проверенный visudo NOPASSWD sudoers, затем запрет root/password SSH; UFW разрешает22/80;
- nginx: пакет, шаблон reverse proxy, отключение default site, nginx -t перед reload;
- app: devops в docker group, pull закреплённого образа до изменения контейнера, запуск, direct health.

Образ: `ghcr.io/i-fyod/devops-ci-app:da3142730e89cfa1526f3f8a0fcbae9a06d24d28`. Полный SHA задан отдельным `app_tag` в group_vars/all.yml; latest не используется. Контейнер `devops-ci-app` публикует5000 только на127.0.0.1:5000; наружу приложение доступно через Nginx:80, endpoint `/health` возвращает200 и `{"status":"ok"}`. Docker user — app, privileged отключён.

```sh
export ANSIBLE_COLLECTIONS_PATH="$PWD/.ansible/collections"
cd ansible
ansible-inventory -i inventory/bootstrap.ini --graph
ansible-inventory -i inventory/prod.ini --graph
ansible-playbook site.yml --syntax-check
ansible-playbook -i inventory/bootstrap.ini site.yml --private-key ~/.ssh/devops_vm --ask-become-pass
ansible -i inventory/prod.ini vm -m ping
ansible-playbook -i inventory/prod.ini site.yml
ansible-playbook -i inventory/prod.ini verify.yml
curl --fail http://192.168.77.2/health
```

Коллекции устанавливаются на Control по ansible/requirements.yml: ansible.posix1.6.2, community.docker4.5.0, community.general9.5.0. requests и python3-debian нужны на Target, где выполняются модули. Docker SDK for Python не требуется используемым модулям community.docker.

`force_handlers=True` обеспечивает выполнение уже уведомлённых обработчиков даже при более позднем отказе роли app. Идемпотентность подтверждается полным повтором site.yml с changed0, не пропуском запуска. verify.yml использует только чтение/утверждения; sshd -T снабжён changed_when:false, поскольку не меняет конфигурацию. Read-only аудит удобен как отдельный проверочный этап CI, но GitHub-hosted runner не имеет маршрута в Host-only сеть: для следующей работы понадобится разрешённый туннель/облачная VM либо безопасно ограниченный self-hosted runner. В этой работе такой доступ не создаётся.

Отказные опыты допустимы только внутри этой учебной VM: удаление собственного контейнера + upstream5001 (502), восстановление site.yml; отсутствующий app_tag (40 нулей) с сохранением прежнего ID/health, затем git restore; два read-only аудита, остановленный контейнер/failed audit и восстановление. Пароли, ключи, записи терминалов, отчёты и VM-диски сюда не включаются.
