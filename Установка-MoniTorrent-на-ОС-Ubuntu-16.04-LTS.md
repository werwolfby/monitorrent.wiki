## Установка

Проверяем, установлен ли python3

`python3  --version`

Если Вы не получили ответ с номером версии – вероятно, Вам необходимо произвести установку

`apt-get install -y python3 python3-pip`

Создаем каталог, где будет хранится `monitorrent` и переходим в него 

`mkdir -p /opt/monitorrent/`

`cd /opt/monitorrent/`

Проверяем наличие новой версии МониТоррента на github.com и копируем ссылку на скачивание

`wget https://github.com/werwolfby/monitorrent/releases/download/1.1.2/monitorrent-1.1.2.zip`

Распаковываем архив и устанавливаем необходимые для функционирования `monitorrent` библиотеки 

`unzip monitorrent-1.1.2.zip`

`pip3.5 install -r requirements.txt`

## Автозапуск `monitorrent` при запуске системы 
предлагаю создать start.sh и записать в него следующие строки :

`nano start.sh`

> `#!/bin/bash`

> `cd /opt/monitorrent/`

> `/usr/bin/python3.5 server.py &`

После чего даем файлу права на выполнение и прописываем путь к нему в /etc/rc.local

`chmod +x start.sh`

`echo "/opt/monitorrent/start.sh" >> /etc/rc.local`

Чтобы запустить `monitorrent` выполните

`python3.5 server.py &` , либо `./start.sh`

Теперь можно зайти на веб-интерфейс `monitorrent` - ВашIPадрес:6687 

**Внимание! Не забудьте сменить дефолтный пароль (monitorrent)**

Будьте внимательны, база данных создается в том каталоге из которого вы запускаете server.py
Например: Если Вы находится в корневом каталоге и выполните `python3.5 /opt/monitorrent/server.py &` база данных создастся   в корне. Чтобы избежать путаницы можно запускать start.sh ( `/opt/monitorrent/start.sh` ) и вне зависимости от Вашей директории БД будет находится в каталоге /opt/monitorrent/

