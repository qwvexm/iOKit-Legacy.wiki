### Проверка наличия Python 3 на старых версиях macOS

Перейдите на страницу [Python 3 on older macOS](Python-3-on-older-macOS)

---

### Ручной запуск wikiproxy

iOKit-Legacy автоматически использует wikiproxy, когда нужны ключи прошивок, поэтому эти шаги требуются, только если вы хотите запустить wikiproxy вручную (например, при использовании другого приложения, которому нужны ключи прошивок).

**Не рекомендуется запускать wikiproxy вручную, если вы будете использовать iOKit-Legacy.**

### Ручной запуск wikiproxy (Go)

1. Скачайте wikiproxy для вашей платформы и архитектуры здесь: https://github.com/qwvexm/wikiproxy-go/releases
1. Распакуйте zip-файл и откройте окно Терминала.
1. Перейдите с помощью `cd` в каталог распаковки и выполните `./main` (или `./main-ipw` для альтернативы с iPhone Wiki)
1. Оставьте wikiproxy запущенным в этом окне Терминала.

### Ручной запуск wikiproxy (Python)

1. Установите wikiproxy:

   ```sh
   python3 -m pip install git+https://github.com/m1stadev/wikiproxy.git
   ```

   Либо, если у вас установлен `pipx`:

   ```sh
   pipx install git+https://github.com/m1stadev/wikiproxy.git
   ```

- **Примечание:** если вы используете **Python 3.8 или 3.9** либо работаете на macOS 10.11 El Capitan, замените `m1stadev` на `qwvexm` в командах выше. 
    - Форк `qwvexm` обеспечивает совместимость со старыми версиями Python и устаревшими версиями macOS.
    - Форк `qwvexm` совместим с версиями Python с 3.8 по 3.13.

2. Запустите wikiproxy:

   ```sh
   wikiproxy
   ```

   Если команда не найдена, выполните:

   ```sh
   source ~/.profile
   ```

   Если она всё ещё не найдена, запустите её напрямую:

   ```sh
   ~/.local/bin/wikiproxy
   ```

3. Оставьте wikiproxy запущенным в этом окне Терминала.
