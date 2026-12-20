## Добро пожаловать в вики iOKit-Legacy.

- [**Что такое iOKit-Legacy?**](https://github.com/qwvexm/iOKit-Legacy/blob/main/README.md#iOKit-Legacy)
- **Инструкции по использованию читайте на [вики-странице «How to Use»](https://github.com/qwvexm/iOKit-Legacy/wiki/How-to-Use)**
- **Советы, частые вопросы и решение проблем читайте на [вики-странице «Troubleshooting»](https://github.com/qwvexm/iOKit-Legacy/wiki/Troubleshooting)**

## Поддерживаемые устройства
- [Определите своё устройство здесь](https://ipsw.me/device-finder)
- **iPhone 5C и iPad mini 3 НЕ поддерживаются для OTA-даунгрейда**
    - Эти устройства по-прежнему можно восстановить на другие версии iOS с помощью SHSH-блобов, см. ниже
- Поддержка OTA-даунгрейда приведена в таблице ниже:

<table>
    <thead>
        <tr>
            <th>Целевая версия</th>
            <th>Поддерживаемые устройства</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=4>iOS 10.3.3</td>
            <td><b>Устройства A7:</b></td>
        </tr>
        <tr><td>iPhone 5S</td></tr>
        <tr><td>iPad Air 1</td></tr>
        <tr><td>iPad mini 2 (кроме iPad4,6)</td></tr>
        <tr>
            <td rowspan=6>iOS 8.4.1</td>
            <td><b>32-битные устройства:</b></td>
        </tr>
        <tr><td>iPhone 4S</td></tr>
        <tr><td>iPhone 5</td></tr>
        <tr><td>iPad 2, iPad 3, iPad 4</td></tr>
        <tr><td>iPad mini 1</td></tr>
        <tr><td>iPod touch 5</td></tr>
        <tr>
            <td rowspan=2>iOS 6.1.3</td>
            <td>iPhone 4S</td>
        </tr>
        <tr><td>iPad 2 (кроме iPad2,4)</td></tr>
    </tbody>
</table>

- Восстановление с помощью SHSH-блобов, джейлбрейк и использование SSH-рамдисков поддерживаются на следующих устройствах:
    - iPhone 2G, 3G, iPod touch 1
    - iPhone 3GS, 4, 4S, 5, 5C
    - iPad 1, 2, 3, 4, mini 1
    - iPod touch 2, 3, 4, 5
- Восстановление с помощью SHSH-блобов и использование SSH-рамдисков также поддерживаются на некоторых 64-битных устройствах:
    - iPhone 5S, 6, 6S, SE 2016, 7 (включая варианты Plus)
    - iPad Air 1, 2
    - iPad mini 2, 3, 4
    - iPod touch 6, 7
    - Версии, на которые можно восстановиться, зависят от совместимости SEP/BB
    - Хотя совместимость SEP/BB больше не имеет значения для устройств A9(X)/A10(X) благодаря [turdus merula](https://sep.lol)
- Восстановление с помощью SHSH-блобов iOS 14.3–15.x и 16.6+ через futurerestore также поддерживается на этих устройствах (SSH-рамдиски не поддерживаются):
    - iPhone 8, X
    - iPad 5
    - iPad Pro 9.7/12.9 1-го поколения
- Восстановление с помощью **powdersn0w** поддерживается на следующих устройствах и в следующем диапазоне целевых версий:
    - См. [вики-страницу «powdersn0w»](https://github.com/qwvexm/iOKit-Legacy/wiki/powdersn0w)
- Восстановление **tethered** (с привязкой) на любую версию поддерживается на следующих устройствах:
    - iPhone 4 (3,2 и 3,3), 4S, 5, 5C
    - iPad 2, 3, 4, mini 1
    - iPod touch 3, 4, 5
- Восстановление на другие неподписываемые версии без блобов поддерживается на следующих устройствах и в следующем диапазоне целевых версий:
    - iPhone 2G, 3G, 3GS, iPod touch 1, touch 2 — поддерживаются все версии
    - Минимальная версия для даунгрейда — 2.0. Переход на 1.x не работает
    - Поддержка джейлбрейка — см. ниже
- [Восстановление iPod touch 3-го поколения и iPad 1 на iOS 6 (а для iPad 1 — также на iOS 7) в untethered-режиме](https://github.com/qwvexm/iOKit-Legacy/wiki/touch3-ios6)
- [Восстановление iPod touch 4-го поколения на iOS 7 в tethered-режиме](https://github.com/qwvexm/iOKit-Legacy/wiki/touch4-ios7)
- Поддержка джейлбрейка для 32-битных устройств и версий:
    - iPhone 2G и touch 1 — только 3.1.3
    - iPhone 3G и touch 2 — 4.2.1, 4.1 и 3.1.3
    - iPhone 3GS — поддерживаются все версии (все релизные версии от 3.0 до 6.1.6)
    - Остальные устройства — поддерживаются все версии от 3.1.3 до 9.3.4, с некоторыми исключениями
    - Подробности — на [вики-странице «Jailbreaking»](https://github.com/qwvexm/iOKit-Legacy/wiki/Jailbreaking)

## Поддерживаемые версии ОС/дистрибутивы

#### Поддерживаемые архитектуры: x86_64, arm64

- **macOS** 10.11 и новее
    - Рекомендуется macOS 12.6 и новее
- [**Ubuntu**](https://ubuntu.com/) 22.04 и новее, а также дистрибутивы на основе Ubuntu, например [Linux Mint](https://www.linuxmint.com/)
- [**Fedora**](https://getfedora.org/) 40 и новее, также поддерживаются [Atomic Desktop](https://fedoraproject.org/atomic-desktops/) (Silverblue, Kinoite, [Bazzite](https://bazzite.gg/) и др.)
- [**Debian**](https://www.debian.org/) 12 Bookworm и новее, Sid, а также дистрибутивы на основе Debian
- [**Arch Linux**](https://www.archlinux.org/) и дистрибутивы на основе Arch, например [CachyOS](https://cachyos.org) и [SteamOS](https://store.steampowered.com/steamos/)
- Менее протестированные дистрибутивы: [**openSUSE Tumbleweed**](https://get.opensuse.org/tumbleweed/), [**Gentoo**](https://www.gentoo.org/), [**Void Linux**](https://voidlinux.org/)
#### [Наверх](#)
