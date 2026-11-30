<img src="assets/red-atlas.svg" width="48" height="48" alt="Red Atlas">

# redprobe

Маленькая проба для [Red Atlas](https://atlas.redline.ac) от RedLine Studio. [English](#english)

Red Atlas показывает, какие хостеры открываются из России, а какие нет. Публичные сети измерений видят это редко и не везде. Проба, которую вы ставите в своей российской сети, проверяет адреса хостеров чаще и из тех сетей, где публичных точек нет: домашний интернет в регионах, мобильные операторы.

## Помочь с проверкой обрыва 16 КБ

Начиная с лета 2025 пользователи в России жалуются, что соединение с некоторыми зарубежными адресами проходит рукопожатие, а потом молчит после первых 16-20 КБ. Наши замеры 29-30 ноября показали, что у одного мобильного выхода МТС (AS30881) так молчат Hetzner, OVH, DigitalOcean, Vultr, Contabo и ещё несколько крупных сетей, а у МегаФона и другого выхода МТС нет. Что это за фильтр, на каких сетях он есть и где его нет, мы пока не знаем. Одной точки мало, нужны разные сети.

Больше всего нужны:
- Билайн, домашний (AS8402) и мобильный
- МегаФон, домашний и мобильный
- Т2 (Tele2)
- Ростелеком
- МГТС
- любой домашний интернет в регионах, особенно Сибирь, Урал, Дальний Восток, юг
- МТС: дом и мобильный в других городах

Для этого проба получает от сервера задание `atlas.cut16`. Оно работает так: на адрес хостера уходит обычное TLS-приветствие ClientHello на 600 байт, потом такое же, но растянутое до 40 КБ (на новом соединении, дважды), потом снова обычное. Записывается, что пришло в ответ: ответ, молчание, RST или FIN. Если на большое приветствие отвечают, обрыва нет. Если молчат оба раза, а маленькое до и после отвечает, считаем это обрывом. Что отправляется: случайные байты в формате TLS без SNI. Страниц не открывается, ничего не скачивается, ваш трафик не читается.

Задание выполняется только если сервер его прислал, и только версией 0.3.5 или новее. Включать отдельно ничего не нужно.

## Что проба делает

Примерно раз в пять минут проба забирает у сервера пачку заданий, выполняет их и отправляет результаты по HTTPS. Виды заданий:

- `atlas.ping`: отвечает ли один адрес в подсети хостера. Через ICMP, если система разрешает пинг без root, иначе коротким TCP-соединением.
- `atlas.tls`: TCP-соединение и TLS-рукопожатие, на порту 22 ещё обмен ключами SSH без попытки войти.
- `atlas.tls1620`: скачивает по TLS до 256 КБ открытого тестового файла хостера и записывает, где передача встала. На сервере сейчас выключено.
- `atlas.cut16`: тест обрыва 16 КБ, описан выше.

Задания другого вида проба пропускает, даже если сервер их пришлёт: выполняются только те, что перечислены в `REDPROBE_KINDS`. Код один файл, `redprobe.py`, без зависимостей кроме Python 3.8 или новее.

## Приватность

При регистрации на сервер уходят имя и регион, которые вы указали, версия пробы и список видов заданий. Потом уходят только результаты: ответил ли адрес, за сколько миллисекунд, чем проверяли (ICMP, TCP, TLS), для теста 16 КБ ещё что пришло на каждое приветствие, и текст ошибки, если была.

Чего проба не отправляет и не делает: содержимое вашего трафика, список ваших программ и устройств, историю браузера, файлы. Портов она не открывает и ничего не слушает, root не требует, чужой трафик через неё не идёт.

IP-адрес пробы сервер видит, как любой сайт видит посетителя. При регистрации он один раз определяет по IP сеть через открытую базу RIPEstat и сохраняет только номер AS, название сети, страну и примерный город. Сам адрес в базу не записывается, журналов запросов нет. Вместе с пробой хранится id вашего аккаунта Telegram, тип подключения и город, которые вы указали боту: так бот показывает ваши точки и пишет, если с ними что-то не так. На сайте и в API проверка подписана случайным id вида `probe:p1a2b3c4d5e6`.

Проба ходит на ретранслятор `https://probe.redstudio.site:8444` (сервер в России, потому что часть домашних провайдеров не открывает наш сервер за границей) и запасным путём на `https://atlas.redstudio.site`. Запросы подписаны секретом пробы.

Адреса клиентов нашего второго сервиса, Red Node, волонтёрам не присылаются никогда. Волонтёрские точки получают только задания Атласа: подсети хостеров, которые и так публичны.

Тест обрыва 16 КБ вместе с другими заданиями касается адресов, часть которых заблокирована в России. Ради этого пробу и ставят. Мы не юристы и гарантий не даём: если сомневаетесь, не ставьте.

## Как поставить

1. Откройте [@redatlas_robot](https://t.me/redatlas_robot), нажмите /join, выберите тип подключения (дом, мобильный, VPS) и город. Бот пришлёт токен и готовую команду. Токен одноразовый, живёт сутки, на аккаунт можно две точки.
2. Выполните команду для своей системы. Бот подставит токен, имя и регион сам.

**Linux и macOS** (нужны git и Python 3.8+, root не нужен):

```sh
git clone https://github.com/redredline/redprobe && cd redprobe && sh install.sh https://probe.redstudio.site:8444 ТОКЕН ИМЯ РЕГИОН
```

На Linux с systemd проба ставится пользовательским сервисом и переживает перезагрузку. На macOS и без systemd скрипт выведет две строки: запуск через `nohup` и строку для `crontab -e`.

Чтобы пинг шёл по ICMP (так точнее), один раз выполните `sudo sysctl -w net.ipv4.ping_group_range="0 2147483647"`. Без этого проба проверяет адреса через TCP, и ответ «не отвечает» мы в этом случае не учитываем.

**Windows** (PowerShell, нужен [Python 3.8+](https://www.python.org/downloads/), галочка «Add to PATH»):

```powershell
git clone https://github.com/redredline/redprobe; cd redprobe
$env:REDPROBE_ENROLL_TOKEN="ТОКЕН"; $env:REDPROBE_NAME="ИМЯ"; $env:REDPROBE_REGION="РЕГИОН"
python redprobe.py --register
schtasks /create /tn redprobe /sc onlogon /tr "pythonw $PWD\redprobe.py"
schtasks /run /tn redprobe
```

Настройки и id пробы лежат в `%USERPROFILE%\.config\redprobe\redprobe.conf`.

**Termux (Android)**:

```sh
pkg install -y python git && git clone https://github.com/redredline/redprobe && cd redprobe && sh install.sh https://probe.redstudio.site:8444 ТОКЕН ИМЯ РЕГИОН
```

В конце скрипт напечатает строку запуска через `nohup`. Выполните её и включите `termux-wake-lock`, иначе Android усыпит процесс. На мобильном интернете проверьте тариф: см. ниже про трафик.

Проверить, что работает (Linux): `journalctl --user -u redprobe -f`. После каждой пачки появляется строка `batch:`. Бот тоже напишет, когда точка подключилась.

## Сколько трафика и ресурсов

Пачка до 500 заданий раз в пять минут, не больше 20 проверок в секунду и 16 одновременных. Память около 13 МБ, процессор 20 % одного ядра максимум (в сервисе systemd ограничено). Трафик примерно 40 МБ в сутки через ICMP и до 80 МБ через TCP, то есть 1-2,5 ГБ в месяц. Каждое задание на обрыв 16 КБ добавляет до 85 КБ на адрес (в основном исходящих). Сколько таких заданий придёт, решает сервер.

Если интернет считают по гигабайтам, поставьте лимиты в `~/.config/redprobe/redprobe.conf`:

```
REDPROBE_MAX_JOBS=100
REDPROBE_KINDS=atlas.ping,atlas.tls
```

Вторая строка отключает тест обрыва 16 КБ. Но если у вас как раз тот оператор, которого нам не хватает, лучше оставьте.

## Как остановить и удалить

Linux:

```sh
systemctl --user disable --now redprobe
rm -rf ~/.local/share/redprobe ~/.config/redprobe ~/.config/systemd/user/redprobe.service
```

Windows: `schtasks /delete /tn redprobe /f`, затем удалите папку `%USERPROFILE%\.config\redprobe`. Termux: `pkill -f redprobe.py` и удалите `~/.config/redprobe` и `~/.local/share/redprobe`. Отключить точку на сервере можно в боте командой /points.

## Обновление

Проба сама не обновляется. Linux:

```sh
f=$HOME/.local/share/redprobe/redprobe.py; curl -fsSL https://raw.githubusercontent.com/redredline/redprobe/v0.3.5/redprobe.py -o $f.new && echo "026bea4c9164d3c0cef72b3f7f6075bc1581884bc9ced9a8a5491bde44fe1303  $f.new" | sha256sum -c - && mv $f.new $f && systemctl --user restart redprobe
```

Команда заменяет файл только если контрольная сумма совпала. Id и секрет остаются прежними.

## Лицензия

MIT. Вопросы и данные для проверки: [@redlinefounder](https://t.me/redlinefounder), канал [@redatlas_ru](https://t.me/redatlas_ru).

---

## English

redprobe is a small volunteer measurement probe for [Red Atlas](https://atlas.redline.ac): a live map of which hosters are reachable from Russia. Python 3.8+, one file, standard library only, no root, no open ports, outbound only.

**Help wanted: the 16 KB cut.** Some Russian networks let a TLS handshake through and then drop the flow after the first 16-20 KB. We saw it on one MTS mobile exit (AS30881) towards Hetzner, OVH, DigitalOcean, Vultr and Contabo, and not on MegaFon or another MTS exit. We need more networks: Beeline (home AS8402 and mobile), MegaFon, Tele2, Rostelecom, MGTS and regional home ISPs. The `atlas.cut16` job sends a normal 600-byte ClientHello, then a ~40 KB one twice, then a normal one again, and records answer, silence, RST or FIN. Random TLS bytes without SNI, no pages, nothing read from your traffic. It runs only when the server sends it, on version 0.3.5 or newer.

**Install:** get a one-time token from [@redatlas_robot](https://t.me/redatlas_robot) (/join), then on Linux/macOS/Termux:

```sh
git clone https://github.com/redredline/redprobe && cd redprobe && sh install.sh https://probe.redstudio.site:8444 TOKEN NAME REGION
```

Windows instructions are in the Russian section above. **Privacy:** only job results (answered or not, timing, the 16 KB test outcomes), name, region and version are sent; the server looks up your network (AS, name, country, city) once via RIPEstat and does not store the IP. **Data:** about 40-80 MB a day, up to 85 KB per cut16 address; set `REDPROBE_MAX_JOBS` or drop `atlas.cut16` from `REDPROBE_KINDS` to limit it. **Stop:** `systemctl --user disable --now redprobe`. MIT licensed.
