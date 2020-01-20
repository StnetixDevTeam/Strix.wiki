# Minikube
## Установка
### Windows
**1.** Для начала необходимо убедиться в том, что ваша ОС поддерживает виртуализацию с использованием гипервизора Hyper-V или VirtualBox. Для проверки доступности Hyper-V введите команду:

```
systeminfo
```

Если вы видите данный вывод, то ваша система(Windows) поддерживает данный гипервизор:

```
Hyper-V Requirements:     VM Monitor Mode Extensions: Yes
                          Virtualization Enabled In Firmware: Yes
                          Second Level Address Translation: Yes
                          Data Execution Prevention Available: Yes
```

А если вывод нижеследующий, то гипервизор  уже установлен и готов к работе(шаг по установке гипервизора можно пропустить):

```
Hyper-V Requirements:     A hypervisor has been detected. Features required for Hyper-V will not be displayed.
```
**Установка гипервизора***:
* Hyper-V:
    
Убедитесь, что соблюдены следующие требования:
* Windows 10 Корпоративная, профессиональная или образовательная;
* 64-разрядный процессор с поддержкой преобразования адресов второго уровня (SLAT);
* ЦП должен поддерживать расширения режима мониторинга виртуальной машины (VT-c на процессорах Intel);
* Не менее 4 ГБ оперативной памяти.

Установка Hyper-V:
* Щелкните правой кнопкой мыши кнопку Windows и выберите пункт "Приложения и компоненты".
* Выберите **программы и компоненты** справа в разделе связанные параметры.
* Выберите пункт **Включение или отключение компонентов Windows**.
* Выберите **Hyper-V** и нажмите кнопку **ОК**.

![](https://docs.microsoft.com/ru-ru/virtualization/hyper-v-on-windows/quick-start/media/enable_role_upd.png)

Установка VirtualBox:
* Скачайте и установите [VirtualBox](https://download.virtualbox.org/virtualbox/6.1.2/VirtualBox-6.1.2-135663-Win.exe) с официального сайта.

**2.** Установка и запуск `Minikube`.

Скачайте пакет установки [minikube-installer.exe](https://github.com/kubernetes/minikube/releases/latest/download/minikube-installer.exe) и запустите его.

Для того чтобы убедиться в том что `minikube` установлен корректно введите следующие команды:

```
minikube start --vm-driver=<driver_name>
```

Где `driver_nmae` это `virtualbox` или `hyperv`, в зависимости от установленного гипервизора.

```
minikube status
```

Вывод должен быть похож на следующий:

```
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured
```

После чего можно временно остановить кластер:

```
minikube stop
```

**3.** Установка `kubectl`.

Для управления локальными проектами в `minikube` вам понадобится утилита `kubectl`.

* Скачайте последний стабильный [Релиз](https://storage.googleapis.com/kubernetes-release/release/v1.17.0/bin/windows/amd64/kubectl.exe)
* Также необходимо добавить путь до утилиты в переменные среды(PATH)
  **Панель управления -> Система -> Дополнительно -> Переменные среды**

### Linux
**1.** Для установки `minikube` на Linux также необходимо иметь один из гипервизоров:
* KVM
* VirtualBox

