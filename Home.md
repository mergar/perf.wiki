<h3 id="id-ТестированиебыстродействияСХД/накопителей-Общаяинформация">Общая информация</h3><h4 id="id-ТестированиебыстродействияСХД/накопителей-таблицаскоростейдляинтерфейсовSATAиSAS:">таблица скоростей для интерфейсов SATA и SAS:</h4><div class="table-wrap">




<span class="st-table-filter" style="left: 1518px; top: 33.2px;" original-title="Smart Filters"><svg width="28" height="28" viewBox="0 0 28 28" fill="none" xmlns="http://www.w3.org/2000/svg">
</svg></span><span class="st-table-filter" style="left: 1518px; top: 33.2px;" original-title="Smart Filters">
</span><span class="st-table-filter" style="left: 1518px; top: 33.2px;" original-title="Smart Filters">
</span><div class="table-wrap"><span class="st-table-filter" style="left: 1518px; top: 33.2px;" original-title="Smart Filters"><svg width="28" height="28" viewBox="0 0 28 28" fill="none" xmlns="http://www.w3.org/2000/svg">
</svg></span></div><p><span><br><br></span></p><p><span><span style="color: rgb(0,0,0);">Ресурсы и инструменты, которые позволяют получать скоростные характеристики дисков и SSD:</span></span></p><p><span><span style="color: rgb(0,0,0);">Вендоры:</span></span></p><p><span><span style="color: rgb(0,0,0);">     - **Samsung**: [<a class="external-link" href="http://samsung.com/ssd" rel="nofollow">samsung.com/ssd</a>](<a class="external-link" href="https://www.samsung.com/semiconductor/minisite/ssd/" rel="nofollow">https://www.samsung.com/semiconductor/minisite/ssd/</a>). <br>    - **Western Digital**: [<a class="external-link" href="http://wd.com/products" rel="nofollow">wd.com/products</a>](<a class="external-link" href="https://www.wd.com/products/" rel="nofollow">https://www.wd.com/products/</a>). <br>    - **Crucial**: [<a class="external-link" href="http://crucial.com" rel="nofollow">crucial.com</a>](<a class="external-link" href="https://www.crucial.com/" rel="nofollow">https://www.crucial.com/</a>).<br><br>3rd-party:</span></span></p><p><span><span style="color: rgb(0,0,0);"><strong> <a class="external-link" href="http://OpenBenchmarking.org" rel="nofollow">OpenBenchmarking.org</a> (Phoronix Test Suite)</strong> (API: <a class="external-link" href="https://openbenchmarking.org/api" rel="nofollow">https://openbenchmarking.org/api</a> )</span></span></p><p><span><span style="color: rgb(0,0,0);">SSD UserBenchmark: <a class="external-link" href="https://ssd.userbenchmark.com/" rel="nofollow">https://ssd.userbenchmark.com/</a><br></span></span></p><p><span><span style="color: rgb(0,0,0);">CrystalDiskInfo GitHub: <a class="external-link" href="https://github.com/shiz" rel="nofollow">https://github.com/shiz</a><br></span></span></p><p><span><span style="color: rgb(0,0,0);">PassMark PerformanceTest: <a class="external-link" href="https://www.passmark.com/products/performanceTest_hdd.php" rel="nofollow">https://www.passmark.com/products/performanceTest_hdd.php</a><br></span></span></p><p><br></p>Общая информация
таблица скоростей для интерфейсов SATA и SAS:
SATA	1.0	1.5	150 MB/s
SATA	2.0	3	300 MB/s
SATA	3.0	6	600 MB/s
SATA	3.5	12	1200 MB/s
SAS	1.0 (SPL-1, год: 2004)	3	300 MB/s
SAS	2.0 (SPL-2, год: 2009)	6	600 MB/s
SAS	3.0 (SPL-3, год: 2013)	12	1200 MB/s
SAS	4.0 (SPL-4, PCIe 4.0 support, год: 2017)	24	2400 MB/s
SAS	5.0	
	
M.2 с интерфейсом SATA (AHCI)
	SATA III (6 Гбит/с).

**Примеры дисков:** Crucial MX500 M.2, Samsung 860 EVO M.2.

	
	~550–600 GB/s (ограничена физическим интерфейсом SATA)
M.2 с интерфейсом PCIe (NVMe)
	NVMe (Non-Volatile Memory Express), использует шину PCIe	
	Скорость зависит от версии PCIe и количества линий (x2/x4)
M.2 PCIe 3.0 x4
	Пример: Samsung 970 EVO Plus (~3500 МБ/с).
	
	~4 GB/с** (3,94 GB/s).

**2500–3500 GB/s** (из-за ограничений контроллера, термодизайна и др.).
M.2 PCIe 4.0 x4
	Пример: Samsung 980 Pro, Western Digital Black SN850 (~7000 МБ/с).	
	~7,9 GB/s
M.2 PCIe 5.0 x4
	Пример: Samsung 990 Pro (~7400 МБ/с).	
	~15,8 GB/s.
 	
	
	

### Примечания:
1. **Мбит/с (брутто)** — теоретическая скорость передачи данных с учетом кодирования (8b/10b), где 1 байт = 10 бит.
2. **МБ/с (нетто)** — реальная скорость передачи данных (без учета служебных битов), рассчитанная по формуле:  
   **МБ/с = (Мбит/с × 1/10)**.
3. SATA 3.5 (12 Гбит/с) и SAS 4.0 (24 Гбит/с) — современные версии, используемые в высокопроизводительных системах.
4. SAS поддерживает обратную совместимость с SATA, но имеет более высокие скорости и надежность.
5. SPL - Serial Protocol Layer. Каждая версия SPL соответствует разным поколениям SAS.


таблица скоростей дисков

Рандомная выборка HDD и характеристик
Seagate	Exos X15 ST18000NM000J	15,000	~260 	SAS 12Gb/s
Seagate	Mach.2 Exos 2X14	7200	~524 boasts a 524MB/s sustained transfer rate (outer diameter) of 304/384 random read/write IOPS, and a 4.16 ms average latency. Its sequential read/write speeds can challenge inexpensive [SATA/SAS SSD](https://www.datarecovery.net/solid-state-drive-recovery.aspx)s (at a far lower cost-per-TB).	SAS 12Gb/s
WD	Ultrastar DC HC550 HUH1515SSDWD	15,000	~250	SAS 12Gb/s
Toshiba	MG09ACA15TE205 (AL15SE series)	15,000	~261	SAS 12Gb/s
WD	Ultrastar C15K500SSD000	15,000	~220	SAS 6Gb/s



Ресурсы и инструменты, которые позволяют получать скоростные характеристики дисков и SSD:

Вендоры:

    - **Samsung**: [[samsung.com/ssd](http://samsung.com/ssd)](https://www.samsung.com/semiconductor/minisite/ssd/).
    - **Western Digital**: [[wd.com/products](http://wd.com/products)](https://www.wd.com/products/).
    - **Crucial**: [[crucial.com](http://crucial.com/)](https://www.crucial.com/).

3rd-party:

[OpenBenchmarking.org](http://openbenchmarking.org/) (Phoronix Test Suite) (API: https://openbenchmarking.org/api )

SSD UserBenchmark: https://ssd.userbenchmark.com/

CrystalDiskInfo GitHub: https://github.com/shiz

PassMark PerformanceTest: https://www.passmark.com/products/performanceTest_hdd.php