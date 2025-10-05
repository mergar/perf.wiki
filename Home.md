Таблица скоростей для интерфейсов SATA и SAS:

| Тип интерфейса  | Версия               | Гбит/с (брутто) | Скорость в МБ-ГБ/c (нетто) | диски |
| ----------------| -------------------- | --------------- | -------------------------- | ----- |
| SATA            | 1.0                  | 1.5             | 150 MB/s                   |       |
| SATA            | 2.0                  | 3               | 300 MB/s                   |       |
| SATA            | 3.0                  | 6               | 600 MB/s                   |       |
| SATA            | 3.5                  | 12              | 1200 MB/s                  |       |
| SAS             | 1.0 (SPL-1, 2004y)   | 3               | 3000 MB/s                  |       |
| SAS             | 2.0 (SPL-2, 2009y)   | 6               | 600 MB/s                   |       |
| SAS             | 3.0 (SPL-3, 2013y)   | 12              | 1200 MB/s                  |       |
| SAS             | 4.0 (SPL-4, 2017y)   | 245             | 2400 MB/s                  |       |
| SAS             | 5.0 (SPL-5, ????y)   |                 |                            | Crucial MX500 M.2, Samsung 860 EVO M.2 |
| M.2 (SATA, AHCI)| SATA 3 (6GBit/s)     |                 | ~550–600 GB/s (ограничена физическим ин-м SATA | |
| M.2 (PCIe(NVME) |  | NVMe (Non-Volatile Memory Express), использует шину PCIe |                            |
| M.2 PCIe 3.0 x4 |  | ~4 GB/с** (3,94 GB/s) (из-за ограничений контроллера, термодизайна и др.). | **2500–3500 GB/s** | : Samsung 970 EVO Plus (~3500 МБ/с). |
| M.2 PCIe 4.0 x4 | ver | gb  | ~7,9 GB/s | Samsung 980 Pro, Western Digital Black SN850(~7000 МБ/с). |
| M.2 PCIe 5.0 x4 | ver | gb  | ~15,8 GB/s. | Samsung 990 Pro (~7400 МБ/с). |




### Примечания:
1. **Мбит/с (брутто)** — теоретическая скорость передачи данных с учетом кодирования (8b/
10b), где 1 байт = 10 бит.
2. **МБ/с (нетто)** — реальная скорость передачи данных (без учета служебных битов),
рассчитанная по формуле:
**МБ/с = (Мбит/с × 1/10)**.
3. SATA 3.5 (12 Гбит/с) и SAS 4.0 (24 Гбит/с) — современные версии, используемые в
высокопроизводительных системах.
4. SAS поддерживает обратную совместимость с SATA, но имеет более высокие скорости и
надежность.
5. SPL - Serial Protocol Layer. Каждая версия SPL соответствует разным поколениям SAS.


##  таблица скоростей дисков

Рандомная выборка HDD и характеристик

| Vendor  | Model                  | RPM    | Max Speed (MB/s) | Interface  |
| --------| ---------------------- | ------ | ---------------- | ---------- |
| Seagate | Exos X15 ST18000NM000J | 15.000 |  ~260            | SAS 12Gb/s |
| Seagate | Mach.2 Exos 2X14       | 7.200  | ~524 boasts a 524MB/s sustained transfer rate (outer diameter) of 304/384 random read/write IOPS, and a 4.16 ms average latency. Its sequential read/write speeds can challenge inexpensive SATA/SAS SSD1s (at a far lower cost-per-TB). | SAS 12Gb/s | SAS 12Gb/s |
| WD       | Ultrastar DCHC550 HUH1515SS DWD | 15.000 |  ~250            | SAS 12Gb/s |
| WD       | Ultrastar C15K500SS D000        | 15.000 |  ~220            | SAS 6Gb/s |
| Toshiba  | MG09ACA1 5TE205 (AL15SE series) | 15.000 |  ~261            | SAS 12Gb/s |


Ресурсы и инструменты, которые позволяют получать скоростные характеристики дисков и SSD:
Вендоры:
- **Samsung**: [samsung.com/ssd2](https://www.samsung.com/semiconductor/minisite/ssd/).
- **Western Digital**: [wd.com/products3](https://www.wd.com/products/).
- **Crucial**: [crucial.com4](https://www.crucial.com/).
3rd-party:
OpenBenchmarking.org5 (Phoronix Test Suite) (API: https://openbenchmarking.org/api )
SSD UserBenchmark: https://ssd.userbenchmark.com/
CrystalDiskInfo GitHub: https://github.com/shiz
PassMark PerformanceTest: https://www.passmark.com/products/performanceTest_hdd.php

https://spdk.io/doc/performance_reports.html узкоо по nvme nvmeof, но по нынешним временам полезно
https://www.snia.org/sites/default/files/Emerald%20Training%20-%20Enterprise%20Storage%20Part%203%20-%20Storage%20Performance.pdf ну и SNIA по взрослому, хотя те же ядро в своей статье их не жаловали за отсталость и академизм
