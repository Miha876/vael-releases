<div align="center">
  <img src="icons/icon.png" alt="Vael Logo" width="108" height="108" />

  <h1>Vael — Aion 2 Daevanion Optimizer</h1>

  <p>
    <strong>Официальный репозиторий релизов Vael — алгоритмического оптимизатора досок Даэваниона для Aion 2.</strong>
  </p>

  <p>
    <a href="https://github.com/Miha876/vael-releases/releases/latest">
      <img src="https://img.shields.io/github/v/release/Miha876/vael-releases?label=Download%20Latest&style=for-the-badge&color=10b981" alt="Latest Release" />
    </a>
    <img src="https://img.shields.io/badge/Windows-x64-0078D6?style=for-the-badge&logo=windows" alt="Windows x64" />
    <img src="https://img.shields.io/badge/Rust%20%2B%20Tauri-v2-f97316?style=for-the-badge&logo=tauri" alt="Rust + Tauri v2" />
    <a href="https://vael-web.vercel.app">
      <img src="https://img.shields.io/badge/Website-vael--web.vercel.app-6366f1?style=for-the-badge&logo=vercel" alt="Website" />
    </a>
  </p>
</div>

---

## Быстрый старт

1. Откройте [последний релиз](https://github.com/Miha876/vael-releases/releases/latest).
2. Скачайте **`Vael_<version>_x64-setup.exe`** (рекомендуется) или **`Vael_<version>_x64-portable.zip`**.
3. При желании проверьте целостность файла по `SHA256SUMS.txt`:
   ```powershell
   Get-FileHash .\Vael_0.3.0_x64-setup.exe -Algorithm SHA256
   ```

---

## Как выглядит Vael

> Сюда также можно добавить демонстрационный GIF (`docs/assets/demo.gif`) с работой оверлея и расчётом маршрута.

| Оптимизатор маршрута | Click-through оверлей поверх игры (`F9`) | Активация лицензии |
| :---: | :---: | :---: |
| ![Vael Main Window](docs/assets/main.jpg) | ![Vael Overlay](docs/assets/overlay.jpg) | ![Vael Login](docs/assets/login.jpg) |

---

## Installer (`Setup.exe`) vs Portable (`.zip`)

| Критерий | Installer (`Vael_x.y.z_x64-setup.exe`) | Portable (`Vael_x.y.z_x64-portable.zip`) |
| :--- | :---: | :---: |
| **Установка** | Установщик NSIS (RU / EN), ярлык в меню Пуск | Распакуйте ZIP и запустите `Vael.exe` |
| **Автообновления** | Встроенные в 1 клик (с проверкой подписи) | Уведомление + ссылка на скачивание нового ZIP |
| **Где лежат профили** | `%LOCALAPPDATA%\com.vael.aion2` | Папка `data/` рядом с `Vael.exe` |
| **Удаление** | Через «Установка и удаление программ» | Просто удалить папку |
| **Кому подходит** | **Большинству пользователей** | Тем, кто носит софт в отдельной папке / на флешке |

---

## Возможности

- **6 досок Даэваниона** — точный расчёт кратчайших и наиболее выгодных маршрутов.
- **Автоопределение доски (100%)** — находит сетку и калибровку автоматически.
- **Windows OCR (EN / RU)** — распознавание описаний клеток без сторонних библиотек.
- **Click-through оверлей (`F9`)** — накладывает маршрут поверх игры, полностью пропускает клики мыши и скрывается при Alt-Tab.
- **Общий бюджет** — распределение очков сразу по нескольким доскам с максимальной суммарной ценностью.
- **Автообновления** — проверка и установка новых версий прямо внутри приложения.

---

## FAQ по античиту

**Взаимодействует ли Vael с памятью или файлами игры?**
Нет. Vael не читает память процесса Aion 2, не внедряет DLL и не меняет файлы клиента. Для сканирования используется только захват изображения с экрана и встроенный Windows OCR, а оверлей (`F9`) — это обычное прозрачное окно Windows поверх экрана.

**Что делать, если Windows SmartScreen предупреждает о неизвестном издателе?**
Все официальные сборки компилируются на чистых серверах GitHub Actions. Нажмите «Подробнее → Выполнить в любом случае» и при желании сверьте хэш файла с `SHA256SUMS.txt`.

---

<div align="center">
  <h3>Built with Google Antigravity</h3>
  <p>Создано с помощью <strong>Google Antigravity</strong> · <a href="https://vael-web.vercel.app">vael-web.vercel.app</a></p>
</div>
