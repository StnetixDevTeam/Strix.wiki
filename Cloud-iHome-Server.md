# Анализ варианта "Контроллер Умного Дома"

## Протоколы

Планируются для поддержки следующие протоколы: AMX, KNX, HDL, Crestron, Modbus, BACnet, Helvar, Beckhoff, Clipsal, Elko EP, Lutron, MQTT, Domintell, Duotecno, Global Caché, Larnitech, Z-wave.


## Компоненты

При анализе были выявлена необходимость в следующих компонентах системы:

- Strix Studio
  Среда разработки интерфейсов и серверных проектов.
  Возможно создать на базе IntelliJ IDEA Community Edition.
  Базовый язык системы и модулей расширений - Python.
  Базовый язык программирования прошивок модулей на базе STM32/ESP32/ESP8266/... - MicroPython
  
- Нативное приложение панели управления
  ОС: Windows, Android, iOS, MacOS,
  Все программирование и разработка интерфейсов должна осуществляется в Strix Studio
  
- Strix Gatway
  Локальный сервер управления и шлюз для связи с облаком
  Возможно реализовать на базе RPi, NUC, собственный промышленный контроллер
  
- База драйверов под различные IoT устройва

- Python модули интеграции и автоматизации

- API облака и сервера

- Интерком компонент
  Должен поддерживаться аудио, видеопотоки, открытие дверей для интеграции домофонов. 
  Интеграция с домофонами Mobotix, Siedle, 2N, TrueIP, BusIP, DoorBird и другие. 
  
- Интеграция с IP-камерами
  Поддержка видеопотоков со всех современных IP-камер, а также ONVIF, управление поворотом камер PTZ.
  
- Интеграция с голосовыми помощниками
  Алиса, Siri, Google Assistent, Маруся, Alexa

## Технологии:

- Strix Sensor
	Arch: Firmware image for support MCU,
	Backend: MicroPython, C/ASM,

- Strix Studio
	Arch: IntelliJ based App,
	Plugins based on Kotlin\Java,

- Windows\Linux\Android\iOS\Mac Strix App
	Arch: Native App,
	Logic: Kotlin\Kotlin Native,
	GUI: TornadoFX,

- Strix Gateway
	Arch: Firmware image for support MCU/Docker image for x86,
	Backend: Python, Sanic,
	API: Swagger,
	Timeseries DB: InfluxDB,
	Front: React,

- Strix Cloud
	Arch: Docker based microservices,
	Orchestration: K8S, Ansible,
	Backend: Python, Sanic,
	API: Swagger,
	Timeseries DB: Cassandra,
	Main DB: MongoDB,
	Msg Broker: Kafka,
	Aggregation msg: KSQL,
	Front: React,