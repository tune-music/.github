<div align="center">

<img src="showcase.png" width="100%" alt="Tune Music — клиенты Яндекс Музыки для Windows, iOS и Android" />

<br /><br />

<p>
  <a href="https://tune-music.github.io/"><img src="https://img.shields.io/badge/%D0%A1%D0%B0%D0%B9%D1%82-tune--music.github.io-facc15?style=for-the-badge&labelColor=18181b" alt="Сайт Tune Music" /></a>
  <a href="https://github.com/tune-music/tune-native/releases/latest"><img src="https://img.shields.io/github/v/release/tune-music/tune-native?style=for-the-badge&label=Windows&labelColor=18181b&color=27272a" alt="Tune Native" /></a>
  <a href="https://github.com/tune-music/tune-ios/releases/latest"><img src="https://img.shields.io/github/release-date/tune-music/tune-ios?style=for-the-badge&label=iOS&labelColor=18181b&color=27272a" alt="Tune iOS" /></a>
  <a href="https://github.com/tune-music/tune-android/releases/latest"><img src="https://img.shields.io/github/v/release/tune-music/tune-android?style=for-the-badge&label=Android&labelColor=18181b&color=27272a" alt="Tune Android" /></a>
</p>

<p>Независимые нативные клиенты Яндекс Музыки для <b>Windows</b>, <b>iOS</b> и <b>Android</b>.</p>

</div>

---

## Проекты

| Репозиторий | Платформа | Стек | Релиз | Описание |
| :--- | :--- | :--- | :--- | :--- |
| [**tune-native**](https://github.com/tune-music/tune-native) | Windows 10/11 | Rust · wgpu | ![Release](https://img.shields.io/github/v/release/tune-music/tune-native?style=flat-square&labelColor=18181b&color=facc15) | Нативный клиент с GPU-отрисовкой, визуализаторами, подсветкой клавиатуры, темами Liquid Glass, «Без цензуры» и «Каталогом Tune». |
| [**tune-ios**](https://github.com/tune-music/tune-ios) | iOS 16+ · iPadOS | SwiftUI | ![Updated](https://img.shields.io/github/release-date/tune-music/tune-ios?style=flat-square&label=latest&labelColor=18181b&color=facc15) | Нативный клиент с параллакс-темами, CarPlay, Live Activities, Apple Music Haptics, офлайн-библиотекой и обновлениями через AltStore/SideStore. |
| [**tune-android**](https://github.com/tune-music/tune-android) | Android 8.0+ | Kotlin · Media3 | ![Release](https://img.shields.io/github/v/release/tune-music/tune-android?style=flat-square&labelColor=18181b&color=facc15) | Нативный клиент с параллакс-темами, Android Auto, Ynison, режимом вибрации «Весь трек», офлайн-библиотекой и проверкой обновлений. |
| [**tune-catalog-data**](https://github.com/tune-music/tune-catalog-data) | Каталог | JSON | — | Публичная библиотека треков, альбомов и обложек для клиентов Tune в формате `list_v2.json`. |

---

## Общие возможности

| Возможность | Windows (Native) | iOS | Android |
| :--- | :---: | :---: | :---: |
| Без цензуры и блюра (FckCensor и ручная подмена) | Да | Да | Да |
| Каталог Tune (`T`) и синхронизация `Tune Sync` | Да | Да | Да |
| Другие сервисы (ВКонтакте, SoundCloud без VPN и др.) | Да | Да | Да |
| Темы оформления (Liquid Glass / параллакс) | Да | Да | Да |
| 10-полосный эквалайзер, 8D-звук и реверб | Да | Да | Да |
| Синхронные тексты (Яндекс, LRCLIB, NetEase) | Да | Да | Да |
| Ynison и Яндекс Станции | Да | Да | Да |
| Офлайн-библиотека | — | Да | Да |
| Подсветка клавиатуры, визуализаторы, Discord RPC | Да | — | — |
| CarPlay / Android Auto | — | CarPlay | Android Auto |
| Тактильный отклик под музыку | — | Music Haptics | «Весь трек» |

---

## Темы оформления

<p align="center">
  <img src="themes-strip.png" alt="Темы оформления Tune: Aquarium, Night of Knights, Frutiger Aero, EVERYTHING WILL FREEZE, Kokou no Sousei" />
</p>

Темы Aquarium, Night of Knights, Frutiger Aero, EVERYTHING WILL FREEZE и Kokou no Sousei доступны во всех трёх клиентах.

---

## Быстрая установка

- **Tune Native (Windows 10/11)** — установщик без прав администратора из [последнего выпуска](https://github.com/tune-music/tune-native/releases/latest) с тихими автообновлениями.
- **Tune (iOS / iPadOS)** — через AltStore или SideStore по [инструкции в репозитории](https://github.com/tune-music/tune-ios#установка-и-обновления) или из файла [`Tune.ipa`](https://github.com/tune-music/tune-ios/releases/latest/download/Tune.ipa).
- **Tune (Android 8.0+)** — APK из [последнего выпуска](https://github.com/tune-music/tune-android/releases/latest); проверка обновлений работает прямо из приложения.

---

<div align="center">
  <sub>Tune — независимый проект, не связанный с Яндексом. «Яндекс Музыка» — товарный знак ООО «Яндекс».</sub>
</div>
