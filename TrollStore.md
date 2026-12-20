Приведённый ниже отрывок взят с [ios.cfw.guide](https://ios.cfw.guide/installing-trollstore/). Таблица ниже — упрощённая версия настоящей таблицы из руководства по ссылке.

[TrollStore](https://github.com/opa334/TrollStore) можно установить с помощью опции [SSH Ramdisk](SSH-Ramdisk) в iOKit-Legacy для поддерживаемых устройств, но методы ниже рекомендуются больше.

---

> [!NOTE]
> TrollStore — это **не** джейлбрейк.

TrollStore — это утилита, способная навсегда подписывать и устанавливать любое приложение практически с любыми entitlement с помощью бага CoreTrust. Последние релизы TrollStore (в частности, 2.0 и новее) работают за счёт бага CoreTrust, при котором подписи кода при определённых обстоятельствах проверяются некорректно.

Установка TrollStore — это процесс, который различается в зависимости от того, какое у вас устройство и какая iOS, поэтому ниже приведены разные руководства в зависимости от этого сочетания

> [!NOTE]
> Если ваше устройство работает на iOS 14.0 *beta 1* или раньше, на iOS 16.7.x (за исключением 16.7 RC (20H18)) или на iOS 17.0.1 или новее, оно **никогда** не будет поддерживаться TrollStore.

---

<table>
  <colgroup>
    <col span="1" style="width: 15%;">
    <col span="1" style="width: 15%;">
    <col span="1" style="width: 35%;">
    <col span="1" style="width: 35%;">
  </colgroup>
  <thead>
    <tr>
      <th style="text-align: center; font-weight: bold;">От</th>
      <th style="text-align: center; font-weight: bold;">До</th>
      <th style="text-align: center; font-weight: bold;">arm64 (A8-A11)</th>
      <th style="text-align: center; font-weight: bold;">arm64e (A12-A17/M1-M2)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align: center; font-weight: bold;" colspan="2">14.0 beta 1 и ранее</td>
      <td style="text-align: center;" colspan="2">Не поддерживается</td>
    </tr>
    <tr>
      <td style="text-align: center; font-weight: bold;">14.0 beta 2</td>
      <td style="text-align: center; font-weight: bold;">14.8.1</td>
      <td style="text-align: center;"><a href="https://ios.cfw.guide/installing-trollstore-trollinstallerx">TrollInstallerX</a></td>
      <td style="text-align: center;"><a href="https://ios.cfw.guide/installing-trollstore-trollhelperota">TrollHelperOTA</a></td>
    </tr>
    <tr>
      <td style="text-align: center; font-weight: bold;">15.0</td>
      <td style="text-align: center; font-weight: bold;">15.5 beta 4</td>
      <td style="text-align: center;" colspan="2"><a href="https://ios.cfw.guide/installing-trollstore-trollhelperota">TrollHelperOTA</a></td>
    </tr>
    <tr>
      <td style="text-align: center; font-weight: bold;">15.5</td>
      <td style="text-align: center; font-weight: bold;">15.5</td>
      <td style="text-align: center;"><a href="#trollrestore">TrollRestore</a></td>
      <td style="text-align: center;"><a href="https://ios.cfw.guide/installing-trollstore-trollhelperota">TrollHelperOTA</a></td>
    </tr>
    <tr>
      <td style="text-align: center; font-weight: bold;">15.6 beta 1</td>
      <td style="text-align: center; font-weight: bold;">15.6 beta 3</td>
      <td style="text-align: center;" colspan="2"><a href="https://ios.cfw.guide/installing-trollstore-trollhelperota">TrollHelperOTA</a></td>
    </tr>
    <tr>
      <td style="text-align: center; font-weight: bold;">15.6 beta 4</td>
      <td style="text-align: center; font-weight: bold;">16.7 RC</td>
      <td style="text-align: center;" colspan="2"><a href="#trollrestore">TrollRestore</a></td>
    </tr>
    <tr>
      <td style="text-align: center; font-weight: bold;">16.7</td>
      <td style="text-align: center; font-weight: bold;">16.7.16</td>
      <td style="text-align: center;" colspan="2">Не поддерживается</td>
    </tr>
    <tr>
      <td style="text-align: center; font-weight: bold;">17.0 beta 1</td>
      <td style="text-align: center; font-weight: bold;">17.0</td>
      <td style="text-align: center;" colspan="2"><a href="#trollrestore">TrollRestore</a></td>
    </tr>
    <tr>
      <td style="text-align: center; font-weight: bold;" colspan="2">17.0.1 и новее</td>
      <td style="text-align: center;" colspan="2">Не поддерживается</td>
    </tr>
  </tbody>
</table>

### TrollInstallerX

Вы можете сделать сайдлоад [TrollInstallerX](https://github.com/alfiecg24/TrollInstallerX/releases/latest) с помощью опции «Sideload IPA» в iOKit-Legacy. Либо следуйте руководству по ссылке выше и используйте для сайдлоада такие инструменты, как [iloader](https://iloader.app/) или [PlumeImpactor](https://github.com/claration/impactor).

### TrollRestore

TrollRestore доступен непосредственно в iOKit-Legacy. Если ваша версия iOS поддерживается, в главном меню появится опция «Install TrollStore».
