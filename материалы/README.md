# Материалы для разработки PX1

Каталог открытых инженерных источников для самостоятельного проектирования и сборки комплекса телеинспекции. Ссылки собраны из исследовательской переписки; **наличие, содержимое, актуальность и права использования каждого источника требуют отдельной проверки**. Патенты — инженерные референсы, не готовые производственные чертежи. Заводские размеры нельзя автоматически переносить в CAD PX1.

## Приоритет 1 — сборки, разрезы, заводские каталоги

| Источник | Ссылка | Что извлечь |
|---|---|---|
| Sewer Robotics ID-tec R125, сборочный чертёж | https://www.sewerrobotics.com/wp-content/uploads/R125-T1-05_EV.pdf | Корпус, трансмиссия, компоновка |
| ID-tec, каталог деталей | https://www.sewerrobotics.com/product-category/part/ | Шестерни, камеры, разъёмы, артикулы |
| RAUSCH, каталог запчастей | Поиск: https://www.google.com/search?q=RAUSCH+spare+parts+catalog+2025+pdf | Взрыв-схемы узлов; прямой PDF в переписке не сохранён |
| CUES / Pearpoint, каталог запчастей | https://sewertools.com/wp-content/uploads/2024/10/CUES_PartsCatalog.pdf | Подъёмник PE3366, механика P350 |
| CUES, price book 2025 | https://govtribe.com/file/government-file/cues-2025-price-book-003-dot-pdf | Артикулы, комплектующие |
| ROVVER X, закупочная спецификация | https://www.sagchip.org/files/SewerCameraQuote_2024-08-26.pdf | Конфигурация робота и кабеля |
| Mini-Cam LAT150-2 | https://www.minicam.co.uk/wp-content/uploads/2022/04/LAT150-2.pdf | Габаритный чертёж механизма; применимость уточнить |
| Mini-Cam CRP150, руководство | https://www.manualslib.com/manual/1529286/Mini-Cam-Proteus-Crp150.html | Эксплуатация и справочные габариты |
| TruGrit, каталог | https://trugrittraction.com/catalog/ | Совместимые колёса, ступицы, адаптеры |

## Приоритет 2 — механика робота и камеры

| Документ | Ссылка | Применение |
|---|---|---|
| iPEK, быстросъём колёс | https://patents.google.com/patent/US20150114145A1/en | Съёмные колёса (не патент Mini-Cam) |
| iPEK, привод ходовой части | https://patents.google.com/patent/EP2765018B1/en | Трансмиссия, аварийное извлечение |
| iPEK, подъёмник | https://patents.google.com/patent/DE102011015080B4/en | Кинематика лифта |
| iPEK, поворотный модуль камеры | https://patents.google.com/patent/US20160080701A1/en | Токосъёмник, энкодер, герметизация, шестерни |
| Камера, внутренний механизм | https://patents.google.com/patent/US20160139061A1/en | Компоновка оптики и привода |
| iPEK, крепление камеры | https://patents.google.com/patent/US20250085619A1/en | Быстросъёмный интерфейс |
| Камера, передача видео | https://patents.google.com/patent/US11284043B2/en | Обработка и связь |
| Envirosight, изменение высоты | https://patents.google.com/patent/US20220178488A1/en | Шарнирная подвеска |
| Камера и управление роботом | https://patents.google.com/patent/US9398198B2/en | Системная архитектура |
| Управление камерой IBAK | https://patents.google.com/patent/EP4284012A1/en | Алгоритмы |
| Управление поворотом | https://patents.google.com/patent/US20240377014A1/en | Управление камерой |

## Приоритет 3 — барабан, кабель, интерфейсы

| Документ | Ссылка | Применение |
|---|---|---|
| iPEK, кабельный барабан | https://patents.google.com/patent/US11059695B2/en | Барабан |
| IBAK, кабельный барабан | https://patents.google.com/patent/DE102009050713A1/en | Тормоз, измерение дистанции |
| Камерная головка и кабель | https://patents.google.com/patent/US9824433B2/en | Герметичный ввод |
| Быстросъёмный барабан | https://patents.google.com/patent/US10009582B2/en | Разъёмный узел |
| Съёмная электроника барабана | https://patents.google.com/patent/US12368944B2/en | Ремонтопригодность |
| Контролируемый импеданс токосъёмника | https://patents.google.com/patent/US11909150B2/en | Передача видео |
| Моторизированный барабан | https://patents.google.com/patent/US20200096408/en | Привод |
| Передача по кабелю | https://patents.google.com/patent/US9134255B1/en | Сигналы и питание |

## Архивы для дальнейшего поиска

- [Mini-Cam в Wayback Machine](https://web.archive.org/web/*/minicam.co.uk/*)
- [Google Patents — Mini-Cam](https://patents.google.com/?assignee=Mini-Cam+Ltd)
- [Espacenet](https://worldwide.espacenet.com/)
- [IECEx](https://www.iecex-certs.com/)
- [Aries Pathfinder — поиск сервисных документов](https://www.google.com/search?q=Aries+Pathfinder+TR3300+service+manual)
- [Aries Voyager HD — поиск спецификаций](https://www.google.com/search?q=Aries+Voyager+HD+six+conductor+cable+specification)

## Правила работы агента-каталогизатора

1. Искать **сборочные чертежи, STEP/STL, разрезы, сервисные мануалы, электрические схемы и распиновки**, а не рекламные изображения.
2. Для каждого источника фиксировать: производитель, модель, URL, тип документа, узел PX1, страницы/рисунки, размеры, статус проверки, лицензию/ограничения.
3. Помечать `проверено` только после открытия первоисточника; недоступные ссылки — `проверить`.
4. Не выдавать патентные иллюстрации за заводские CAD, не смешивать размеры разных ревизий.
5. Вносить новые ссылки в тематические таблицы без дублей; при наличии открытых разрешений сохранять локальные копии с атрибуцией.
6. Не менять рабочие CAD-модели без замеров или отдельного инженерного обоснования.
7. Для PX1 приоритет: CRP150/CAM026, двухмоторное шестиколёсное шасси, шестерни без ремней, шестижильный кабель, герметичная камера, ремонтопригодный барабан.

**Статус:** начальный реестр по материалам переписки. Это не подтверждение проверки каждого URL и не автономно запущенный фоновый процесс.

## Проверенные тематические материалы

- [RAUSCH и Minicam — 28.11.2026](2026-11-28-rausch-minicam.md): прямой заводской PDF RAUSCH 2025, спецификации CAM026, ALN300, Cubix 300 и руководство Proteus Lite.

- [iPEK и IBAK — 29.11.2026](2026-11-29-ipek-ibak.md): ход подъёмника ROVION HD, диаметры камер IBAK, диапазоны применения лифтов.

- [Kummert — 29.11.2026](2026-11-29-kummert.md): заводские руководства F-200 HD и KR-200/300 HD, колея, давление, шестиконтактный интерфейс и архитектура барабана.

- [ID-tec R125 — верхняя сборка корпуса, 01.12.2026](2026-12-01-idtec-r125-upper.md): заводской R125-T1-04, взрыв-схема и четыре разреза.
