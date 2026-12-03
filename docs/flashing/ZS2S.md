# حرق firmware موديول Tuya ZS2S (أرجل على الجانبين)

| البند | القيمة |
|---|---|
| الشريحة | EFR32MG21A020F768IM32 (768 KB) |
| ملف الـ bootloader | `tuya_zs2s_bootloader_*.gbl` / `.hex` |
| ملف الـ NCP | `tuya_zs2s_zigbee_ncp_*_115200_hw_flow.gbl` / `.hex` |
| السرعة | 115200، تحكم تدفق hardware (RTS/CTS) |

## 1. توزيع الأرجل (صفّان بمسافة 2.00 مم)

**الجانب الأول (الأرجل الفردية):**

| رجل | الاسم | الوظيفة في هذا الـ firmware | التوصيل إلى ESP32-S3 |
|---|---|---|---|
| 1 | 3V3 | تغذية | 3.3V |
| 3 | GND | أرضي | GND |
| 5 | RX (PA06) | UART RX | IO17 (TX) |
| 7 | TX (PA05) | UART TX | IO18 (RX) |
| 9 | PB00 | RTS (خرج) | IO38 (CTS) |
| 11 | PB01 | دخول الـ bootloader (LOW عند الإقلاع) | GPIO حر |

**الجانب الثاني (الأرجل الزوجية):**

| رجل | الاسم | الوظيفة في هذا الـ firmware | التوصيل إلى ESP32-S3 |
|---|---|---|---|
| 2 | PA00 | CTS (دخل) | IO21 (RTS) |
| 4 | PA03 | غير مستخدمة | — |
| 6 | PA04 | غير مستخدمة | — |
| 8 | ADC | غير مستخدمة | — |
| 10 | RST | إعادة تشغيل hardware (LOW = reset) | GPIO حر (اختياري، مستحسن) |

> PA00/PB00/PB01 لها نفس الوظيفة في بناء ZSU، فالفرق الوحيد بين الموديولين هو رجلا TX/RX.

## 2. الحرق الأول (مرة واحدة)

الموديول يأتي بـ firmware Tuya، فالحرق الأول عبر SWD. نقاط SWD في الـ ZS2S نقاط اختبار (test points) أسفل الموديول، وليست ضمن الأرجل.

| J-Link | ZS2S |
|---|---|
| VTref | 3V3 (رجل 1) |
| GND | GND (رجل 3) |
| SWDIO | نقطة اختبار PA02 |
| SWCLK | نقطة اختبار PA01 |
| RESET | RST (رجل 10) |

```bash
commander device masserase -d EFR32MG21A020F768IM32
commander flash tuya_zs2s_bootloader_<ver>.hex       -d EFR32MG21A020F768IM32
commander flash tuya_zs2s_zigbee_ncp_<ver>_115200_hw_flow.hex -d EFR32MG21A020F768IM32
commander device reset -d EFR32MG21A020F768IM32
```

> لأن RST متاحة على رجل عادية، يمكن أيضًا حرق الموديول وهو ملحوم إذا وضعت على اللوحة pads صغيرة لـ PA01/PA02.

## 3. التحديث العادي عبر ESP32

1. أوقف Zigbee2MQTT.
2. نفّذ:
```bash
universal-silabs-flasher --device socket://<ESP32_IP>:<PORT> \
    flash --firmware tuya_zs2s_zigbee_ncp_<ver>_115200_hw_flow.gbl
```
3. إعداد Zigbee2MQTT:
```yaml
serial:
  adapter: ember
  port: tcp://<ESP32_IP>:<PORT>
  baudrate: 115200
  rtscts: true
```

## 4. الاسترجاع بعد firmware خاطئ

الـ ZS2S أسهل من الـ ZSU لأن RST متاحة:
1. ESP32 يسحب PB01 إلى LOW.
2. يسحب RST إلى LOW لمدة 10ms ثم يتركها.
3. الشريحة تقلع داخل الـ bootloader. اترك PB01.
4. شغّل أمر `universal-silabs-flasher` بالملف الصحيح.
