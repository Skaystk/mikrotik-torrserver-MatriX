# TorrServer MatriX.153: индивидуальный кэш на MikroTik

ARM64-сборка с настройками кэша для каждого торрента и кнопкой **«Скачать полностью и сохранить»**. Основана на официальной MatriX.153. `MatriX.153-cache.2` — экспериментальная пользовательская сборка. Предложение автору: [draft Pull Request #1034](https://github.com/YouROK/TorrServer/pull/1034).

## Скачать

- [Релиз MatriX.153-cache.2](https://github.com/Skaystk/mikrotik-torrserver-MatriX/releases/tag/MatriX.153-cache.2)
- [TAR для MikroTik ARM64](https://github.com/Skaystk/mikrotik-torrserver-MatriX/releases/download/MatriX.153-cache.2/torrserver-arm64-153-cache.2-routeros.tar)
- [Исходники](https://github.com/Skaystk/mikrotik-torrserver-MatriX/releases/download/MatriX.153-cache.2/TorrServer-MatriX.153-cache.2-source.zip) · [ветка с изменениями](https://github.com/Skaystk/TorrServer/tree/feature/per-torrent-cache)
- [SHA256 всех файлов](https://github.com/Skaystk/mikrotik-torrserver-MatriX/releases/download/MatriX.153-cache.2/SHA256SUMS-cache.2.txt)
- [Предыдущая MatriX.151 для отката](https://github.com/Skaystk/mikrotik-torrserver-MatriX/releases/tag/MatriX.151) · [прежняя инструкция](docs/MATRIx-151.md)

Готовый TAR: **250 958 336 байт**, `linux/arm64`, Docker archive с внешним USTAR и несжатыми слоями. SHA256:

```text
5882f25700ebe24b25a4a62a41663fbde6cfce455e4a8e900d02e173bbec4282
```

Windows: `Get-FileHash .\torrserver-arm64-153-cache.2-routeros.tar -Algorithm SHA256`.
macOS: `shasum -a 256 torrserver-arm64-153-cache.2-routeros.tar`.
В образе нет пользовательских настроек, фильмов и логов. Лицензия GPL-3.0, исходники и LICENSE прилагаются. Это не официальный релиз YouROK.

## Как применить параметры

«Инфо» торрента → «Кэш этого торрента» → введите значения → **«Сохранить настройки торрента»**. В cache.2 появится подтверждение успеха. Крестик закрывает окно без сохранения; после сохранения и повторного открытия значения останутся.

Пустые поля наследуют **текущие общие настройки**, а не заводские. Можно переопределить только одно поле. Для возврата к общей настройке очистите поле и сохраните. `70000` МиБ = 73 400 320 000 байт ≈ 68,36 ГиБ; место не выделяется заранее.

**«Скачать полностью и сохранить»** загружает все файлы раздачи на диск, включая все серии. Требуются дисковое хранение и свободное место. Сохранённые данные могут превышать обычный лимит кэша; уменьшение общего кэша и перезапуск их не удаляют. Пауза сохраняет скачанное. Пустые поля не снимают защиту: для этого есть «Вернуть в обычный кэш» с подтверждением.

В cache.2 исправлен слабый контраст кнопки сохранения и добавлены подсказка и сообщение об успехе. [Подробное описание полей, предзагрузки и ограничений](docs/CACHE-SETTINGS.md).

## RouterOS: постоянные данные

Нужны ARM64, пакет `container` подходящей версии, разрешённые контейнеры и USB-диск с достаточным местом; предпочтителен ext4. Существующий диск не форматируйте. Для device-mode может требоваться физическое подтверждение. `usb1`, `veth1`, `172.17.0.2` — примеры; проверьте свои имена и сеть. Первичная настройка bridge/VETH/NAT описана в [прежней инструкции](docs/MATRIx-151.md). При обновлении сохраняйте существующую сеть; веб-интерфейс разрешайте из доверенной LAN.

Создайте отсутствующие каталоги в WinBox → Files. `/usb1/container-import-tmp` служит только для импорта и должен отличаться от рабочего кэша `/usb1/tmp`. Проверьте существующие списки; не создавайте дубликаты:

```routeros
/container config set tmpdir=/usb1/container-import-tmp
/container mounts add list=conf src=/usb1/opt/ts/config dst=/opt/ts/config
/container mounts add list=log src=/usb1/opt/ts/log dst=/opt/ts/log
/container mounts add list=torr src=/usb1/opt/ts/torrents dst=/opt/ts/torrents
/container mounts add list=tmp src=/usb1/tmp dst=/tmp
/container envs add list=tsPersistent key=TS_CONF_PATH value=/opt/ts/config
/container envs add list=tsPersistent key=TS_LOG_PATH value=/opt/ts/log/torrserver.log
/container envs add list=tsPersistent key=TS_TORR_DIR value=/opt/ts/torrents
/container envs add list=tsPersistent key=TS_PORT value=8090
```

Если списки или ключи уже существуют, изменяйте нужную запись вместо `add`. Используется синтаксис `mountlists`/`envlists`, а не старые `mounts=`/`envlist=`; сверяйте справку RouterOS через `?`. **TS_LOG_PATH — путь к файлу**, не к каталогу.

## Безопасное обновление и откат

1. Сохраните старый TAR, корень и параметры контейнера; сделайте согласованную резервную копию конфигурации, торрентов и нужного кэша на другом носителе. Экспорт RouterOS не содержит эти данные. Проверьте завершение и размеры копии.
2. Завершите просмотр, приостановите загрузки и очистку. Остановите старый контейнер, дождитесь `STOPPED`, отключите его автозапуск и переименуйте. Предпочтительны отдельные копии конфигурации и mountlists новой версии. При общей базе для отката понадобится резервная копия.
3. Загрузите TAR в `usb1`. Имя `TorrServer-MatriX` должно быть свободно; корень ниже должен быть **новым незанятым** каталогом. Для отдельных копий данных подставьте их mountlists:

```routeros
/container add name=TorrServer-MatriX file=usb1/torrserver-arm64-153-cache.2-routeros.tar interface=veth1 root-dir=/usb1/containers/ts-MatriX-153-cache-2 mountlists=conf,log,torr,tmp envlists=tsPersistent logging=yes start-on-boot=no
```

4. Дождитесь завершения импорта и `STOPPED`, затем `/container start [find where name="TorrServer-MatriX"]`. Откройте `http://172.17.0.2:8090`, полностью обновите страницу; проверьте версию, настройки, список торрентов, свободное место и воспроизведение. Включите дисковое хранение перед первой полной загрузкой.
5. После успешной проверки настройте автозапуск. Параметры контейнера меняйте при остановленных просмотрах и загрузках, затем снова проверьте запуск. Не запускайте две версии одновременно на общем VETH/IP или общей базе.

Для отката остановите новую версию, дождитесь `STOPPED`, отключите её автозапуск и переименуйте. Сохраните новые данные отдельно; при общей конфигурации восстановите копию до обновления при обоих остановленных контейнерах. Верните старому контейнеру прежние имя, mounts/envs и команду запуска, запустите и проверьте версию. Старые версии не понимают Keep: нужные новые загрузки берегите отдельно. Старый образ и копии храните до конца наблюдения.

Не заменяйте бинарник внутри работающего контейнера. Обновление RouterOS — отдельная операция.

## Как самому готовить обновления

Для обычной официальной версии без функций этой ветки выберите конкретный тег в [релизах YouROK](https://github.com/YouROK/TorrServer/releases). Ниже закреплена MatriX.153; для следующей версии замените тег, имя TAR и новый root-dir. Сеть и постоянные mountlists/envlists сохраняйте.

Windows, Docker Desktop в режиме Linux containers:

```powershell
docker pull --platform linux/arm64 docker.io/yourok/torrserver:MatriX.153
docker image save --output torrserver-arm64-153.tar docker.io/yourok/torrserver:MatriX.153
```

Windows, Skopeo через Docker:

```powershell
docker run --rm -v "${PWD}:/out" quay.io/skopeo/stable copy --override-os linux --override-arch arm64 --override-variant v8 --format v2s2 docker://docker.io/yourok/torrserver:MatriX.153 docker-archive:/out/torrserver-arm64-153.tar:docker.io/yourok/torrserver:MatriX.153
```

macOS, Skopeo:

```bash
brew install skopeo
skopeo copy --override-os linux --override-arch arm64 --override-variant v8 --format v2s2 docker://docker.io/yourok/torrserver:MatriX.153 docker-archive:torrserver-arm64-153.tar:docker.io/yourok/torrserver:MatriX.153
```

Собственная сборка функций этой ветки:

```powershell
git clone --branch feature/per-torrent-cache https://github.com/Skaystk/TorrServer.git
cd TorrServer
docker buildx build --platform linux/arm64 --build-arg VERSION=MatriX.153-cache.2 --load -t local/torrserver:MatriX.153-cache.2 .
docker image save --output torrserver-arm64-153-cache.2.tar local/torrserver:MatriX.153-cache.2
```

Используйте `image save`/Docker archive, а не `docker export`. Формат TAR зависит от инструмента. На RouterOS 7.25.3 один вариант со сжатыми слоями дал `failed to load next entry`; опубликованный `-routeros.tar` использует USTAR и несжатые слои. Вариант cache.1 в этом формате успешно импортировался на роутере. Самостоятельный архив проверяйте в новом корне, сохраняя старый контейнер; его SHA256 может отличаться.

## Кэш старше 30 дней

Постоянный `/tmp` сам не удаляется через 30 дней. Только просмотр кандидатов в оболочке контейнера:

```sh
du -sh /tmp
df -h /tmp
find /tmp -type f -mtime +29 -print
```

`mtime` не показывает время чтения. Старые блоки могут принадлежать **активному просмотру, загрузке, раздаче или защищённому фильму**. Внешние задания очистки не учитывают Keep. Отключите безусловное удаление по возрасту, пока оно не исключает защищённые и активные торренты. При сомнении сохраняйте данные. Свободное место проверяйте чаще раза в 30 дней.

## Проверки и диагностика

На cache.1: hAP ax³ / RouterOS 7.25.3, фильм 21 996 469 876 байт, сохранение, уменьшение общего кэша до 2 ГиБ, перезапуск; размеры/пути всех 1 312 блоков и SHA256 трёх фрагментов по 1 МиБ совпали. Полный просмотр и пересчёт всех байтов не выполнялись. Для cache.2 собраны новый интерфейс и ARM64-бинарник, прошли тесты интерфейса и ESLint; повторная установка cache.2 на роутер ещё не выполнена. Linux race-тесты, заполненный диск и большие многофайловые раздачи ещё требуют проверки.

| Симптом | Что проверить |
| --- | --- |
| Поля исчезли после крестика | Нажата ли кнопка сохранения; в cache.2 есть подтверждение |
| Кнопка выглядит неактивной в cache.1 | Слабый контраст; при корректных полях она нажимается. Исправлено в cache.2 |
| `is a directory` для лога | TS_LOG_PATH, mount `log`, envlists |
| Ошибка импорта | Docker archive, ARM64, полноту TAR, место, отдельный tmpdir и новый root-dir |
| `exec format error` | Платформа `linux/arm64` |
| Пропали настройки или кэш | Диск, src/dst, все mountlists и дисковое хранение |
| Веб-интерфейс недоступен | RUNNING, VETH/bridge, firewall LAN и TCP 8090 |
| Скачанное удаляется | Keep, внешняя очистка, ручные действия и старая версия |

Локальная диагностика: `/container print detail`, `/container config print`, `/container mounts print detail`, `/container envs print detail`, `/disk print detail`. Не публикуйте секреты, адреса, имена устройств, названия торрентов, логи и резервные копии.

Источники: [TorrServer](https://github.com/YouROK/TorrServer), [MikroTik Containers](https://manual.mikrotik.com/docs/containers/).
