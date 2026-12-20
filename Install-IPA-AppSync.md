**Install IPA (ideviceinstaller)** — это опция в iOKit-Legacy, позволяющая устанавливать IPA-файлы на iOS-устройства. Чтобы эта опция работала со взломанными (cracked) IPA-файлами, на iOS-устройстве должен быть выполнен джейлбрейк и установлен AppSync.

Если у вас iOS 5 или новее, в целом рекомендуется использовать **Install IPA (appinst)**, так как он устанавливает приложения через SSH с помощью appinst вместо ideviceinstaller. Исключение — iOS 10, где Install IPA (ideviceinstaller) рекомендуется больше из-за известных проблем с SSH, влияющих на использование appinst на этой версии.

Если у вас iOS 14 или новее, вы можете использовать вместо этого TrollStore или TrollStore Lite.

Для сайдлоада без джейлбрейка вы можете обратиться к страницам [Сайдлоад в Linux](Sideloading-on-Linux) или [Jailbreaking](Jailbreaking).

## Требования

- На устройстве должна быть iOS 3.1 или новее
- На устройстве должен быть выполнен джейлбрейк и установлен AppSync
    - Для iOS 5 и новее AppSync можно получить здесь: https://qwvexm.github.io/repo/
    - Для iOS 4.x/3.x AppSync можно получить здесь: http://repo.legacyios.com
    - Для iOS 3.x AppSync можно получить здесь: http://ios3.party
- IPA-файл(ы) для сайдлоада на устройство (может быть несколько IPA)

## Использование

1. Запустите iOKit-Legacy: `./restore.sh`
1. Выберите App Management -> Install IPA (ideviceinstaller) или (appinst)
1. Выберите IPA-файл(ы), затем выберите Install IPA.
