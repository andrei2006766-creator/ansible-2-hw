# Домашнее задание к занятию «Ansible. Часть 2» — Кухарев Андрей

**Среда:** Ubuntu в VirtualBox (ВМ `osnova`), Ansible управляет локальной машиной
(`hosts: localhost`, `become: true`). Запуск: `sudo ansible-playbook <файл>.yml`.

## Задание 1 — три плейбука

### 1. Скачивание и распаковка архива

Файл `task1.yml`: скачивает архив с официального зеркала Apache, создаёт каталог
`/opt/commons-text` и распаковывает архив в него.

```yaml
---
- name: Задание 1 — скачать и распаковать архив
  hosts: localhost
  become: true

  vars:
    archive_url: https://dlcdn.apache.org/commons/text/binaries/commons-text-1.15.0-bin.tar.gz
    archive_path: /tmp/commons-text-1.15.0-bin.tar.gz
    unpack_dir: /opt/commons-text

  tasks:
    - name: Скачать архив
      get_url:
        url: "{{ archive_url }}"
        dest: "{{ archive_path }}"
        mode: "0644"

    - name: Создать папку для распаковки
      file:
        path: "{{ unpack_dir }}"
        state: directory
        mode: "0755"

    - name: Распаковать архив
      unarchive:
        src: "{{ archive_path }}"
        dest: "{{ unpack_dir }}"
        remote_src: true
```

Результат: архив скачан (модуль `get_url`), каталог создан (`file`), архив распакован
(`unarchive`, `remote_src: true` — распаковывается файл на управляемой машине).
`PLAY RECAP`: `ok=4 changed=3 failed=0`. В каталоге появился `commons-text-1.15.0`:

![Выполнение task1.yml и результат](img/task1-play.png)

### 2. Установка и запуск tuned

Файл `task2.yml`: устанавливает `tuned` из стандартного репозитория Ubuntu,
запускает службу и добавляет её в автозагрузку.

```yaml
---
- name: Задание 2 — установить и запустить tuned
  hosts: localhost
  become: true

  tasks:
    - name: Установить пакет tuned
      apt:
        name: tuned
        state: present
        update_cache: true

    - name: Запустить tuned и включить автозапуск
      service:
        name: tuned
        state: started
        enabled: true
```

Результат: пакет установлен (`apt`), служба запущена и включена в автозагрузку
(`service: state=started, enabled=true`). Проверка: `systemctl is-active tuned` → `active`,
`systemctl is-enabled tuned` → `enabled`.

![Выполнение task2.yml и проверка службы](img/task2-play.png)

### 3. Изменение приветствия при входе (motd)

Файл `task3.yml`: записывает приветствие в `/etc/motd`. Текст приветствия задан
переменной `greeting` в блоке `vars` и подставляется через шаблон `{{ greeting }}`.

```yaml
---
- name: Задание 3 — изменить приветствие при входе
  hosts: localhost
  become: true

  vars:
    greeting: "Добро пожаловать на сервер {{ inventory_hostname }}!"

  tasks:
    - name: Записать приветствие в /etc/motd
      copy:
        dest: /etc/motd
        content: "{{ greeting }}\n"
        mode: "0644"
```

Результат: файл `/etc/motd` перезаписан модулем `copy` (`content`), приветствие
выводится при входе в систему. Проверка: `cat /etc/motd` → `Добро пожаловать на сервер localhost!`

![Выполнение task3.yml и проверка motd](img/task3-play.png)

## Задание 2 — приветствие с IP и hostname управляемого хоста

Нужно доработать плейбук из пункта 3 задания 1: в приветствии вывести IP-адрес и
hostname управляемого хоста и пожелание хорошего дня системному администратору.

Файл `task2-motd.yml`. От плейбука `task3.yml` он отличается только переменной
`greeting`: вместо постоянного текста она собирается из фактов, которые Ansible
собирает в начале запуска (задача `Gathering Facts`).

```yaml
---
- name: Задание 2 — приветствие с IP и hostname управляемого хоста
  hosts: localhost
  become: true

  vars:
    greeting: "Доброго дня, системный администратор! Хост: {{ ansible_facts.hostname }}, IP-адрес: {{ ansible_facts.default_ipv4.address }}"

  tasks:
    - name: Записать приветствие в /etc/motd
      copy:
        dest: /etc/motd
        content: "{{ greeting }}\n"
        mode: "0644"
```

- `ansible_facts.hostname` — имя машины (`osnova`);
- `ansible_facts.default_ipv4.address` — IP-адрес основного сетевого интерфейса (`10.0.2.15`).

Результат: `/etc/motd` перезаписан, при входе выводится:
`Доброго дня, системный администратор! Хост: osnova, IP-адрес: 10.0.2.15`

![Выполнение task2-motd.yml и содержимое /etc/motd](img/task2-motd--play.png)

## Задание 3 — роль для установки и настройки веб-сервера Apache

Роль `apache` устанавливает Apache, открывает порт 80, генерирует из шаблона страницу
с характеристиками машины, запускает службу, проверяет доступность сайта и
перезапускает Apache через handler при изменении конфигурации.
Модули `shell` и `command` не использовались — только `apt`, `community.general.ufw`,
`template`, `service`, `uri` и `assert`.

Структура роли:

```
roles/apache/
├── tasks/main.yml          — задачи роли
├── handlers/main.yml       — перезапуск Apache при изменении шаблона
└── templates/index.html.j2 — страница из фактов
```

Плейбук `task3-apache.yml`:

```yaml
---
- name: Веб-сервер Apache с ролью
  hosts: localhost
  become: true

  roles:
    - apache
```

Страница собирается из фактов (`ansible_facts`) через шаблон Jinja2:
hostname, IP (`default_ipv4.address`), процессор, объём RAM (`memtotal_mb`) и первый
диск из `devices`.

Результаты:

1. Повторный запуск — `changed=0`, `failed=0`: роль идемпотентна, уже настроенное
   повторно не меняется.

![Повторный запуск роли](img/task3-run1.png)

2. После изменения шаблона — `changed=2` и `RUNNING HANDLER [Перезапустить Apache]`:
   перезапуск выполняется только при изменении конфигурации (через `notify`).

![Срабатывание handler](img/task3-run-handler.png)

3. Проверка доступности: `curl -I http://localhost/` → `HTTP/1.1 200 OK`.
   Архив с ролью: [apache-role.tar.gz](apache-role.tar.gz).

![Проверка ответа 200 и архив](img/task3-curl-tar.png)

4. Страница в браузере: Hostname `osnova`, IP `10.0.2.15`,
   CPU Intel Core i3-9100F (4 логических ядра), RAM 5.2 ГБ, первый HDD `sda` — 35.80 GB.

![Страница с характеристиками](img/task3-page.png)

### Вывод по статье «Ansible — это вам не bash»

`shell` и `command` — это «выполни и не спрашивай»: результат не описан как состояние
системы, повторный запуск может сделать что-то другое, а об ошибке можно узнать только
по тексту вывода. Модули описывают желаемое состояние (пакет установлен, порт открыт,
файл совпадает с шаблоном) и сами проверяют текущее — поэтому повторный прогон ничего
не ломает и не делает лишнего. Факты дают данные о машине без парсинга вывода команд,
а Jinja2 собирает из них конфигурацию. В этой роли `shell`/`command` не использовались
именно поэтому.

## Файлы плейбуков

- [task1.yml](task1.yml)
- [task2.yml](task2.yml)
- [task3.yml](task3.yml)
- [task2-motd.yml](task2-motd.yml)
- [task3-apache.yml](task3-apache.yml)
- [apache-role.tar.gz](apache-role.tar.gz)