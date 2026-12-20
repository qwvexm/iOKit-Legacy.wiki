## Частые проблемы
- **Если что-то в процессе у вас не работает:** попробуйте отключить/снова подключить устройство, переключиться между разными USB-портами/кабелями, а также попробуйте порты USB 2 или 3
- Если вы используете Mac только с портами USB-C (например, Mac на Apple Silicon), рекомендуется **не использовать USB-переходники (dongle)** для подключения устройства. **Используйте USB-док или хаб.**
    - Исключение — устройства S5L8900 (iPhone 2G, 3G, touch 1): для них следует использовать переходники вместо дока/хаба.
- Если после восстановления на iOS 8 у вас возникают проблемы со стабильностью, в качестве обходного пути **включите режим «В самолёте» и отключите службы геолокации**. Это проблема iOS 8, и известного исправления, кроме обходного пути, нет.
- **Целостность IPSW-файла** проверяется перед восстановлением и/или созданием кастомного IPSW (если кастомный IPSW уже создан, эта проверка пропускается). Это делается, чтобы убедиться, что IPSW не повреждён и не загружен не полностью.
- **Для пользователей, у которых возникают проблемы с отсутствующими библиотеками/инструментами:** попробуйте переустановить зависимости, удалив файл `firstrun` в папке `resources`, затем снова запустите скрипт.
- Если ваше устройство не обнаруживается в обычном режиме, обязательно также доверьтесь компьютеру, выбрав «Trust» («Доверять») во всплывающем окне. Также попробуйте перезагрузить ПК/Mac перед повторной попыткой.
- Если у вашего устройства возникают проблемы с восстановлением, попробуйте удалить все существующие кастомные IPSW перед повторной попыткой.
- Если у вашего устройства возникают проблемы с восстановлением в Linux, также попробуйте выполнить `sudo killall usbmuxd usbmuxd2` перед повторной попыткой.
- Примечание для пользователей Mac на Apple Silicon: лучше использовать USB-док, чем USB-переходник, для подключения ваших устройств. Дело в том, что при использовании переходников устройство нужно быстро отключать и снова подключать каждый раз, когда оно меняет режим.
- **32-битные устройства**: если шаг с SSH у вас не удаётся, [попробуйте эти шаги](#32-битные-устройства), чтобы убедиться, что SSH работает
- Выход из режима DFU: удерживайте кнопки TOP (верхнюю) и HOME («Домой») вашего устройства примерно 15 секунд.
- Выход из режима восстановления (Recovery Mode): запустите скрипт, пока устройство находится в режиме восстановления, выберите Downgrade Device и выберите опцию выхода из режима восстановления.
- **При создании issue отправляйте ПОЛНЫЙ лог. Если вы отправите только часть лога или не отправите лог вообще, ваш issue будет отклонён и закрыт.**
- [Использование вручную сохранённых SHSH-блобов](#использование-вручную-сохранённых-shsh-блобов)
- [Очистка NVRAM](#очистка-nvram)


## Аргументы/флаги скрипта
- **EntryDevice** — если скрипт неправильно считывает ECID вашего устройства, вы можете ввести его вручную. Для этого запустите скрипт с аргументом `--entry-device`.
- **NoColor** — если текст, выводимый скриптом, нечитаем из-за цвета, вы можете его отключить. Для этого запустите скрипт с аргументом `--no-color`.
- **NoDevice** — чтобы выполнять операции без подключённого iOS-устройства, запустите скрипт с аргументом `--no-device`.
    - В режиме NoDevice вам доступны только опции Save OTA Blobs и Create Custom IPSW для 32-битных устройств.
- Пример использования с аргументом: `./restore.sh --no-color --entry-device`
    - Скрипт принимает несколько аргументов
- Флаги disable-bbupdate и dead-bb не поддерживаются при восстановлении на последние версии iOS.
- Предупреждение: флаг «disable-bbupdate» не всегда помогает сохранить работоспособность базбанда. После восстановления базбанд может перестать работать, поэтому эта опция считается ненадёжной. Пожалуйста, не включайте этот флаг и используйте последний базбанд. На этих устройствах версия базбанда всё равно не имеет значения.
- Все остальные опции (полный вывод `--help`):

```
 *** iOKit-Legacy ***
  - Script by qwvexm -

Usage: ./restore.sh [Options]

List of options:
    --debug                   Enable script debugging (set -x and debug mode)
    --device=<type>           Specify device type (eg. iPhone8,1)
    --dfuhelper               Launch to DFU Mode Helper only
    --disable-usbmuxd         Disable use of own usbmuxd instance on Linux
    --enable-sudoloop         Enable running some tools as root on Linux
    --ecid=<ecid>             Specify device ECID
    --entry-device            Enable manual device type and ECID entry
    --exit-recovery           Attempt to exit recovery mode
    --kdfu                    Enter kDFU mode with the connected device
    --help                    Display this help message
    --model=<model>           Specify device model (eg. n71)
    --no-color                Disable colors for script output
    --no-finder               Disable Finder device detection and keep it disabled after script exit
                              To re-enable it, run the script without this flag and exit
    --no-device               Enable no device mode
    --old-menu                Use the old menus with number select and y/n
    --pwn                     Pwn the connected device
    --skip-verify             Skip verification checks for IPSW selection
    --sshrd                   Enter SSH ramdisk mode
    --sshrd-menu              Re-enter SSH ramdisk menu (device must be in SSH ramdisk mode)

For 32-bit devices compatible with restores/downgrades (see README):
    --activation-records      Enable dumping/stitching activation records
    --build-id=<build>        Specify iOS build ID for SSH ramdisk/tether boot
    --bootargs=<bootargs>     Specify custom bootargs for SSH ramdisk/tether boot
    --dead-bb                 Disable bbupdate completely without dumping/stitching baseband
    --disable-actrec          Disable dumping/stitching activation records
    --disable-bbupdate        Disable bbupdate and enable dumping/stitching baseband
    --enable-stashing         Enable Cydia stashing
    --ipsw-hacktivate         Enable hacktivation for creating IPSW (iPhone 2G/3G/3GS only)
    --ipsw-verbose            Enable verbose boot option (3GS and powdersn0w only)
    --jailbreak               Enable jailbreak option
    --just-boot               Tether boot the device (requires --build-id)
    --multipatch              Enable multipatch to get past "gas gauge" error (aka error 29 in iTunes)
                              This patch also attempts to get past "invalid ticket" error
    --memory                  Enable memory option for creating IPSW
    --pwned-dfu               Assume that device is in pwned DFU mode
    --pwned-recovery          Assume that device is in pwned recovery mode (experimental)
    --ra1n-timeout=<value>    Set RA1N_ABORT_TIMEOUT for litera1n A6(X) (recommended: 1000000)
    --skip-first              Skip first restore and flash part 2 IPSW only for powdersn0w 4.2.x and lower

For 64-bit checkm8 devices compatible with pwned restores:
    --skip-blob               Enable futurerestore skip blob option for OTA/onboard/factory blobs
    --use-pwndfu              Enable futurerestore pwned restore option

    * Default IPSW path: <script location>/<name of IPSW file>.ipsw
    * Default SHSH path: <script location>/saved/shsh/<name of SHSH file>.shsh(2)
```

## Примечания для iPhone 4 powdersn0w
- Если вы хотите вернуться и восстановить iOS 7.1.2, нужно отключить эксплойт
    - В главном меню выберите «Useful Utilities» > «Disable/Enable Exploit» или «Clear NVRAM»
    - Если отключение эксплойта не помогло: [выполните шаги по очистке NVRAM](#очистка-nvram)
- Этот скрипт использует powdersn0w и в основном автоматизирует процесс даунгрейда для iPhone 4
- **Поддерживаются все модели iPhone 4 (iPhone3,1, 3,2 и 3,3)**
- Для даунгрейдов есть опция джейлбрейка
- Учтите, что не все даунгрейды совместимы со всеми моделями
    - Модели на 8 ГБ могут не работать с даунгрейдами ниже iOS 6/7
    - Более новые модели могут не работать с даунгрейдами ниже iOS 5
    - Если ваше устройство несовместимо, как описано выше, вы получите ошибку `Unable to find AppleNANDFTL`
    - Вы можете использовать такие сайты, как [Reincubate](https://reincubate.com/lookup), чтобы проверить, совместимо ли ваше устройство (Reincubate может быть неточным, поэтому поищите более точные сайты, например sickw или sndeep)

## Примечания для iPad 1 и iPod touch 3 powdersn0w
- Учтите, что iPod touch 3 на iOS 6.0 здесь тоже применимо
- Если вы хотите вернуться и восстановить iOS 5.1.1, нужно отключить эксплойт
    - В главном меню выберите «Useful Utilities» > «Disable/Enable Exploit» или «Clear NVRAM»
    - Если отключение эксплойта не помогло: [выполните шаги по очистке NVRAM](#очистка-nvram)
- Чтобы исправить зависание в режиме восстановления после восстановления с powdersn0w, попробуйте перейти в: Useful Utilities -> Disable/Enable Exploit -> Enable Exploit
    - Если после этого устройство всё равно возвращается в режим восстановления, попробуйте выйти из него: Main Menu -> Exit Recovery Mode

## macOS
- Примечание для пользователей Mac на Apple Silicon: лучше **использовать USB-док или хаб**, чем USB-переходник, для подключения ваших устройств. Не используйте USB-переходники.
- Пользователям macOS следует установить bash, curl, git и libusb из [Homebrew](https://brew.sh/) или [MacPorts](https://www.macports.org/). Это необязательно, но рекомендуется.
  - Для Homebrew: `brew install bash curl git libusb`
  - Для MacPorts: `sudo port install bash curl git libusb`
- Если у вас возникают ошибки с Sideloader, попробуйте установить libimobiledevice из Homebrew или MacPorts.
- Если некоторые инструменты не работают, вы можете попробовать выполнить `git clone` репозитория: `git clone --filter=blob:none https://github.com/qwvexm/iOKit-Legacy`, а затем повторить попытку оттуда
  - Вы также можете попробовать следующее: перейдите с помощью `cd` туда, куда распакованы файлы, затем выполните `sudo xattr -cr bin/macos`

## Linux
- checkm8, к сожалению, менее надёжен для устройств A6/A7 в Linux, возможно, придётся пробовать несколько раз.
- Вы также можете попробовать с live-USB
- Если у вас ПК с настольным процессором AMD, это может значительно снизить успешность checkm8.
- Возможно, вам придётся взять машину с macOS, чтобы перевести устройство в режим pwnDFU, либо **[использовать iPwnder Lite для iOS](Pwning-Using-Another-iOS-Device)**, чтобы продолжить процесс в Linux
    - На настольных ПК с AMD pwn пройдёт успешно, если приобрести PCIe USB-карту и подключить iOS-устройство к ней
    - Для опытных пользователей: Hackintosh и macOS KVM с проброском USB (USB passthrough) также будут работать при правильной настройке
- В Debian при использовании команды ping может возникать ошибка «socket: operation not permitted».
    - Попробуйте выполнить это, чтобы исправить команду ping: `sudo /usr/sbin/setcap 'cap_net_admin,cap_net_raw+ep' $(command -v ping)`
- Примечание для пользователей неподдерживаемых дистрибутивов: хотя вы всё же можете использовать эту утилиту, этот скрипт и используемые им бинарные файлы предполагают «стандартный» дистрибутив Linux с glibc, доступным `sudo` и т. д. Если вы используете нестандартную конфигурацию, будьте готовы к тому, что что-то сломается, так как ваша конфигурация не поддерживается.

## Windows
- **Версии iOKit-Legacy для Windows не существует. Она никогда не будет поддерживаться.**
- **Пользователям Windows следует вместо этого использовать iOKit-Legacy на Linux или macOS.**
- Вы можете легко создать live-USB с Ubuntu с помощью таких инструментов, как [Rufus](https://rufus.ie/). Обязательно включите [Persistent Storage](https://www.linuxuprising.com/2019/08/rufus-creating-persistent-storage-live.html) (постоянное хранилище) либо используйте другой USB-накопитель для хранения iOKit-Legacy и его файлов.
- Руководство: https://ubuntu.com/tutorials/create-a-usb-stick-on-windows
    - Обязательно задайте размер Persistent-раздела, чтобы включить Persistent Storage. Можно указать максимальный размер.
    - Для старых систем рекомендуется использовать лёгкие варианты Ubuntu, такие как Linux Mint XFCE, Xubuntu, Lubuntu.
    - Для старых версий Rufus (3.22) не используйте последнюю Ubuntu, так как постоянное хранилище работать не будет. Используйте вместо неё 22.04 (или Mint 21).

## Устройства A7
- Не используйте кабели USB-C–lightning. Используйте только кабели USB-A–lightning. При необходимости можно использовать адаптер USB-A — USB-C.
- Вход в режим pwnDFU может часто не удаваться в Linux, особенно для устройств A7.
- Вход в режим pwnDFU, скорее всего, не удастся на устройствах с процессорами AMD.
- Если скрипт не может найти ваше устройство в режиме pwnREC или зависает, возможно, придётся начать сначала: [принудительно перезагрузить](https://support.apple.com/guide/iphone/iph8903c3ee6/ios) устройство и снова войти в режим recovery/DFU
- Используйте ПК/Mac на Intel или Apple Silicon, так как вход в режим pwnDFU (checkm8) может быть намного менее надёжным на устройствах с процессорами AMD
- Из-за низкой успешности входа в режим pwned DFU для устройств A7 в Linux вам, возможно, придётся взять машину с macOS, чтобы перевести устройство в режим pwnDFU, либо **[использовать iPwnder Lite для iOS](Pwning-Using-Another-iOS-Device)**

## 32-битные устройства
- Чтобы убедиться, что SSH работает, попробуйте эти шаги
  - Переустановите OpenSSH/Dropbear, перезагрузитесь и снова сделайте джейлбрейк, затем снова переустановите их
  - [Вы также можете использовать kDFUApp для входа в режим kDFU](#меню-dfu-advanced-режим-kdfu)
- Для устройств с базбандом этот скрипт восстановит ваше устройство с последним базбандом
- Этот скрипт также можно использовать только для входа в режим kDFU на всех поддерживаемых устройствах
- Этот скрипт может работать на виртуальных машинах, но поддержки для них я не оказываю
- Если вы застряли в режиме восстановления после даунгрейда или ваше устройство не может активироваться, попробуйте эти шаги:
  - Восстановитесь обратно на последнюю версию iOS
  - [Выполните шаги по очистке NVRAM](#очистка-nvram)
  - Если вы используете Windows, используйте вместо этого версии для Linux/macOS
- Есть опция пропуска обновления базбанда при даунгрейде. По умолчанию она включена для iPad 2 и 3 с сотовой связью и других старых устройств. 
    - Её можно включить для других поддерживаемых устройств, запустив `restore.sh` с `--disable-bbupdate`
    - Подробности см. на странице [Baseband Update](Baseband-Update)

## Опция Jailbreak для 32-битных устройств
- Если у вас проблемы с Cydia, удалите репозиторий ultrasn0w, принудительно закройте Cydia через переключатель приложений, затем снова попробуйте открыть Cydia
- Если вы не можете найти Cydia на домашнем экране, попробуйте открыть Cydia через Safari с помощью `cydia://` и установите пакет «Jailbreak App Icons Fix» из моего репозитория Cydia: https://qwvexm.github.io/repo/
- Если у вас проблемы с тем, что не удаётся открыть Cydia, возможно, придётся восстановиться обратно на последнюю версию, снова сделать даунгрейд с отключённой опцией Jailbreak Option, а затем выполнить сайдлоад/джейлбрейк вручную.
- Для устройств с джейлбрейком daibutsu, которые хотят использовать Coolbooter Untetherer, примените это исправление/обходной путь с помощью MTerminal (iOKit-Legacy уже применяет его по умолчанию):
    ```
    su
    (enter password, default is 'alpine')
    mkdir /taig
    touch /taig/taig
    ```

## Имена кастомных IPSW
- У сгенерированных кастомных IPSW в конце имени файла могут быть буквы. Ниже приведён список того, что означает каждая буква.
- **A** — вшитые (stitched) записи активации
- **B** — обновление базбанда отключено и включён вшитый (stitched) базбанд
- **D** — включён флаг dead-bb
- **G** — включён флаг gasgauge-patch/multipatch
- **H** — включена опция Hacktivate
- **J** — включена опция Jailbreak
- **L** — используется кастомный логотип и/или образ recovery
- **N** — NOR flash IPSW для powdersn0w (используется для целевых версий 4.2.1 и ниже)
- **O** — для iPod touch 2-го поколения с old bootrom
- **P** — powdersn0w (основа 7.1.x) (или 5.1.1 для iPad 1/touch 3)
- **P0** — powdersn0w (основа 7.0.x)
- **P6** — DRA v6
- **T** — tethered-даунгрейд
- **V** — включена опция verbose boot

## Меню DFU Advanced для 32-битных устройств
- В этом разделе A6(X) означает iPhone 5 и iPad 4, а A5(X) — остальные поддерживаемые 32-битные устройства.
- Вот другие опции для 32-битных устройств:
    - Устройства A5(X): переведите ваше iOS-устройство в **режим pwnDFU**. Для этого вам нужны Arduino+USB Host Shield или Pi Pico. Подробности здесь: [checkm8-a5](checkm8-a5)
    - Устройства A6(X): переведите ваше iOS-устройство в **режим Recovery или DFU**. Затем скрипт сам переведёт устройство в режим pwnDFU с помощью ipwnder.
    - Из-за низкой успешности входа в режим pwned DFU для устройств A6 в Linux вам, возможно, придётся взять машину с macOS, чтобы перевести устройство в режим pwnDFU, либо **[использовать iPwnder Lite для iOS](Pwning-Using-Another-iOS-Device)**
    - Переведите ваше iOS-устройство в **режим kDFU**. Подробности ниже: [Меню DFU Advanced (режим kDFU)](#меню-dfu-advanced-режим-kdfu)
    - После перевода устройства в нужный режим [перейдите к «A6(X) device, not jailbroken»](Restore-32-bit-device)

## Меню DFU Advanced (режим kDFU)
- Выберите опцию «kDFU mode», если ваше устройство уже находится в режиме kDFU.
- Пример этого — выбор опции «Enter kDFU Mode» в iOKit-Legacy или использование kDFUApp от tihmstar.
- kDFUApp можно установить из моего репозитория: https://qwvexm.github.io/repo/
- Инструкции по установке: [следуйте разделу «All devices, jailbroken on iOS 9 or lower (alternative)»](Restore-32-bit-device)
- Некоторые устройства не поддерживаются kDFUApp. Чтобы добавить поддержку большего числа устройств и версий iOS, обязательно также установите «kDFUApp Bundles» из моего репозитория
- kDFUApp работает на версиях iOS с 6.0 по 9.3.6. Другие версии не поддерживаются. Используйте вместо него утилиту kDFU из iOKit-Legacy: Useful Utilities -> Enter kDFU mode

## Использование вручную сохранённых SHSH-блобов
- Восстановление на другие версии с сохранёнными SHSH-блобами выполняется с помощью опции Restore/Downgrade «Other (Use SHSH Blobs)». Она запросит IPSW- и SHSH-файлы для версии, до которой вы хотите выполнить даунгрейд.

## Очистка NVRAM
- Это можно сделать с помощью опции Clear NVRAM в «Useful Utilities».
- Для устройств A5(X)/A6(X) также можно воспользоваться методом ниже. Сначала восстановитесь на последнюю версию и сделайте джейлбрейк, прежде чем продолжать.
1. [Сделайте джейлбрейк вашего устройства](Jailbreaking).
1. Установите MTerminal или NewTerm из Cydia/Zebra
1. Выполните эти команды (возможно, этот шаг придётся повторить несколько раз):
    ```
    su
    (enter password, default is 'alpine')
    nvram -c
    sync
    ```
1. Затем вы можете снова попробовать выполнить даунгрейд/восстановление

## Запуск wikiproxy
- Перейдите на страницу [running wikiproxy](running-wikiproxy)

## Восстановление на iPhoneOS/iOS 2.x на macOS
- Перейдите на страницу [usbmuxd usage on macOS](usbmuxd-usage-on-macOS)
