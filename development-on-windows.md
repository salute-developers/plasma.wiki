# Развёртка plasma на Windows через WSL 2

WSL 2 (Windows Subsystem for Linux) — оболочка, позволяющая запустить полноценный Linux внутри Windows без виртуальной машины. Именно через неё рекомендуется работать с plasma на Windows.

**Требования:** Windows 10 версии 2004 и выше (сборка 19041+) или Windows 11.

---

## 1. Установка WSL 2 и Ubuntu

### Вариант 1 — через PowerShell

Открываем PowerShell **от имени администратора** и выполняем:

```powershell
wsl --install
```

Перезагружаем компьютер. По умолчанию установится Ubuntu.

### Вариант 2 — через Microsoft Store

1. Открываем Microsoft Store
2. Ищем **WSL** → нажимаем «Получить»
3. Ищем **Ubuntu** (рекомендуется последняя LTS-версия) → нажимаем «Получить»

### Если при первом запуске Ubuntu выдаёт ошибку `0x80370102`

**Причина 1.** Конфликт с Hyper-V:

- В поиске Windows найдите «Включение или отключение компонентов Windows»
- Снимите галочки с **Hyper-V**
- Убедитесь, что галочка **Подсистема Windows для Linux** стоит

**Причина 2.** Версия WSL по умолчанию — 1:

```powershell
wsl --set-default-version 2
```

После этого снова откройте Ubuntu — должна пойти установка, создайте имя пользователя и пароль.

---

## 2. Проверка версии Ubuntu

В терминале Ubuntu:

```bash
lsb_release -a
```

Если версия **18.\*.\*** — обновляем:

```bash
sudo apt purge snapd
sudo apt update
sudo apt list --upgradable
sudo apt upgrade -y
sudo apt install update-manager-core
sudo do-release-upgrade
```

Проверяем результат:

```bash
lsb_release -a
```

---

## 3. Ограничение дискового расширения WSL (рекомендуется)

WSL расширяет занимаемое место на диске, но не возвращает его при удалении файлов. Чтобы ограничить максимальный размер, создайте файл `C:\Users\<ваш пользователь>\.wslconfig`:

```ini
[wsl2]
memory=16GB
```

Перезапускаем WSL:

```powershell
wsl --shutdown
```

Затем снова открываем Ubuntu и проверяем через `htop`.

---

## 4. Настройка окружения

### 4.1 Oh My Zsh

```bash
sudo apt install zsh
zsh --version
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

На вопрос о смене оболочки по умолчанию отвечаем `Y`.

### 4.2 nvm и Node.js

Устанавливаем nvm:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
```

Чтобы nvm был доступен после каждого перезапуска WSL, добавляем его в плагины zsh:

```bash
vim ~/.zshrc
```

Меняем строку `plugins=` на:

```
plugins=(git nvm)
```

Устанавливаем нужную версию Node.js. Для plasma актуальная версия указана в `.nvmrc` в корне репозитория:

```bash
nvm install
nvm use
```

### 4.3 Docker Desktop

1. Скачиваем **Docker Desktop** с официального сайта и устанавливаем на Windows
2. При установке включаем галочку **Use WSL 2 instead of Hyper-V**
3. После установки открываем Docker Desktop → **Settings → Resources → WSL Integration**
4. Включаем «Enable integration with my default WSL distro» и активируем Ubuntu

---

## 5. VS Code

Для работы с plasma в WSL рекомендуется **VS Code**, а не WebStorm. WebStorm некорректно обрабатывает симлинки внутри WSL (например, `.babelrc.js`), что вызывает ошибки при запуске Storybook.

Запускаем VS Code прямо из WSL:

```bash
cd ~/projects/plasma
code .
```

VS Code автоматически предложит установить расширение **WSL**. После этого переключите следующие расширения в режим WSL вручную (через настройки расширения):

- Docker
- ESLint
- GitLens / Git Blame
- IntelliCode
- Prettier

---

## 6. Клонирование plasma

```bash
# Клонируем репозиторий
git clone git@github.com:salute-developers/plasma.git
cd plasma
```

> Полный список команд и воркспейсов смотрите в корневом `README.md` репозитория.

---

## 7. Шаринг SSH-ключей из Windows в WSL

Если SSH-ключи уже созданы в Windows, их можно пробросить в WSL. Открываем `/etc/fstab` в Ubuntu:

```bash
sudo vim /etc/fstab
```

Добавляем строку:

```
# WSL2 SSH share
C:\Users\<windows-user>\.ssh\    /home/<wsl-user>/.ssh    drvfs    rw,noatime,uid=1000,gid=1000,case=off,umask=0077,fmask=0177    0    0
```

Перезапускаем WSL:

```powershell
wsl --shutdown
```
