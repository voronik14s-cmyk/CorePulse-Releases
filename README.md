<p align="center">
  <img src="docs/logo.png" alt="CorePulse Logo" width="104" height="104" />
</p>

<h1 align="center">CorePulse</h1>

<p align="center">
  <strong>Универсальный центр мониторинга, управления вентиляторами и помпой СЖО, реального FPS и оптимизации ПК</strong>
</p>

<p align="center">
  <strong><a href="https://github.com/voronik14s-cmyk/CorePulse-Releases/releases/latest/download/CorePulse.exe">⬇ Скачать CorePulse.exe (v1.5.1)</a></strong>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <strong><a href="https://voronik14s-cmyk.github.io/CorePulse-Releases/">Сайт проекта</a></strong>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <strong><a href="https://www.virustotal.com/gui/file/28266155023168e53cd60c13c603e36f617d47e46ec566dfc4046f33229535e1">🛡 VirusTotal: 0 / 67</a></strong>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <strong><a href="https://github.com/voronik14s-cmyk/CorePulse-Releases/releases">Все релизы</a></strong>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <strong><a href="https://github.com/voronik14s-cmyk/CorePulse-Releases/issues">Поддержка и идеи</a></strong>
</p>

<p align="center">
  <code>Windows 10 / 11 (x64)</code> &nbsp;·&nbsp;
  <code>1 портативный файл (без .NET)</code> &nbsp;·&nbsp;
  <code>RU · EN · DE · ES · FR · ZH</code> &nbsp;·&nbsp;
  <code>Modern &amp; Retro</code> &nbsp;·&nbsp;
  <code>Бесплатно</code>
</p>

<p align="center">
  <img src="docs/preview.png" alt="CorePulse Modern UI" width="900" />
</p>

### Скриншоты интерфейса

| Стиль Retro (минимализм и живые графики) | Управление вентиляторами ПК и помпой СЖО |
| :---: | :---: |
| <img src="docs/preview_retro.png" alt="CorePulse Retro UI" width="440" /> | <img src="docs/preview_fans.png" alt="CorePulse Fan & AIO Pump Control" width="440" /> |
| **Паспорт CPU / GPU / RAM (SPD) и здоровье SSD** | **Оптимизация Windows 10/11 (14 твиков + очистка)** |
| <img src="docs/preview_specs.png" alt="CorePulse Hardware Passport" width="440" /> | <img src="docs/preview_optimizer.png" alt="CorePulse Windows Optimizer" width="440" /> |

#### Карточка сборки ПК в 1 клик (`1600×900` PNG, без серийных номеров)
> За создание такой карточки отвечает **кнопка камеры (📷)** в правом верхнем углу Главного экрана (или кнопки **«Копировать карточку» / «Сохранить PNG»** во вкладке *«Датчики ПК → Паспорт»*). Удобно отправлять в Discord, Telegram и на форумы через `Ctrl+V`.

<p align="center">
  <img src="docs/preview_card.png" alt="CorePulse PC Build Card PNG" width="900" />
</p>

---

## Быстрый старт (без установки .NET)

1. Скачайте автономный файл **[CorePulse.exe (v1.5.1)](https://github.com/voronik14s-cmyk/CorePulse-Releases/releases/latest/download/CorePulse.exe)** — установка не требуется, всё в одном `.exe`.
2. Запустите `CorePulse.exe` на любом ПК или ноутбуке с **Windows 10 / 11 (x64)**.
3. Для полного доступа к вентиляторам материнской платы, помпе СЖО, чипам ОЗУ (SPD) и реальному ETW FPS нажмите в приложении **`[ ЗАПУСТИТЬ ОТ АДМИНА ]`**.

> **Проверка безопасности (VirusTotal — `0 / 67` чисто):**  
> Ни один из 67 антивирусов не обнаружил угроз — **[открыть официальный отчёт VirusTotal](https://www.virustotal.com/gui/file/28266155023168e53cd60c13c603e36f617d47e46ec566dfc4046f33229535e1)**.  
> Если Windows SmartScreen покажет предупреждение для нового независимого приложения без платной EV-подписи, нажмите **«Подробнее» → «Выполнить в любом случае»**.
> ```text
> SHA-256 (v1.5.1): 33afac435fd691b16969f8cdcc355b197f84b1a321d80e4b0be882a6e8b8d2e4
> ```
>
> <details>
> <summary>Показать скриншот проверки VirusTotal (0 / 67)</summary>
> <br/>
> <img src="docs/virustotal.png" alt="CorePulse VirusTotal 0/67 Clean" width="840" />
> </details>

---

## Заменяет 5 программ одним лёгким файлом

### 1. Мониторинг ПК, адаптивная 3D-модель и паспорт CPU / GPU / RAM / SSD
- Полная телеметрия **AMD / Intel / NVIDIA**, материнской платы, кулеров, уровня шума (`~дБА`) и системных режимов питания Windows.
- **Паспорт железа уровня CPU-Z / GPU-Z:** архитектура, кэши L1/L2/L3 (`3D V-Cache`), инструкции CPUID (`AVX-512`, `AVX2`), вендор видеокарты, CUDA-ядра, VBIOS, шина PCIe, подробности каждого слота ОЗУ + **определение чипов памяти (Hynix / Samsung / Micron) из SPD EEPROM** через WHQL-драйвер `PawnIO`.
- **Здоровье SSD (S.M.A.R.T.):** остаточный ресурс `%`, температура, записанные `TBW`, часы наработки + **защита от перегрева CPU/GPU** с уведомлениями.
- **Карточка сборки ПК в 1 клик (кнопка камеры 📷):** мгновенно создаёт и копирует в буфер обмена (или сохраняет в PNG `1600×900`) стильную карточку с CPU, GPU, чипами ОЗУ, SSD и охлаждением — без серийных номеров (`Privacy Safe`).
- **9 адаптивных 3D-моделей ПК и ноутбуков** под реальные комплектующие + загрузка своего фото.

### 2. Индивидуальное управление каждым вентилятором ПК и помпой СЖО
- Управление всеми PWM-разъёмами материнской платы (**Nuvoton / ITE / Fintek / ASUS EC / Gigabyte EC**), USB-контроллерами СЖО (**Corsair / NZXT Kraken / Aquacomputer / Razer**) и отдельными вентиляторами GPU.
- **3 режима для каждого канала:** `BIOS / Авто`, `Вручную %` и `Кривая °C` по датчику **CPU**, **GPU** или **MAX (CPU/GPU)**.
- **Защита помпы СЖО (минимум 35%)**, кнопка **`Тест 3с`** для мгновенного поиска нужного разъёма, переименование каналов, глобальные пресеты (*Тихий / Баланс / Максимум / Сброс в BIOS*) и безопасный возврат в BIOS при закрытии.

### 3. Реальный FPS (ETW) и конструктор игрового HUD (`Ctrl+Shift+O`)
- Считает кадры напрямую из ядра Windows (ETW: DXGI / D3D9 / DxgKrnl) — **без инжекта DLL и безопасно для античитов**.
- Показывает **FPS, AVG, 1% Low, 0.1% Low, Frametime** и график стабильности кадра.
- Полный конструктор оверлея: вертикальный/горизонтальный вид, масштаб 65%–180%, прозрачность фона до 0%, выбор каждого датчика.

### 4. Безопасный разгон GPU + 5-точечная кривая вентиляторов (Fan Curve)
- Power Limit (Вт), Core / Memory Clock Offset, сохранение профилей, мгновенный сброс в сток и интерактивный график кривой вентиляторов GPU.

### 5. Подсветка комплектующих (OpenRGB SDK)
- Управление RGB/ARGB всех комплектующих через OpenRGB SDK с режимом **синхронизации цвета с температурой CPU или GPU**.

### 6. Оптимизация Windows, автозагрузка, очистка ОЗУ и драйверы
- **14 безопасных обратимых твиков Windows 10/11** (Игры и FPS, Система, Приватность, Сеть), Игровой пресет и откат к стандарту Windows.
- Менеджер автозагрузки Windows, освобождение ОЗУ (`RAM Trim`), очистка Temp, сброс DNS и категоризированный менеджер драйверов.

### 7. Два стиля интерфейса (`Modern` и `Retro`), 6 языков и автообновление
- Мгновенное переключение между **Modern (Crimson Pro)** и **Retro CRT** + 7 цветовых палитр.
- **6 языков на лету:** Русский, English, Deutsch, Español, Français, 简体中文.
- **Системный трей**, автозапуск с Windows и **автообновление в 1 клик** прямо из этого репозитория.

---

## English Summary

**CorePulse** is a free, portable, all-in-one Windows 10/11 (x64) desktop utility replacing multiple heavy vendor suites:
- Real-time hardware telemetry + **CPU / GPU / RAM (SPD IC/Die) / SSD S.M.A.R.T.** inspector
- **Per-channel PC Fan & AIO Pump speed control** (Manual %, BIOS Auto, CPU/GPU curves, 35% pump safety floor, 3s fan identify test)
- **Anti-cheat-safe ETW FPS monitor** (`FPS`, `AVG`, `1% / 0.1% Low`, `Frametime`) & customizable in-game HUD (`Ctrl+Shift+O`)
- **GPU Overclocking & 5-point Fan Curve**, **OpenRGB** temperature-synced lighting, **14 reversible Windows optimizations**, driver manager & 1-click auto-updater
- Live **Modern & Retro** UI styles + **6 languages** (`EN`, `RU`, `DE`, `ES`, `FR`, `ZH`)

**Download:** [CorePulse.exe (Latest Release)](https://github.com/voronik14s-cmyk/CorePulse-Releases/releases/latest/download/CorePulse.exe)

---

## Обратная связь / Issues

Нашли ошибку или есть идея для новой функции? Создайте обращение во вкладке **[Issues](https://github.com/voronik14s-cmyk/CorePulse-Releases/issues)** — укажите модель процессора, видеокарты, материнской платы и приложите скриншот.

---

## Лицензия

CorePulse распространяется как бесплатное программное обеспечение (**Freeware**, см. [LICENSE](LICENSE)). Исходный код является закрытым; данный репозиторий предназначен исключительно для публичных релизов, документации и обратной связи.
