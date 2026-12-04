[English](README.md) | **Русский**

<div align="center">
  <h1 style="border-bottom: none">CodeContext Desktop</h1>
  <p>Портативное настольное приложение <strong>CodeContext</strong> для Windows, macOS и Linux: собирает локальные репозитории и Git-диффы в контекст для LLM с прямым доступом к ФС и Git CLI.</p>
  <p>
    <a href="https://github.com/CogniDevs/codecontext-desktop/releases"><img src="https://img.shields.io/badge/Скачать-Releases-0078D4?style=for-the-badge&logo=github" alt="Download Releases" /></a>
    <img src="https://img.shields.io/badge/Rust-tao_%2B_wry_%2B_axum-DEA584?style=for-the-badge&logo=rust&logoColor=white" alt="Rust" />
    <img src="https://img.shields.io/badge/UI-Angular_(rust--embed)-DD0031?style=for-the-badge&logo=angular&logoColor=white" alt="Angular" />
  </p>
  <p>
    <a href="#возможности-desktop-версии">Возможности</a> •
    <a href="#архитектура">Архитектура</a> •
    <a href="#системные-требования">Требования</a> •
    <a href="#сборка">Сборка</a>
  </p>
</div>

Поставляется в виде единого исполняемого файла со встроенным веб-интерфейсом; внешние рантаймы (Node.js, Python) не требуются.

---

## Возможности Desktop-версии

- **Прямой доступ к файловой системе:** прямое сканирование любых директорий без ограничений браузерных API и диалогов подтверждения доступа к файлам.
- **Режим Git Diff (Дельта-контекст):** генерация сжатого патча реальных изменений репозитория (`git diff -U<n>`) вместо отправки всего кода, что экономит до 95-98% токенов при ревью и доработках.
- **Синхронизация с Git Status:** автоматическое обнаружение и выделение только изменённых, новых или модифицированных файлов.
- **Системные диалоги:** нативный выбор папок проектов и путей сохранения через системный File Picker (`rfd`).
- **Авто-слежение (File Watcher):** отслеживание изменений на диске и автоматическое обновление превью контекста на лету.
- **Полная автономность:** веб-интерфейс и вычислительное ядро упакованы в один файл, интернет для работы не требуется.

---

## Архитектура

```mermaid
flowchart LR
  UI["Встроенный Angular UI (dist_ui/ через rust-embed)"] --> Wry["tao + wry Native WebView"]
  Wry --> Axum["axum + tokio локальный API (127.0.0.1)"]
  Axum --> Core["codecontext-core (Tree-sitter AST, tiktoken, маскирование)"]
  Axum --> FS["Прямой доступ к ФС и Git CLI (git diff / status)"]
```

- **Оконная система:** `tao` (кроссплатформенное создание окон).
- **GUI-рендерер:** `wry` (нативный системный движок: WebView2 на Windows, WebKitGTK на Linux, WKWebView на macOS).
- **Локальный бэкенд:** `axum` + `tokio` (локальный HTTP API на случайном порту `127.0.0.1`).
- **Вычислительное ядро:** прямое подключение крейта `codecontext-core` (Tree-sitter, токенизация `tiktoken`, маскирование секретов, скелетонизация).
- **Вшивание ассетов:** Angular-бандл интерфейса (`dist_ui/`) встраивается в бинарник через `rust-embed`.

---

## Системные требования

### Для запуска
- **Windows:** Windows 10/11 (компонент WebView2 Runtime, предустановлен в системе).
- **macOS:** macOS 11 (Big Sur) или новее.
- **Linux:** установленные системные пакеты WebKitGTK и GTK-3:
  - **Ubuntu / Debian / Mint:** `sudo apt install -y libwebkit2gtk-4.1-0 libgtk-3-0`
  - **Fedora / RHEL:** `sudo dnf install -y webkit2gtk4.1 gtk3`
  - **Arch Linux / Manjaro:** `sudo pacman -S webkit2gtk-4.1 gtk3`

### Для сборки из исходников
- **Rust:** `stable` (1.78+)
- Скомпилированный UI в папке `dist_ui/` (скачивается из релизов `codecontext-web` или собирается вручную).
- Зависимости для Linux:
  ```bash
  sudo apt-get update
  sudo apt-get install -y libwebkit2gtk-4.1-dev libgtk-3-dev libsoup-3.0-dev javascriptcoregtk-4.1-dev
  ```

---

## Сборка

Репозиторий `codecontext-core` должен находиться по относительному пути `../codecontext-core`.

1. **Подготовка интерфейса:**  
   Поместите собранные файлы веб-интерфейса в папку `dist_ui/` в корне проекта (внутри должен лежать `dist_ui/index.html`).

2. **Компиляция релиза:**
   ```bash
   cargo build --release
   ```

Готовый бинарник:
- **Windows:** `target/release/codecontext-desktop.exe`
- **Linux / macOS:** `target/release/codecontext-desktop`

На Windows бинарник собирается в оконной подсистеме без открытия фонового окна терминала.

---

## Конфигурация

Пользовательские настройки, пресеты промптов и правила хранятся в стандартных системных каталогах:
- **Windows:** `%APPDATA%\CodeContext\`
- **Linux:** `~/.config/CodeContext/`
- **macOS:** `~/Library/Application Support/CodeContext/`
