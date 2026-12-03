# حرق firmware موديول Tuya ZS3L

| البند | القيمة |
|---|---|
| الشريحة | EFR32MG21A020F768IM32 (النسخة الشائعة) أو F1024 |
| ملفات 768 KB | `tuya_zs3l_bootloader_*` و `tuya_zs3l_zigbee_ncp_*` |
| ملفات 1024 KB | `tuya_zs3l-1024_bootloader_*` و `tuya_zs3l-1024_zigbee_ncp_*` |
| السرعة | 115200، تحكم تدفق hardware (RTS/CTS) |

> تأكد من نوع الشريحة قبل الحرق: `commander device info` يعرض حجم الذاكرة.

## 1. توزيع الأرجل

| رجل الشريحة | الوظيفة في هذا الـ firmware | التوصيل إلى ESP32-S3 |
|---|---|---|
| PD00 | UART TX | IO18 (RX) |
| PD01 | UART RX | IO17 (TX) |
| PA03 | CTS (دخل) | IO21 (RTS) |
| PA04 | RTS (خرج) | IO38 (CTS) |
| PC01 | دخول الـ bootloader (LOW عند الإقلاع) | زر إلى GND أو GPIO |
| NRST | إعادة تشغيل | GPIO (اختياري) |

## 2. الحرق الأول عبر SWD (مرة واحدة)

| J-Link | ZS3L |
|---|---|
| VTref | 3.3V |
| GND | GND |
| SWDIO | PA02 |
| SWCLK | PA01 |
| RESET | NRST |

```bash
# استبدل DEVICE بـ EFR32MG21A020F768IM32 أو EFR32MG21A020F1024IM32
commander device masserase -d DEVICE
commander flash tuya_zs3l_bootloader_<ver>.hex       -d DEVICE
commander flash tuya_zs3l_zigbee_ncp_<ver>_115200_hw_flow.hex -d DEVICE
commander device reset -d DEVICE
```

## 3. التحديث العادي عبر ESP32

```bash
universal-silabs-flasher --device socket://<ESP32_IP>:<PORT> \
    flash --firmware tuya_zs3l_zigbee_ncp_<ver>_115200_hw_flow.gbl
```

إعداد Zigbee2MQTT:
```yaml
serial:
  adapter: ember
  port: tcp://<ESP32_IP>:<PORT>
  baudrate: 115200
  rtscts: true
```

## 4. الاسترجاع بعد firmware خاطئ

1. اسحب PC01 إلى LOW.
2. أعد تشغيل الشريحة (NRST إلى LOW لمدة 10ms، أو افصل التغذية وأعدها).
3. اترك PC01 وشغّل `universal-silabs-flasher` بالملف الصحيح.
