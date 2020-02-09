# Анализ варианта "Контроллер Умного Дома"

## Компоненты

Система может состоять из следующих компонентов, при этом они не все обязательны для использования:

- **Strix Studio** среда разработки пользовательских интерфейсов, модулей расширений и прошивок датчиков на базе IntelliJ IDEA Community Edition.
  
- **Strix Dashboard** нативное приложение запуска пользовательской панели управления для ОС: Windows, Linux (Ubuntu, CentOS), MacOS, Android, iOS. Все программирование и разработка интерфейсов должна осуществляется в Strix Studio.
  
- **Strix Gatway** шлюз для связи с облаком. Возможно реализовать на базе RPi. Форм фактор DIN-рейка или Box.

- **Strix Node** локальный сервер для создания приватного частного центра обработки данных. В качестве платформы используется Intel NUC или x86 rack mount серверы, в зависимости от планируемой нагрузки.

- **Strix Cloud** облачный центр обработки данных.

- Базовые модули интеграции и автоматизации. Такие например как: 
   - база драйверов под различные IoT устройва.
   - интеграция с голосовыми помощниками: Алиса, Siri, Google Assistent, Маруся, Alexa.
   - поддержка видеопотоков со всех современных IP-камер, а также ONVIF, управление поворотом камер PTZ.
   - интеграция с интерном для поддержки домофонов.

## Технологии:

Основные технологии планируемые к использованию в проекте:

- **Strix Sensor** 
  - Arch: Firmware image for support MCU. 
  - Backend: C/ASM,

- **Strix Studio**
  - Arch: IntelliJ based App. 
  - Plugins: Kotlin,

- **Strix Dashboard**
  - Arch: Native App. 
  - Logic: Kotlin\Kotlin Native. 
  - GUI: TornadoFX.

- **Strix Gateway**
  - Arch: Firmware image for support MCU.
  - Backend: Go.
  - API: OpenAPI.
  - Front: React.

- **Strix Cloud\Strix Node**
  - Arch: Docker based microservices.
  - Orchestration: K8S, Ansible.
  - Backend: Go.
  - API: OpenAPI.
  - DB: Cassandra
  - Msg Broker: Kafka.
  - Aggregation engine: Kafka steams.
  - Front: React.