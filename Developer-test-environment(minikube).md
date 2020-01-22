
* [Minikube](#Minikube)
  * [Installation](#Installation)
    * [Windows](#Windows)
    * [Linux (на примере Ubuntu 18.04 LTS)](#Linux-на-примере-Ubuntu-1804-LTS)
    * [MacOS](#MacOS)
  * [Verification](#Verification)
  * [Enable Kubernetes Dashboard](#Enable-Kubernetes-Dashboard)
# Minikube

`Minikube` - утилита командной строки для настройки и запуска одной ноды кластера `Kubernetes` в виртуальной машине на локальном компьютере.
Данный вариант просто идеально подходит для первого знакомства с кластером под управлением Kubernetes и выполнения несложных лабораторных работ.

## Installation

Прежде чем приступить к установке Minikube, нужно убедиться, что в системе поддерживается виртуализация VT-x/AMD-v. Также необходимо установить один из гипервизоров поддерживаемых проектом `minikube`.

### Windows

**1. Установка гипервизора.**

Для начала необходимо убедиться в том, что ваша ОС поддерживает виртуализацию с использованием гипервизора Hyper-V или VirtualBox. Для проверки доступности Hyper-V введите команду:

```shell
systeminfo
```

Если вы видите данный вывод, то ваша система(Windows) поддерживает данный гипервизор:

```shell
Hyper-V Requirements:   VM Monitor Mode Extensions: Yes
                        Virtualization Enabled In Firmware: Yes
                        Second Level Address Translation: Yes
                        Data Execution Prevention Available: Yes
```

А если вывод нижеследующий, то гипервизор  уже установлен и готов к работе(шаг по установке гипервизора можно пропустить):

```shell
Hyper-V Requirements:     A hypervisor has been detected. Features required for Hyper-V will not be displayed.
```

**!!!Внимание!!!**

Убедитесь, что соблюдены следующие требования:

* Windows 10 Корпоративная, профессиональная или образовательная;
* 64-разрядный процессор с поддержкой преобразования адресов второго уровня (SLAT);
* ЦП должен поддерживать расширения режима мониторинга виртуальной машины (VT-c на процессорах Intel);
* Не менее 4 ГБ оперативной памяти.

**Установка Hyper-V для Windows:**

* Щелкните правой кнопкой мыши кнопку Windows и выберите пункт "Приложения и компоненты".
* Выберите **программы и компоненты** справа в разделе связанные параметры.
* Выберите пункт **Включение или отключение компонентов Windows**.
* Выберите **Hyper-V** и нажмите кнопку **ОК**.

![Hyper-v](https://docs.microsoft.com/ru-ru/virtualization/hyper-v-on-windows/quick-start/media/enable_role_upd.png)

**Установка VirtualBox для Windows:**

* Скачайте и установите [VirtualBox](https://download.virtualbox.org/virtualbox/6.1.2/VirtualBox-6.1.2-135663-Win.exe) с официального сайта.

**2. Установка и запуск `Minikube`.**

Скачайте пакет установки [minikube-installer.exe](https://github.com/kubernetes/minikube/releases/latest/download/minikube-installer.exe) и запустите его.

**3. Установка `kubectl`.**

Для управления локальными проектами в `minikube` вам понадобится утилита `kubectl`.

* Скачайте последний стабильный [Релиз](https://storage.googleapis.com/kubernetes-release/release/v1.17.0/bin/windows/amd64/kubectl.exe)
* Также необходимо добавить путь до утилиты в переменные среды(PATH)
  **Панель управления -> Система -> Дополнительно -> Переменные среды**

### Linux (на примере Ubuntu 18.04 LTS)

**1. Утсановка гипервизора.**

Для установки `minikube` на Linux также необходимо иметь один из гипервизоров:

* KVM
* VirtualBox

**Установка гипервизора KVM**:

Перед настройкой KVM рекомендуется проверить совместимость сервера с технологиями виртуализации:

```shell
egrep -c '(vmx|svm)' /proc/cpuinfo
```

Вывод содержащий цифры отличные от нуля говорят о том, что данный сервер имеет поддержку.

Второй способ:

```shell
sudo apt install cpu-checker
kvm-ok
```

Успешный вывод:

```shell
INFO: /dev/kvm exists
KVM acceleration can be used
```

Далее установим необходимые пакеты:

```shell
sudo apt install qemu qemu-kvm libvirt-bin bridge-utils virtinst
```

Запустим сервис виртуализации:

```shell
sudo service libvirtd start
```

Добавим его в автозапуск системы:

```shell
sudo update-rc.d libvirtd enable
```

Проверим статус:

```shell
service libvirtd status
```

**Установка гипервизора VirtualBox**:

Для начала необходимо установить необходимые системные пакеты:

```shell
sudo apt install gcc make linux-headers-$(uname -r) dkms
```

Далее добавляем репозиторий:

```shell
wget -q https://www.virtualbox.org/download/oracle_vbox_2016.asc -O- | sudo apt-key add -

get -q https://www.virtualbox.org/download/oracle_vbox.asc -O- | sudo apt-key add -

sudo sh -c 'echo "deb http://download.virtualbox.org/virtualbox/debian $(lsb_release -sc) contrib" >> /etc/apt/sources.list.d/virtualbox.list'
```

Обновим индекс пакетов и установим VirtualBox:

```shell
sudo apt update

sudo apt install virtualbox virtualbox-ext-pack
```

**2. Установка `minikube`.**

Скачайте пакет и установите его с помощью следующих команд:

```shell
wget https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64

chmod +x minikube-linux-amd64

sudo mv minikube-linux-amd64 /usr/local/bin/minikube
```

**3. Установка `kubectl`.**

Для управления локальными проектами в `minikube` вам понадобится утилита `kubectl`.

```shell
curl -LO https://storage.googleapis.com/kubernetes-release/release/`curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt`/bin/linux/amd64/kubectl
```

Далее необходимо сделать файл исполняемым:

```shell
chmod +x ./kubectl
```

И добавить его в переменную `PATH`

```shell
sudo mv ./kubectl /usr/local/bin/kubectl
```

### MacOS

**1. Установка гипервизора VirtualBox.**

Скачайте [пакет](https://download.virtualbox.org/virtualbox/6.1.2/VirtualBox-6.1.2-135662-OSX.dmg) с официального сайта и выполните все шаги установки.

**2. Установка `minikube`.**

**Первый способ:**

Установите на вашу систему пакетный менеджер [Homebrew](https://brew.sh/) по инструкции с главной страницы, далее выполните команду:

```shell
brew install minikube
```

**Второй способ:**

Скачайте бинарный файл и добавьте путь до исполняемого файла в переменную `PATH`:

```shell
curl -Lo minikube https://storage.googleapis.com/minikube/releases/latest/minikube-darwin-amd64 && chmod +x minikube

sudo mv minikube /usr/local/bin
```

**3. Установка `kubectl`.**

Скачайте последнюю версию пакета и установите права

```shel
curl -LO "https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/darwin/amd64/kubectl"

chmod +x ./kubectl
```

Добавьте путь до исполняемого файла в переменную `PATH`:

```shell
sudo mv ./kubectl /usr/local/bin/kubectl
```

## Verification

Для того чтобы убедиться в том что `minikube` установлен корректно введите следующие команды:

```shell
minikube start --vm-driver=<driver_name>
```

Где `driver_nmae` это `virtualbox`,`hyperv`,`kvm2` в зависимости от установленного гипервизора.

```shell
minikube status
```

Вывод должен быть похож на следующий:

```shell
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured
```

После чего можно временно остановить кластер:

```shell
minikube stop
```

## Enable Kubernetes Dashboard

Kubernetes поставляется вместе с веб панелью которая позволяет управлять вашим кластером без использования командной строки. Аддон с веб панелью поставляется по умолчанию.

![Dashboard](https://d33wubrfki0l68.cloudfront.net/349824f68836152722dab89465835e604719caea/6e0b7/images/docs/ui-dashboard.png)

```shell
minikube addons list
```

Вывод:

```shell
- addon-manager: enabled
- coredns: disabled
- dashboard: enabled
- default-storageclass: enabled
- efk: disabled
- freshpod: disabled
- heapster: disabled
- ingress: disabled
- kube-dns: enabled
- metrics-server: disabled
- registry: disabled
- registry-creds: disabled
- storage-provisioner: enabled
```

Чтобы открыть веб панель в браузере используемым по-умолчанию выполните:

```shell
minikube dashboard
```

Для получения URL:

```shell
minikube dashboard --url
```

Вывод:

```shell
http://192.168.39.117:30000
```
