# حرق firmware موديول Tuya ZSU (تركيب رأسي، الصف السفلي فقط)

| البند | القيمة |
|---|---|
| الشريحة | EFR32MG21A020F1024IM32 (1024 KB) |
| ملف الـ bootloader | `tuya_zsu_bootloader_*.gbl` / `.hex` |
| ملف الـ NCP | `tuya_zsu_zigbee_ncp_*_115200_hw_flow.gbl` / `.hex` |
| السرعة | 115200، تحكم تدفق hardware (RTS/CTS) |

## 1. توزيع الأرجل (الصف السفلي، 7 نقاط)

| نقطة ZSU | الوظيفة في هذا الـ firmware | التوصيل إلى ESP32-S3 |
|---|---|---|
| VCC | 3.3V | 3.3V (يُفضَّل عبر P-MOSFET مثل AO3401A يتحكم به GPIO) |
| GND | GND | GND |
| PA03 | UART TX | IO18 (RX) |
| PA04 | UART RX | IO17 (TX) |
| PA00 | CTS (دخل) | IO21 (RTS) |
| PB00 | RTS (خرج) | IO38 (CTS) |
| PB01 | دخول الـ bootloader (LOW عند الإقلاع) | GPIO حر (open-drain أو مخرج عادي) |

> الأرجل الأصلية PA05/PA06 وNRST وSWD موجودة على الجانب ولا تُستخدم في اللوحة.

## 2. الحرق الأول (مرة واحدة، قبل لحام الموديول على اللوحة)

الموديول يأتي من المصنع بـ firmware وbootloader من Tuya، لذا الحرق الأول يجب أن يكون عبر SWD.

**الأدوات:** J-Link (أو أي مبرمج يدعم EFR32 عبر Simplicity Commander)، وأسلاك مؤقتة إلى النقاط الجانبية:

| J-Link | ZSU |
|---|---|
| VTref | 3.3V |
| GND | GND |
| SWDIO | PA02 |
| SWCLK | PA01 |
| RESET (اختياري) | NRST |

**الخطوات:**
1. حمّل ملفات `.hex` من صفحة Actions (artifact) أو من Releases.
2. نفّذ:
```bash
commander device masserase -d EFR32MG21A020F1024IM32
commander flash tuya_zsu_bootloader_<ver>.hex       -d EFR32MG21A020F1024IM32
commander flash tuya_zsu_zigbee_ncp_<ver>_115200_hw_flow.hex -d EFR32MG21A020F1024IM32
commander device reset -d EFR32MG21A020F1024IM32
```
3. افصل أسلاك SWD ثم ركّب الموديول رأسيًا على اللوحة.

> `masserase` يحذف firmware Tuya نهائيًا. عنوان EUI64 محفوظ في DEVINFO ولا يُمسح.

## 3. التحديث العادي عبر ESP32 (بدون فك أي شيء)

ESP32 يعمل كجسر serial-over-TCP (stream server) إلى الـ ZSU.

1. أوقف Zigbee2MQTT (حتى لا يحجز المنفذ).
2. من أي جهاز على الشبكة:
```bash
pip install universal-silabs-flasher
universal-silabs-flasher --device socket://<ESP32_IP>:<PORT> \
    flash --firmware tuya_zsu_zigbee_ncp_<ver>_115200_hw_flow.gbl
```
الأداة ترسل أمر EZSP لدخول الـ bootloader برمجيًا، فلا حاجة لـ NRST ولا لـ PB01.

3. أعد تشغيل Zigbee2MQTT بالإعداد:
```yaml
serial:
  adapter: ember
  port: tcp://<ESP32_IP>:<PORT>
  baudrate: 115200
  rtscts: true
```

**تحديث الـ bootloader نفسه** (نادرًا): نفس الأمر مع ملف `tuya_zsu_bootloader_<ver>.gbl`.

## 4. الاسترجاع بعد firmware خاطئ أو معلّق

1. ESP32 يسحب PB01 إلى LOW.
2. يطفئ تغذية الـ ZSU عبر الـ MOSFET لمدة 200ms ثم يعيدها.
3. الشريحة تقلع داخل الـ bootloader (قائمة XMODEM على 115200).
4. ESP32 يترك PB01 (HIGH/عائم).
5. شغّل أمر `universal-silabs-flasher` في الخطوة 3 بالملف الصحيح.

> بدون MOSFET على التغذية: اسحب PB01 إلى GND يدويًا وافصل تغذية اللوحة وأعدها.
