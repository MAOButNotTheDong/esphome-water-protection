# ESPHome Water Protection

English version: [English](#english)

## Русский

Контроллер защиты от протечек на ESP32 и ESPHome. Устройство отслеживает два
датчика воды, автоматически закрывает два клапана при обнаружении протечки и
передает состояния в Home Assistant.

### Возможности

- автоматическое закрытие клапанов при срабатывании датчика протечки;
- сохраняемая защелка тревоги, которую необходимо сбросить вручную;
- ручное открытие и закрытие клапанов из Home Assistant или веб-интерфейса;
- возможность временно исключить отдельный датчик из аварийной логики;
- управление насосом рециркуляции горячей воды;
- контроль наличия сетевого питания и напряжения питания;
- четыре датчика температуры DS18B20;
- OTA-обновление и встроенный веб-интерфейс.

Подробное описание алгоритмов, ограничений и переходов состояний находится в
[LOGIC.md](LOGIC.md).

### Оборудование

- ESP32 DevKit (`esp32dev`);
- два датчика протечки;
- два клапана с общим питанием приводов и отдельными реле направления;
- четырехканальный релейный модуль;
- до четырех датчиков DS18B20;
- вход контроля сетевого питания;
- вход измерения напряжения питания.

### Подключение

| GPIO | Назначение |
|---|---|
| `GPIO4` | Датчик протечки 2 |
| `GPIO17` | Датчик протечки 1 |
| `GPIO18` | Шина 1-Wire для DS18B20 |
| `GPIO23` | Светодиод состояния |
| `GPIO25` | Направление клапана 1: `ON` открывает, `OFF` закрывает |
| `GPIO26` | Направление клапана 2: `ON` открывает, `OFF` закрывает |
| `GPIO32` | Насос рециркуляции горячей воды |
| `GPIO33` | Питание приводов клапанов |
| `GPIO34` | Наличие сетевого питания |
| `GPIO35` | Измерение напряжения питания |

Перед подключением проверьте уровни сигналов, распиновку своей платы и
допустимые напряжения входов ESP32.

### Настройка

1. Установите [ESPHome](https://esphome.io/guides/installing_esphome.html).
2. Создайте рядом с конфигурацией файл `secrets.yaml`:

   ```yaml
   wifi_ssid: "YOUR_WIFI_SSID"
   wifi_password: "YOUR_WIFI_PASSWORD"
   ```

3. При необходимости измените статический IP-адрес, шлюз и маску сети в
   `water_protection.yaml`.
4. Проверьте адреса подключенных DS18B20 и замените их в конфигурации.
5. Проверьте конфигурацию:

   ```powershell
   esphome config water_protection.yaml
   ```

6. Соберите и загрузите прошивку:

   ```powershell
   esphome run water_protection.yaml
   ```

`secrets.yaml` и служебный каталог `.esphome` исключены из Git.

### Важные ограничения

- Физических датчиков конечного положения клапанов нет. Сущность
  `Water Valves Expected Open` показывает расчетное положение после завершения
  команды.
- Приводы получают питание на 25 секунд. Это время должно быть достаточным для
  полного открытия или закрытия используемых клапанов.
- Тревога сохраняется после высыхания датчика и перезагрузки контроллера. Ее
  можно сбросить только при отсутствии активной протечки.
- Открытие при активном датчике протечки запрещено даже при включенной сущности
  `Allow Opening During Leak Alarm`.

### Основные сущности Home Assistant

| Сущность | Назначение |
|---|---|
| `Water Leak Alarm` | Сохраненная тревога протечки |
| `Open Water Valves` | Открыть оба клапана |
| `Close Water Valves` | Закрыть оба клапана |
| `Reset Water Leak Alarm` | Сбросить тревогу после устранения протечки |
| `Allow Opening During Leak Alarm` | Разрешить открытие при сохраненной тревоге |
| `Disable Water Leak Sensor 1/2` | Исключить датчик из аварийной логики |
| `Hot Water Recirculation Pump` | Управление насосом рециркуляции |

---

## English

An ESP32 and ESPHome-based water leak protection controller. The device
monitors two water leak sensors, automatically closes two valves when a leak is
detected, and reports its state to Home Assistant.

### Features

- automatic valve closing when a water leak sensor is triggered;
- persistent alarm latch that must be reset manually;
- manual valve opening and closing from Home Assistant or the web interface;
- ability to temporarily exclude an individual sensor from emergency logic;
- hot water recirculation pump control;
- mains power availability and supply voltage monitoring;
- four DS18B20 temperature sensors;
- OTA updates and a built-in web interface.

See [LOGIC.md](LOGIC.md) for detailed descriptions of the algorithms,
limitations, and state transitions.

### Hardware

- ESP32 DevKit (`esp32dev`);
- two water leak sensors;
- two valves with shared actuator power and separate direction relays;
- four-channel relay module;
- up to four DS18B20 sensors;
- mains power monitoring input;
- supply voltage measurement input.

### Pinout

| GPIO | Purpose |
|---|---|
| `GPIO4` | Water leak sensor 2 |
| `GPIO17` | Water leak sensor 1 |
| `GPIO18` | 1-Wire bus for DS18B20 sensors |
| `GPIO23` | Status LED |
| `GPIO25` | Valve 1 direction: `ON` opens, `OFF` closes |
| `GPIO26` | Valve 2 direction: `ON` opens, `OFF` closes |
| `GPIO32` | Hot water recirculation pump |
| `GPIO33` | Valve actuator power |
| `GPIO34` | Mains power availability |
| `GPIO35` | Supply voltage measurement |

Before connecting the hardware, verify the signal levels, your board pinout,
and the allowed ESP32 input voltages.

### Setup

1. Install [ESPHome](https://esphome.io/guides/installing_esphome.html).
2. Create a `secrets.yaml` file next to the configuration:

   ```yaml
   wifi_ssid: "YOUR_WIFI_SSID"
   wifi_password: "YOUR_WIFI_PASSWORD"
   ```

3. Adjust the static IP address, gateway, and subnet in
   `water_protection.yaml` if necessary.
4. Verify the connected DS18B20 addresses and replace them in the
   configuration.
5. Validate the configuration:

   ```powershell
   esphome config water_protection.yaml
   ```

6. Build and upload the firmware:

   ```powershell
   esphome run water_protection.yaml
   ```

`secrets.yaml` and the `.esphome` service directory are excluded from Git.

### Important Limitations

- There are no physical valve position sensors. The
  `Water Valves Expected Open` entity reports the calculated position after a
  command completes.
- The actuators are powered for 25 seconds. This must be sufficient to fully
  open or close the installed valves.
- The alarm remains active after the sensor dries or the controller restarts.
  It can only be reset when there is no active leak.
- Opening is prohibited while a leak sensor is active, even when
  `Allow Opening During Leak Alarm` is enabled.

### Main Home Assistant Entities

| Entity | Purpose |
|---|---|
| `Water Leak Alarm` | Persistent water leak alarm |
| `Open Water Valves` | Open both valves |
| `Close Water Valves` | Close both valves |
| `Reset Water Leak Alarm` | Reset the alarm after the leak is resolved |
| `Allow Opening During Leak Alarm` | Allow opening while a saved alarm is active |
| `Disable Water Leak Sensor 1/2` | Exclude a sensor from emergency logic |
| `Hot Water Recirculation Pump` | Control the recirculation pump |
