- Порядок действий зависит от того, что вы собираетесь делать, от вашей операционной системы и iOS-устройства. Убедитесь, что ваша конфигурация поддерживается скриптом. [Подробности см. в README](https://github.com/qwvexm/iOKit-Legacy/blob/main/README.md#iOKit-Legacy) перед тем, как продолжить.
- **Я (qwvexm) не несу ответственности за любые последствия или ущерб, которые могут быть причинены вашим устройствам. Действуйте на свой страх и риск.**

---

## Первоначальная настройка

Перед использованием iOKit-Legacy требуется первоначальная настройка. Пожалуйста, выберите свою операционную систему.

<details>
<summary>Linux/macOS</summary>

- Примечание для старых версий macOS: если у вас возникают ошибки, связанные с «сертификатом», установите комплект сертификатов «Signed iOS Bundle (iOS 5+)» с этого сайта через Safari: http://tlsroot.litten.ca

1. [Скачайте iOKit-Legacy здесь](https://github.com/qwvexm/iOKit-Legacy/releases/tag/latest) и распакуйте zip-архив.
    - Вы также можете клонировать репозиторий: `git clone --filter=blob:none https://github.com/qwvexm/iOKit-Legacy`
    - Для git clone поверхностное клонирование (например, `--depth 1`) не поддерживается. Вместо этого сделайте «blobless»-клон, как показано выше.
1. Откройте окно Терминала.
1. (только macOS) Установите Xcode Command Line Tools, выполнив эту команду: `xcode-select --install`
1. Запустите скрипт: перейдите туда, где находятся распакованные файлы, перетащите `restore.sh` в окно Терминала и нажмите Enter/Return.

![image](https://i.imgur.com/5jXgCih.gif)

4. При первом запуске скрипт скачает и установит зависимости. Это займёт некоторое время, в зависимости от скорости вашего интернет-соединения. Когда это завершится, переходите к следующему разделу.

</details>

<details>
<summary>Windows</summary>

- **Версии iOKit-Legacy для Windows не существует. Она никогда не будет поддерживаться.**
- **Пользователям Windows следует вместо этого использовать iOKit-Legacy на Linux или macOS.**
- Вы можете легко создать live-USB с Linux Mint с помощью [Rufus](https://rufus.ie/). Обязательно включите [Persistent Storage](https://www.linuxuprising.com/2019/08/rufus-creating-persistent-storage-live.html) (постоянное хранилище) либо используйте другой USB-накопитель для хранения iOKit-Legacy и его файлов.
- Руководство: https://legacyios.com/linuxusb/
    - Обязательно задайте размер Persistent-раздела, чтобы включить Persistent Storage. Можно указать максимальный размер.
    - Для старых систем рекомендуется использовать лёгкие варианты Ubuntu, такие как Linux Mint XFCE, Xubuntu, Lubuntu.
    - Если у вас старая версия Windows, используйте старые версии Rufus, например [3.22 для Windows 7](https://github.com/pbatard/rufus/releases/tag/v3.22).
    - Для старых версий Rufus (например, 3.22) используйте Ubuntu 22.04 (или [Mint 21](https://linuxmint.com/edition.php?id=313)). Не используйте последние версии Ubuntu/Mint, так как постоянное хранилище работать не будет.
    - Если вы на Linux/macOS и по какой-то причине вам нужно создать live-USB, это можно сделать с помощью Ventoy по этому руководству: https://gist.github.com/qwvexm/cdc59c5675ffd1eed37775949ba47a66

</details>

## Использование

Пожалуйста, выберите, что вы хотите сделать.

- [Восстановить/понизить версию 32-битного устройства до iOS 8.4.1/6.1.3.](Restore-32-bit-device)
- [Восстановить/понизить версию (и хактивировать) iPhone 2G/3G/3GS/4/4S, iPod touch 1/2/3/4, iPad 1.](Restore-iPhone-4-and-older)
- [Восстановить/понизить версию устройства A7 до iOS 10.3.3.](Restore-A7-device-to-iOS-10.3.3)
- [Восстановить/понизить версию 32-битного устройства до версии iOS, для которой у меня есть SHSH-блобы.](Restore-32-bit-device)
- [Восстановить/понизить версию 32-битного устройства до других версий iOS с помощью блобов iOS 7. (powdersn0w)](Restore-32-bit-device)
- [Восстановить/понизить версию 64-битного устройства до версии iOS, для которой у меня есть SHSH-блобы. (futurerestore)](futurerestore)
- [Сделать джейлбрейк 32-битного устройства на его текущей версии iOS.](Jailbreaking-with-iOKit-Legacy)
- [Сохранить встроенные (onboard) SHSH-блобы моей текущей версии iOS.](Saving-onboard-SHSH-blobs-of-current-iOS-version)
- [Сохранить SHSH-блобы с серверов Cydia. (только 32-битные устройства)](Save-SHSH-blobs-from-Cydia-servers)
- [Сайдлоад приложений на iOS-устройство в Linux](Sideloading-on-Linux)
- [Активировать iOS-устройство](Activation)
- [Хактивировать старый iPhone (активация без действующей SIM-карты)](Hacktivation)
- [Загрузить SSH-рамдиск (32-битные и 64-битные устройства)](SSH-Ramdisk)
- [Установить IPA-файлы на iOS-устройство с джейлбрейком](Install-IPA-AppSync)
- [Установить iOS 6 или 7 на iPod touch 3-го поколения/iPad 1](touch3-ios6)
- [Установить iOS 7 на iPod touch 4-го поколения](touch4-ios7)


## Подробнее об опциях

- [Восстановление/даунгрейд](Restore-Downgrade)
    - [OTA-даунгрейд](OTA-Downgrade)
    - [powdersn0w](powdersn0w)
    - [DRA v6](DRA-v6)
    - [О базбанде](Baseband-Update)
    - [О futurerestore](futurerestore)
- [Джейлбрейк устройства](Jailbreaking)
- [Сайдлоад IPA](Sideloading-on-Linux)
- [Управление приложениями](App-Management)
- [Управление приложениями -> Установка IPA](Install-IPA-AppSync)
- [Управление данными](Data-Management)
- [Управление устройством](Device-Management)
- [Хактивация](Hacktivation)
- [SSH-рамдиск](SSH-Ramdisk)
- [О TrollStore](TrollStore)
