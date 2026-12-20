iOKit-Legacy можно использовать для восстановления iPod touch 3-го поколения и iPad 1 на iOS 6 (а для iPad 1 — также на iOS 7), то есть на версии iOS, которые эти устройства не поддерживали.

**Для этого используется SundanceInH2A от NyanSatan: https://github.com/NyanSatan/SundanceInH2A**

**iOS 7 на iPad 1 стала возможной благодаря ipad-1-ios-7 от amy-and-nicole и pwnerblu: https://github.com/amy-and-nicole/ipad-1-ios-7**

Для восстановления обратно на iOS 5.1.1 или любую iOS без powdersn0w необходимо выполнить процедуру Clear NVRAM, чтобы устройство загрузилось. Это можно сделать через: **Useful Utilities -> Clear NVRAM**

Примечание: на некоторых устройствах может возникать проблема с загрузкой обновлённой установки, хотя в последних обновлениях она должна быть решена. См. [issue #11](https://github.com/NyanSatan/SundanceInH2A/issues/11) в SundanceInH2A.

## Использование

1. Подключите ваше устройство к ПК/Mac.
1. Запустите скрипт, выполнив `restore.sh`
1. Выберите Restore/Downgrade -> iOS 6 или 7
1. Скачайте/выберите целевой IPSW для:
    - iPod touch 3-го поколения: iPhone2,1 — iOS 6
    - iPad 1: iPad2,1 — iOS 6 или 7
1. Скачайте/выберите базовый IPSW для:
    - iPod touch 3-го поколения: iPod3,1 — iOS 5.1.1
    - iPad 1: iPad1,1 — iOS 5.1.1
1. Начните восстановление.
1. Когда появится запрос, войдите в режим pwned DFU.
1. Когда восстановление завершится, устройство должно загрузиться на выбранную вами целевую версию.
