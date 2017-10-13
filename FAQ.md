# Каким образом я могу получать сообщения от MoniTorrent`a о загрузках и(или) ошибках в telegram?

***
Необходимо добавить бота @BotFather в телеграме и написать ему команду /newbot , после чего ввести желаемое имя Вашего бота (оно обязательно должно заканчиваться на "bot")
![](http://i.imgur.com/mkrRsLL.jpg)
![](http://i.imgur.com/8En2JIc.jpg)

Если имя бота не занято и заканчивается на "bot" - Вы получите токен

![](http://i.imgur.com/nnsjrRM.jpg) 

После чего необходимо написать любое сообщения созданному боту

![](http://i.imgur.com/YQtpoti.jpg)
![](http://i.imgur.com/t93ciUG.jpg)

Для получения chat_id переходим по ссылке https://api.telegram.org/bot[ТокенВыданныйBotFather]/getUpdates

![](http://i.imgur.com/9RbCqt8.jpg)

Теперь у нас есть Token и CHAT_ID , заходим на веб-интерфейс MoniTorrent`a и добавляем эти параметры
![](http://i.imgur.com/s99Ojws.jpg)
![](http://i.imgur.com/Oz6hVQg.jpg)
![](http://i.imgur.com/LrwIDvS.jpg)
![](http://i.imgur.com/WYy339B.jpg)

Выполнив данные действия, должны получить следующее сообщение от бота:

![](http://i.imgur.com/qFbjbJx.jpg)


# Каким образом я могу изменить интервал (периодичность) обновления раздач в Monitorrent?

Для того, что изменить периодичность обновлений необходимо в настройках включить режим разработчика (settings->General->Turn developer mode on/off)

![](http://i.imgur.com/s99Ojws.jpg)
![](http://i.imgur.com/QiMMHUR.jpg)
![](http://i.imgur.com/BEAHw3X.jpg)
 
После включения режима разработчика в настройках станет доступна вкладка "Execute"

![](http://i.imgur.com/1OVxGZj.jpg)

**Будьте внимательны, значение указывается в секундах**

![](http://i.imgur.com/mM0Xvu6.jpg)
