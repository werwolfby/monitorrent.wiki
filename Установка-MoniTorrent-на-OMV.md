Для удобной распаковки и создания папок я использовал WinSCP.

Сперва ставим нужные нам пакеты:

`sudo apt-get install -y make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev llvm libncurses5-dev libncursesw5-dev xz-utils`

Скачиваем [https://github.com/werwolfby/monitorrent/releases/download/1.1.2/monitorrent-1.1.2.zip](https://github.com/werwolfby/monitorrent/releases/download/1.1.2/monitorrent-1.1.2.zip) и распаковываем в `/root/`

Добавляем в конец .bashrc следующие строки (nano .bashrc):

`export PATH="/root/.pyenv/bin:$PATH"`

`eval "$(pyenv init -)"`

`eval "$(pyenv virtualenv-init -)"`

Для установки MoniTorrent будем использовать pyenv, для начала создаем папку tmp в /media/ (я использовал WinSCP).

Задаем новое расположение папки tmp:

`export TMPDIR="/media/tmp"`

Начнем установку pyenv:

`curl -L https://raw.githubusercontent.com/yyuu/pyenv-installer/master/bin/pyenv-installer | bash`

`pyenv update`

`pyenv install 3.6.0`

Создаем виртуальное окружения для pyenv:

`pyenv virtualenv 3.6.0 monitorrent`

Ставим для папки созданное окружение:

`pyenv local monitorrent`

Далее по инструкции от MoniTorrent:

`pip install -r requirements.txt`

`python server.py`

На этом установка MoniTorrent закончена.

Добавим MoniTorrent в автозагрузку:

Создаем файл start.sh в /root/ c содержанием:
`#!/bin/bash`

`cd /root/monitorrent/`

`python server.py &`

Затем дописываем в /etc/rc.local:

`echo "/root/start.sh" >> /etc/rc.local`