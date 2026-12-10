<img width="1434" height="920" alt="ProScope_20261210_234417" src="https://github.com/user-attachments/assets/10bae7a9-e299-4bbc-a10d-0826be01838e" />
<img width="1434" height="920" alt="ProScope_20261210_234410" src="https://github.com/user-attachments/assets/a7984e8c-03a5-493d-ad38-451377b93225" />
<img width="1434" height="920" alt="ProScope_20261210_234405" src="https://github.com/user-attachments/assets/2c417861-fd06-4bba-b703-1fe7abe8ccbf" />
<img width="1434" height="920" alt="ProScope_20261210_234307" src="https://github.com/user-attachments/assets/c0ab987b-ae35-44b5-a823-0408b62963ec" />
<img width="1434" height="920" alt="ProScope_20261210_233922" src="https://github.com/user-attachments/assets/df5cddf3-e344-494b-9b9a-c94580d36908" />
<img width="1434" height="920" alt="ProScope_20261210_233856" src="https://github.com/user-attachments/assets/92d036b4-7d15-4d4a-9cfa-e56db3a4b1b0" />
<img width="1434" height="920" alt="ProScope_20261210_233839" src="https://github.com/user-attachments/assets/5b0779b0-0946-43f8-b286-0bdf27f113f7" />
<img width="1434" height="920" alt="ProScope_20261210_233718" src="https://github.com/user-attachments/assets/1031520b-0712-4504-a147-7ea9bd2d88ae" />
<img width="1424" height="920" alt="ProScope_20261210_233658" src="https://github.com/user-attachments/assets/56dc54ba-fa44-4e7f-a4e6-75dc1f5afccc" />
<img width="1404" height="920" alt="ProScope_20261210_233640" src="https://github.com/user-attachments/assets/421348f2-0a63-4fd0-b1b1-6fa0cb94504a" />
<img width="1400" height="920" alt="ProScope_20261210_233634" src="https://github.com/user-attachments/assets/7820844b-cb9b-4c5a-ac7d-323e5c00d8a5" />

# 🖥️ Zeeweii Pro Oscilloscope Studio (by Kylesha.Yura)

**Платформа:** Windows 10 / 11 (x64) | **Версія:** 1.0.0 | **Мови:** Українська, English, Русский, 简体中文


Повноцінна програма для ПК для роботи з портативними осцилографами **Zeeweii DSO3D12 / DSO2512G** (на базі модифікованої прошивки **ZeeTweak**). Виводить живий сигнал у реальному часі на великий екран монітора, виконує автоматичні вимірювання за 15 параметрами та містить вбудований прошивальник.

*(A full-featured PC software suite for **Zeeweii DSO3D12 / DSO2512G** portable oscilloscopes powered by **ZeeTweak** firmware. Provides real-time waveform streaming, 15 automated measurements, FFT spectrum analyzer, cursors, and a built-in firmware flasher.)*

---

## ✨ Основні можливості / Key Features

* **📡 Живий потік даних (Real-Time Stream):** Плавне відображення осцилограм із двох каналів одночасно або швидкий дзеркальний режим екрана приладу (LCD).
* **📊 15 автоматичних вимірювань:** Частота, період, тривалість позитивного/негативного імпульсу (`+T`, `-T`), шпаруватість (`+Duty`, `-Duty`), розмах (`PkPk`), амплітуда (`Amp`), `Max`, `Min`, `Top`, `Base`, середнє значення (`Avg`), справжнє середньоквадратичне (`RMS`) та час наростання фронту (`Rise`).
* **📏 Вимірювальні курсори (`ΔT` / `ΔV`):** Ручні вертикальні та горизонтальні курсори для точного вимірювання часових інтервалів, частоти (`1/ΔT`) та перепадів напруги.
* **📈 Спектральний аналізатор (БПФ / FFT):** Побудова частотного спектра сигналу в реальному часі.
* **🎯 Програмний тригер:** Фіксація сигналу по фронту (`↑`) або спаду (`↓`) з регульованим рівнем спрацьовування та захистом від шумів.
* **🧮 Математика та режими розгортки:** Додавання (`CH1 + CH2`), віднімання (`CH1 - CH2`), режим фігур Ліссажу (`X-Y`), еталонний сигнал (Reference), шлейф (Persistence) та фільтр шумів.
* **💾 Експорт даних:** Збереження знімка екрана у високій якості (`.png`) та сирих точок сигналу в таблицю (`.csv`) для Excel, LTspice або PulseView.
* **🔧 Вбудований прошивальник (`.fls`):** Оновлення прошивки осцилографа прямо з програми в один клік.
* **🌐 Багатомовність:** Автоматичне визначення мови системи (**Українська, English, Русский, 简体中文**).

## 📸 Скріншоти / Screenshots

<p align="center">
  <img src="https://github.com/user-attachments/assets/56dc54ba-fa44-4e7f-a4e6-75dc1f5afccc" width="420" alt="1" />
  <img src="https://github.com/user-attachments/assets/1031520b-0712-4504-a147-7ea9bd2d88ae" width="420" alt="2" />
</p>

---

## 📥 Завантаження та встановлення / Download & Setup

1. Перейдіть у розділ **Releases** (справа на цій сторінці GitHub).
2. Завантажте:
   * **`ProScope_Studio_UA.exe`** — готова автономна програма (не потребує встановлення Python).
   * **`Driver_CH341SER.EXE`** — USB-драйвер (встановіть, якщо Windows не визначає COM-порт осцилографа).
   * **`ZeeTweak_v5.0_UA.fls`** — файл модифікованої прошивки з підтримкою зв'язку з ПК та українським меню (за потреби).
3. Підключіть осцилограф по USB та запустіть `ProScope_Studio_UA.exe`.

---

## 🔧 Як прошити осцилограф / How to Flash Firmware

1. Запустіть **`ProScope_Studio_UA.exe`** та натисніть кнопку **«Прошивка»** у правому нижньому кутку.
2. Вимкніть осцилограф.
3. Затисніть та утримуйте кнопку живлення **`Power`** на приладі, і не відпускаючи її, підключіть USB-кабель до комп'ютера.
4. У вікні прошивки натисніть кнопку оновлення портів **`🔄`**, виберіть ваш COM-порт та вкажіть файл прошивки **`.fls`**.
5. Натисніть **«Прошити осцилограф»** і дочекайтеся повідомлення про завершення, після чого перезавантажте прилад.

---

## ⌨️ Гарячі клавіші / Hotkeys

| Клавіша | Дія |
| :--- | :--- |
| **`Пробіл` (Space)** | Пауза / Продовжити (Run / Stop) |
| **`R`** | Скинути масштаб та центрувати графік |
| **`E`** | Зберегти / приховати еталонну хвилю (Reference) |
| **`S`** | Зберегти скріншот (`.png`) та таблицю даних (`.csv`) |
| **Колесо миші / ЛКМ** | Масштабування та переміщення осцилограми |

---

## ❤️ Підтримка проєкту / Support

Програма є повністю безкоштовною і розвивається завдяки підтримці спільноти радіоаматорів. Якщо вона стала вам у пригоді при ремонті чи налагодженні електроніки — ви можете підтримати автора через кнопку **«☕ Подякувати (Донат)»** безпосередньо в інтерфейсі програми.


## ⚠️ Примітка щодо запуску в Windows (SmartScreen та антивіруси)
Програма скомпільована з Python у єдиний виконуваний файл (`ProScope_Studio_UA.exe`) за допомогою компілятора Nuitka і **не має платного цифрового підпису** розробника. 
Через це під час першого запуску система безпеки **Windows SmartScreen** або деякі антивіруси можуть показати стандартне попередження про невідомого видавця:
1. У вікні *«Windows захистила ваш ПК»* натисніть **«Детальніше»** (More info).
2. Натисніть кнопку **«Виконати в будь-якому разі»** (Run anyway).

*Created by **Kylesha.Yura** | Powered by **ZeeTweak** (`taligentx`) protocol.*
