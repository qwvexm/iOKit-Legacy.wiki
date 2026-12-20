**Джейлбрейк (Jailbreaking)** — это процесс снятия ограничений с вашего iOS-устройства, дающий доступ ко многим функциям, доступным только тогда, когда устройство считается «взломанным» (jailbroken), включая [Cydia](https://www.theapplewiki.com/wiki/Cydia.app) и твики для джейлбрейка.

Подробнее о джейлбрейке и его типах читайте на [странице The Apple Wiki](https://theapplewiki.com/wiki/Jailbreak).

iOKit-Legacy может сделать джейлбрейк всех 32-битных iOS-устройств на версиях с 3.1 по 9.3.4 (с 3.0 по 6.1.6 для 3GS) с некоторыми исключениями. Подробнее о поддерживаемых версиях — выберите метод ниже.

**Если вы хотите сделать джейлбрейк только для того, чтобы выполнить даунгрейд, перейдите к разделу [Sideload Method](Jailbreaking#Sideload-Method).**

Рассматриваются три метода джейлбрейка устройства с помощью iOKit-Legacy:

## Ramdisk Method

Этот метод используется в redsn0w при джейлбрейке устройств. Он не стирает данные с устройства, но резервное копирование всё равно рекомендуется.

Для устройств A5 этот метод требует использования checkm8-a5, для которого нужны Arduino+USB Host Shield или Raspberry Pi Pico. По возможности рекомендуется вместо этого выбирать другие методы.

В iOKit-Legacy это можно сделать с помощью [опции «Jailbreak Device»](Jailbreaking-with-iOKit-Legacy) в главном меню. Этот метод предназначен только для 32-битных устройств.

## Custom IPSW Method

Этот метод используется в sn0wbreeze при джейлбрейке устройств. Он стирает все данные с устройства, чтобы прошить IPSW.

В iOKit-Legacy это можно сделать с помощью [опции «Restore/Downgrade»](Restore-Downgrade) в главном меню, включив Jailbreak Option. Этот метод предназначен только для 32-битных устройств.

## Sideload Method

Этот метод заключается в сайдлоаде приложения для джейлбрейка на устройство с помощью Apple ID и использовании этого приложения для джейлбрейка устройства.

В iOKit-Legacy сайдлоад можно выполнить на устройствах с iOS 6 и новее с помощью [опции «Sideload IPA»](Sideloading-on-Linux) в главном меню или с помощью таких инструментов, как PlumeImpactor. Этот метод подходит как для 32-битных, так и для 64-битных устройств.

- Скачайте IPA инструмента для джейлбрейка из таблицы ниже, затем сделайте его сайдлоад на ваше устройство с помощью [iloader](https://iloader.app/), [PlumeImpactor](https://github.com/claration/impactor) или самого iOKit-Legacy (который использует plumesign из PlumeImpactor).
- [Исправление проблем при использовании Sideloadly на iOS 8 и другие советы по сайдлоаду/установке IPA-файлов](https://www.reddit.com/r/LegacyJailbreak/comments/1bfw5ej/tutorial_fixing_issues_with_using_sideloadly_on/)
- Если какие-либо из сайтов перестанут работать и вы не сможете получить IPA, загляните в [LegacyJailbreak Archives](https://mega.nz/folder/k4FAXCIB#Fk7pxs6ikYzL3YBvAGX5ig)
- Вы также можете использовать [jailbreaks.app Legacy](https://jailbreaks.app/legacy.html), но это будет работать только если jailbreaks.app подписан.

<table>
    <thead>
        <tr>
            <th>Устройство</th>
            <th>Текущая версия</th>
            <th>Джейлбрейки</th>
        </tr>
    </thead>
    <tbody>
        <tr><td rowspan=4>32-битные устройства</td></tr>
        <tr>
            <td>iOS 6.0 – 6.1.6</td>
            <td><a href="https://github.com/qwvexm/aquila-app">aquila-app</a></td>
        </tr>
        <tr>
            <td>iOS 7.0 – 9.3.6</td>
            <td><a href="https://github.com/qwvexm/EverPwnage">EverPwnage</a></td>
        </tr>
        <tr>
            <td>iOS 10.0 – 10.3.4</td>
            <td><a href="https://github.com/staturnzz/socket">socket</a></td>
        </tr>
    </tbody>
</table>

## Другие методы

<table>
    <thead>
        <tr>
            <th>Устройство</th>
            <th>Текущая версия</th>
            <th>Джейлбрейки</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=4>32-битные устройства</td>
        </tr>
        <tr>
            <td>iOS 4.3 – 7.1.2</td>
            <td><a href="https://ios.cfw.guide/installing-aquila">Aquila</a>[2]</td>
        </tr>
        <tr>
            <td>iOS 7.1 – 7.1.2</td>
            <td><a href="https://ios.cfw.guide/using-lyncis/">Lyncis</a>[1]</td>
        </tr>
        <tr>
            <td>iOS 8.0 – 9.3.6</td>
            <td><a href="https://ios.cfw.guide/using-carbon">Carbon</a>[1]</td>
        </tr>
        <tr>
            <td rowspan=12>64-битные устройства (arm64)</td>
        </tr>
        <tr>
            <td>iOS 8.0 – 8.4.1</td>
            <td><a href="https://ios.cfw.guide/installing-wtfis">wtfis</a></td>
        </tr>
        <tr>
            <td rowspan=2>iOS 9.0 – 9.1</td>
        </tr>
        <tr><td><a href="https://ios.cfw.guide/installing-pangu9/">Pangu9</a>[3]</td></tr>
        <tr>
            <td>iOS 9.2 – 9.3.5</td>
            <td><a href="https://ios.cfw.guide/installing-kok3shi9">kok3shi9</a></td>
        </tr>
        <tr>
            <td>iOS 10.0 – 10.3.3</td>
            <td><a href="https://qwvexm.github.io/tns/">TNS</a>[1]</td>
        </tr>
        <tr>
            <td>iOS 11.0 – 11.4.1</td>
            <td><a href="https://ios.cfw.guide/installing-electra/">Electra</a></td>
        </tr>
        <tr>
            <td>iOS 12.0 – 13.7</td>
            <td><a href="https://ios.cfw.guide/installing-amethyst/">Amethyst</a></td>
        </tr>
        <tr>
            <td>iOS 14.0 – 14.8.1</td>
            <td><a href="https://ios.cfw.guide/installing-taurine/">Taurine</a></td>
        </tr>
        <tr>
            <td>iOS 15.0 – 18.7.1</td>
            <td><a href="https://ios.cfw.guide/installing-dopamine/">Dopamine</a></td>
        </tr>
    </tbody>
</table>

- [1] Для этого джейлбрейка сайдлоад не нужен. Просто откройте сайт на вашем iOS-устройстве в Safari.
- [2] Для этого джейлбрейка сайдлоад не используется. Нужно подключить ваше iOS-устройство и запустить джейлбрейк на ПК/Mac.
- [3] Работает только на старых версиях macOS (10.14 Mojave и старше)
  
