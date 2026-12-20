**App Management** — это опция в iOKit-Legacy, с помощью которой пользователи могут делать следующее:

- **Install IPA (appinst)**: установка IPA-файла(ов) на устройство с помощью appinst.
    - Это рекомендуемый способ установки IPA. Он использует appinst через SSH вместо ideviceinstaller.
    - appinst требует AppSync Unified, для которого нужна iOS 5 и новее. 
- [Install IPA (ideviceinstaller)](Install-IPA-AppSync): установка IPA-файла(ов) на устройство.
    - Для установки взломанных (cracked) приложений требуется установленный AppSync.
    - Подписанным IPA-файлам AppSync не нужен.
- Dump App as IPA: выгрузка приложений с устройства в IPA-файлы.
    - Для этого требуется джейлбрейк и установленный на устройстве OpenSSH.
    - Также есть опция Dump All Apps as IPA, чтобы выгрузить все установленные пользователем приложения.
- List Apps: вывод списка установленных на устройстве приложений — пользовательских, системных или всех сразу.

## Примечания
- Благодарность rcky844 за вклад в виде функции Dump App as IPA.
- Инструмент для выгрузки IPA по умолчанию — ipainstaller.
- Для iOS 5–12.0.x есть два варианта выгрузки приложений: ipainstaller и Clutch.
    - Для выгрузки большинства приложений выбирайте ipainstaller, а не Clutch.
    - Однако Clutch может лучше выгрузить некоторые приложения, хотя и с меньшим процентом успеха.
- Выгруженные IPA-файлы сохраняются в `saved/applications`
- Инструменты, используемые для выгрузки IPA — форки от rcky844
    - [ipainstaller](https://github.com/rcky844/ipainstaller)
    - [Clutch](https://github.com/rcky844/Clutch)
- Установка приложений: если у вас iOS 14+ и устройство поддерживает TrollStore/джейлбрейк, лучше используйте TrollStore или TrollStore Lite.
- Выгрузка приложений: если у вас iOS 15+ и устройство поддерживает TrollStore/джейлбрейк, вы можете использовать TrollDecrypt или AppDump3.
- Другие методы выгрузки/взлома приложений смотрите здесь: https://www.reddit.com/r/LegacyJailbreak/wiki/guides/crackingapps
