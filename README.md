<div align="center">

# BustMC Launcher

**Быстрый и лёгкий лаунчер для сервера SMP (Minecraft 1.21.11 · Fabric)**

[![Release](https://img.shields.io/github/v/release/ilya200000/bustmc-launcher?style=flat-square&color=1BD96A&label=Версия)](https://github.com/ilya200000/bustmc-launcher/releases/latest)
[![Platform](https://img.shields.io/badge/Платформа-Windows%2010%2F11%20x64-18181B?style=flat-square)](https://github.com/ilya200000/bustmc-launcher/releases/latest/download/BustMC.exe)
[![Minecraft](https://img.shields.io/badge/Minecraft-1.21.11%20Fabric-1BD96A?style=flat-square)](https://github.com/ilya200000/bustmc-launcher/releases/latest)

### [⬇️ Скачать BustMC.exe (v1.0.0)](https://github.com/ilya200000/bustmc-launcher/releases/latest/download/BustMC.exe)

[Все релизы](https://github.com/ilya200000/bustmc-launcher/releases) · [Сообщить о проблеме](https://github.com/ilya200000/bustmc-launcher/issues)

</div>

---

## О лаунчере

**BustMC Launcher** — это компактный автономный лаунчер (один `.exe`, не требует установки .NET или ручной настройки модов). При первом запуске он сам скачивает Minecraft `1.21.11`, Fabric Loader `0.20.1`, оптимизированный модпак **Adrenaline 26.7.0** и, если нужно, **Java 21**.

## Возможности

| Функция | Описание |
| --- | --- |
| **Запуск в 1 клик** | Автоматическая установка сборки и мгновенное подключение к **SMP** |
| **Встроенная база** | **Adrenaline 26.7.0** (`1.21.11 · Fabric`) и `bustmc-connector` уже вшиты в лаунчер |
| **Онлайн и пинг** | Автообновление статуса, онлайна и пинга SMP каждые 25 секунд (через SRV-запись) |
| **4 темы оформления** | **Графит**, **Карбон**, **Светлая**, **Сланец** — переключаются мгновенно в настройках |
| **Аккаунты** | Поддержка входа через **Офлайн (AuthMe)** и **Лицензию (Microsoft Account / Device Code)** |
| **Аватарки игроков** | Подгрузка пиксельной головы скина по нику (NameMC / mc-heads / minotar) |
| **Безопасность** | Пароль шифруется локально через Windows DPAPI, нет рекламы и телеметрии |
| **Управление модами** | Живой поиск по списку `.jar` в разделе «Модпак» и быстрое открытие папки `mods` |

## Быстрый старт

1. Скачайте [**BustMC.exe**](https://github.com/ilya200000/bustmc-launcher/releases/latest/download/BustMC.exe) (~68 МБ).
2. Запустите файл (устанавливать ничего не нужно).
3. Укажите аккаунт — нажмите на плашку аккаунта справа сверху:
   - **Офлайн (AuthMe):** введите ник (3–16 символов) и пароль — при первом входе на SMP аккаунт автоматически сохранится в AuthMe.
   - **Лицензия (Microsoft):** войдите через официальный код подтверждения Microsoft.
4. Нажмите **«ИГРАТЬ»** — при первом запуске лаунчер скачает все файлы игры и подключит вас к SMP.

## Системные требования

- **ОС:** Windows 10 / 11 (64-bit)
- **ОЗУ:** от 4 ГБ (рекомендуется выделить 4–6 ГБ в настройках лаунчера)
- **Java:** определяется автоматически или скачивается сама (Adoptium Temurin JRE 21)
- **Интернет:** требуется для первого скачивания игры и подключения к серверу

## Где хранятся файлы

Все файлы игры, модов и настроек находятся в:
```text
%APPDATA%\.bustmc\
```
Чтобы полностью удалить локальные данные, достаточно удалить эту папку.

## Частые вопросы

<details>
<summary><b>Windows SmartScreen показывает предупреждение при запуске</b></summary>

`BustMC.exe` подписан самоподписанным сертификатом проекта (`Bust LLC`), поэтому Windows при первом запуске может показать «Система Windows защитила ваш компьютер». Нажмите **«Подробнее» → «Выполнить в любом случае»**.
</details>

<details>
<summary><b>Нужно ли устанавливать .NET или Java отдельно?</b></summary>

Нет. Среда .NET 8 Desktop Runtime уже встроена в `BustMC.exe`, а Java 21 лаунчер находит сам или автоматически скачивает при первом запуске.
</details>

---

<div align="center">

<sub>NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.</sub>

</div>