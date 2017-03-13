[pyenv_repo]: https://github.com/pyenv/pyenv
[pyenv_wiki]: https://github.com/pyenv/pyenv/wiki
[mt_latest_zip]: https://api.github.com/repos/werwolfby/monitorrent/zipball
[mt_repo]: https://github.com/werwolfby/monitorrent
---

Для удобной работы с файловой системой (распаковка архивов, создание папок и т.п.) через GUI можно использовать WinSCP или FileZilla.

---
Подготовительный этап:

Управлять версиями python будем с помощью утилиты [pyenv][pyenv_repo]. Ставим необходимые пакеты для ее корректной установки и дальнейшей сборки python из исходников:

```
apt-get install -y make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev llvm libncurses5-dev libncursesw5-dev xz-utils php5-curl curl git
```
Устанавливаем сам [pyenv][pyenv_repo] и обновляем его:
```
curl -L https://raw.githubusercontent.com/yyuu/pyenv-installer/master/bin/pyenv-installer | bash
pyenv update
```
Если ругнулось на неизвестную команду `pyenv`, то надо добавить в профиль .bashrc следующее (подробнее, а так же для других шеллов, в [Wiki проекта pyenv][pyenv_wiki]):
```
export PATH="/root/.pyenv/bin:$PATH"
eval "$(pyenv init -)"
eval "$(pyenv virtualenv-init -)"
```
Подтягиваем изменения:
```
source .bashrc
```
Далее ставим последнюю версию python (3.6.0 на момент написания):
```
pyenv install 3.6.0
```
На этапе установки может вывалиться ошибка об отсутствии свободного места (т.к. [pyenv][pyenv_repo] сначала выкачивает исходники указанной версии python, а потом билдит его), тогда можно переопределить папку `tmp` для текущей сессии (**!ВАЖНО!** папка должна быть смонтирована без флага `noexec`):
```
export TMPDIR="/media/tmp"
```
После того, как установили нужную версию python, создадим отдельный virtualenv для [MT][mt_repo]:
```
pyenv 3.6.0 monitorrent
```

Если на любом из этих этапов возникли какие-либо сложности, то сначала смотрим [Wiki проекта pyenv][pyenv_wiki].

---

Теперь можно переходить к запуску самого [MT][mt_repo].

Выкачиваем [последний релиз][mt_latest_zip] и распаковываем его (пример: `~/monitorent`).

Устанавливаем для этой папки локальный virtualenv, который мы создали ранее:
```
cd ~/monitorent
pyenv local monitorrent
```
Проверяем установленную локальную версию python, ставим зависимости по инструкции [MT][mt_repo] и запускаем сервер:
```
cd ~/monitorent
pyenv local
pip install -r requirements.txt
python server.py
```

На этом основной этап установки закончен.

---

Для автоматического запуска сервера при старте системы создадим отдельный скрипт и добавим его в `/etc/rc.local`.

Скрипт для запуска `autostart.sh`(для удобства, поместим его в папку `~/monitorrent`):
```
#!/bin/bash
cd ${0%/*} # bash current folder
python server.py &
```

Установим ему права на исполнение:
```
chmod +x autostart.sh
```

Добавим его в `/etc/rc.local` из консоли:
```
echo "/root/monitorrent/autostart.sh" >> /etc/rc.local
```