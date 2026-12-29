<p><picture>
  <source media="(max-width: 600px)" srcset="docs/banner-phone.svg">
  <source media="(prefers-color-scheme: dark)" srcset="docs/banner-dark.svg">
  <img src="docs/banner-light.svg" width="100%" alt="Mihomo для России: шаблон маршрутизации для Remnawave">
</picture></p>

Шаблон конфигурации [Mihomo](https://github.com/MetaCubeX/mihomo) (Clash) для панели [Remnawave](https://github.com/remnawave/panel). Он раскладывает трафик по сервисам, а списки сайтов и адресов обновляет сам раз в сутки.

**Файл шаблона:** [`ultimate-mihomo-ru.yaml`](remnawave-templates/ultimate-mihomo-ru.yaml), каждый раздел внутри объяснён в комментариях.

## Что куда идёт

| Трафик | Куда |
|---|---|
| YouTube, Twitch, Discord, TeamSpeak, Spotify, Telegram, Cloudflare, нейросети, Steam, osu! | У каждого своя группа: сервер можно выбрать отдельно |
| Заблокированные в России сайты | Группа «🚫 Недоступные сайты» |
| Российские сайты и приложения | Напрямую, без VPN |
| Торренты, локальная сеть, загрузка игр Steam и обновлений Riot | Напрямую: не тратят трафик сервера |
| Реклама из списка OISD | Блокируется |
| QUIC | Блокируется, браузер сам переходит на обычный HTTPS |
| Всё остальное | Группа «🌍 Остальные сайты» |

В каждой группе, кроме российской, можно выбрать конкретный сервер или один из вариантов:

- **🧠 Умный выбор** сам подбирает сервер моделью LightGBM по тому, как соединения работали раньше.
- **🎲 Любой доступный сервер** берёт первый живой, а если он пропал, следующий.
- **🇷🇺 Без VPN** пускает трафик напрямую.

> [!IMPORTANT]
> Сразу после импорта во всех группах стоит «🇷🇺 Без VPN». Выберите в «🚫 Недоступные сайты» и в нужных сервисах «🧠 Умный выбор» или сервер. Клиент запомнит выбор.

## Какой клиент подойдёт

«Умный выбор» это группа типа `smart`. В обычном ядре Mihomo её нет, и такой клиент не откроет конфиг совсем: `unsupported type: smart`. Поэтому здесь только те, у кого она есть.

| Клиент | Где работает | Что сделать |
|---|---|---|
| [**Prizrak Box**](https://github.com/legiz-ru/Prizrak-Box) | Windows, macOS, Linux, Android | Ничего, работает сразу |
| [**Clash Party**](https://github.com/mihomo-party-org/clash-party) | Windows, macOS, Linux | Включить в настройках [ядро Smart](https://clashparty.org/docs/guide/smart-core) |
| [**OpenClash**](https://github.com/vernesong/OpenClash) | Роутеры с OpenWrt | Включить ядро Smart в настройках |

<details>
<summary><b>Нужен другой клиент, например FlClashX или Koala Clash</b></summary>

<br>

У них обычное ядро. Замените в группе «🧠 Умный выбор» две строки, и она станет выбирать сервер с наименьшей задержкой:

```diff
   - name: 🧠 Умный выбор
-    type: smart
+    type: url-test
     exclude-filter: "Codex|Канада|Япония"
-    uselightgbm: true
```

С этой заменой группы шаблона проходят проверку обычного ядра Mihomo 1.19.36.

</details>

## Как поставить в Remnawave

<details>
<summary><b>Пять шагов с картинками</b></summary>

<br>

**1. Откройте в панели редактор шаблонов Mihomo**

<img src="https://github.com/user-attachments/assets/4a21f2ae-e8a4-41d5-a0f4-989a7a4bf2d7" width="300" alt="Раздел шаблонов Mihomo в панели">

**2. Выберите шаблон «По умолчанию»: его получают пользователи подписки**

<img src="https://github.com/user-attachments/assets/bc1cad1b-af2b-425f-959d-dcfeb9cdca69" width="400" alt="Шаблон по умолчанию">

**3. Откройте меню с готовыми шаблонами**

<img src="https://github.com/user-attachments/assets/9def91bf-65d3-4abd-a22e-9359d95a642b" width="500" alt="Меню готовых шаблонов">

**4. Загрузите шаблон**

<img src="https://github.com/user-attachments/assets/4f75c3e7-3bb3-4b8c-a5f5-4921edcd465b" width="700" alt="Загрузка шаблона">

**5. Сохраните изменения**

<img src="https://github.com/user-attachments/assets/5218f05c-23b9-4f49-8e83-b0e12defb061" width="450" alt="Сохранение шаблона">

</details>

Списки обновляются сами, а сам шаблон нет: время от времени заглядывайте сюда за новой версией.

## Что лежит в папке

| Файл | Для чего |
|---|---|
| [`ultimate-mihomo-ru.yaml`](remnawave-templates/ultimate-mihomo-ru.yaml) | **Основной шаблон, берите его** |
| [`default.yaml`](remnawave-templates/default.yaml) | Рабочий шаблон [WISP](https://mywisp.uk): у каждой страны прямой путь и запасной |
| [`default-legacy.yaml`](remnawave-templates/default-legacy.yaml) | Прежний шаблон WISP, почти как основной |
| [`admin.yaml`](remnawave-templates/admin.yaml) | Мой личный, групп больше |
| [`grace.yaml`](remnawave-templates/grace.yaml) | Для тех, у кого кончилась подписка: работает только Telegram |
| [`icons/`](remnawave-templates/icons) | Иконки групп |

`default`, `admin` и `grace` завязаны на названия серверов WISP. Без правок под свои серверы они не заработают, но подсмотреть устройство можно.

## Откуда списки

| Список | Автор |
|---|---|
| Российские [домены](https://github.com/Davoyan/mihomo-rule-sets/tree/main/rules) и [IP-адреса](https://github.com/Davoyan/mihomo-rule-sets/tree/main/ip-for-ru/lists), дополнение для Telegram | [Davoyan](https://github.com/Davoyan/mihomo-rule-sets) |
| Re:filter, реклама OISD, торренты, российские приложения, голос Discord | [legiz-ru](https://github.com/legiz-ru/mihomo-rule-sets) |
| Заблокированное в России | [itdoginfo](https://github.com/itdoginfo/allow-domains) |
| YouTube, Twitch, Discord, Telegram, Spotify, Steam, нейросети и другие | [MetaCubeX](https://github.com/MetaCubeX/meta-rules-dat) |

Этот репозиторий вырос из [списков Davoyan](https://github.com/Davoyan/mihomo-rule-sets). Спасибо Davoyan, legiz-ru, hydraponique, itdoginfo и сообществу Remnawave.
