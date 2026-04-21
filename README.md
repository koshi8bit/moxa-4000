# Moxa PLC

# Install
Default IP: 
```
192.168.127.254  # 1 down
192.168.126.254  # 2 up
255.255.255.0
COM port 115200
```
```
login: moxa
pass: moxa
```

https://www.moxa.com.cn/products/industrial-edge-connectivity/controllers-and-ios/advanced-controllers-and-i-os/iothinx-4530-series#resources

## configure

```
sudo mx-set-def
# wait
```

```
sudo vim /etc/network/interfaces
```
<details>
<summary>Default config</summary>

```
# interfaces(5) file used by ifup(8) and ifdown(8)
# Include files from /etc/network/interfaces.d:
source-directory /etc/network/interfaces.d
auto eth0 eth1 lo
iface lo inet loopback
iface eth0 inet static
        address 192.168.127.254
        network 192.168.127.0
        netmask 255.255.255.0
        broadcast 192.168.127.255
iface eth1 inet static
        address 192.168.126.254
        network 192.168.126.0
        netmask 255.255.255.0
        broadcast 192.168.126.255

```
</details>

```
auto eth0
allow-hotplug eth0
iface eth0 inet dhcp   # нижний ETH

auto eth1
iface eth1 inet static
address 10.3.51.xxx/8  # верхний LAN
```
```
sudo init 6
```
```
sudo ifconfig
```
---
```
sudo -i 
echo "deb http://archive.debian.org/debian stretch main contrib non-free" > /etc/apt/sources.list
exit
sudo apt-get update && sudo apt-get install -y mc vim curl passwd sudo net-tools ifupdown tree jq
```

# Python
## libs
```sh
mkdir /home/moxa/py && cd $_
# copy files to moxa
tar -xf library.tar.gz && tar -xf sample.tar.gz


# skip it
chmod +x moxa-iothinx-4530-series-firmware-v1.6.0.sh
sudo ./moxa-iothinx-4530-series-firmware-v1.6.0.sh
```

```sh
cd ~/py/library/iothinx/python
chmod +x ./install.sh
sudo ./install.sh

sudo pip3 install pyserial argparse
# если не сработало - ребутай
```

## python 3.12
```bash
sudo apt-get install -y dirmngr software-properties-common ca-certificates
# sudo apt install software-properties-common
# apt-get install ca-certificates

sudo add-apt-repository ppa:deadsnakes/ppa
```


## example

`НУМЕРАЦИЯ МОДУЛЕЙ С 1, не с 0`
```sh
cd ~/py/sample/iothinx/python/io
sudo python3 ./tc.py -s 3 -c 0 -n 1
sudo python3 ./relay.py -s 1 -c 0
sudo python3 ./do.py -s 4 -c 0
sudo python3 ./ai.py -s 4 -c 0
echo > do_pwm.py && vim do_pwm.py && sudo python3 ./do_pwm.py -s 4 -c 0
```

pwm tests
```py
'''
    Copyright (C) 2019 Moxa Inc. All rights reserved.
    SPDX-License-Identifier: Apache-2.0

    DO Python Sample Application

    Date          Author            Comment
    2019-02-11    William Chang     Created it.
'''

##
# @file do.py
# @copyright 2019 Moxa Inc. All rights reserved.
# @date 2019-02-11
# @author William Chang
# @version V1.0
# @brief <b>DO Sample</b>
# @details <b>Library:</b><br>
# @link DO DO APIs @endlink
# @include do.py

from ioThinx_4530 import ioThinx_4530_API
import argparse
import time

DO_MODE_DO = 0
DO_MODE_PWM = 1
DO_PWM_STOP = 0
DO_PWM_START = 1



def main():
    parser = argparse.ArgumentParser(description="DO sample program.")
    parser.add_argument("-s", "--slot", dest="do_slot", type=int, default=1)
    parser.add_argument("-c", "--channel", dest="do_channel", type=int, default=0)
    parser.add_argument("-a", "--aa", dest="a", type=int, default=0)
    parser.add_argument("-b", "--bb", dest="b", type=int, default=0)
    args = parser.parse_args()

    do_slot = args.do_slot
    do_channel = args.do_channel
    do_count = 1

    print("DO slot =  {}".format(do_slot))
    print("DO channel = {}".format(do_channel))

    device = ioThinx_4530_API.ioThinx_4530_API()

    do_mode = [DO_MODE_PWM] * do_count
    device.ioThinx_DO_Config_SetModes(do_slot, do_channel, do_count, do_mode)

    print(device.ioThinx_DO_Config_GetPwmConfigures(do_slot, do_channel, do_count))
    print(device.ioThinx_DO_Config_SetPwmConfigures(do_slot, do_channel, do_count, [args.a], [args.b]))
    device.ioThinx_IO_Config_Reload()

    device.ioThinx_DO_SetPwmStarts(do_slot, [DO_PWM_START]*do_count)

    print(device.ioThinx_DO_Config_GetPwmConfigures(do_slot, do_channel, do_count))

    # print("ioThinx_DO_GetPwmCounts =  {}".format(device.ioThinx_DO_GetPwmCounts(do_slot, do_channel, do_count)))
    # print("ioThinx_DO_GetPwmCounts =  {}".format(device.ioThinx_DO_GetPwmCounts(do_slot, do_channel, do_count)))
    # print(device.ioThinx_DO_GetPwmCounts(do_slot, do_channel, do_count))


    # while True:
    #     time.sleep(1)



    # # temporarily set config
    # device.ioThinx_DO_Config_SetModes(do_slot, do_channel, do_count, do_mode)
    # device.ioThinx_DO_Config_SetPwmConfigures(do_slot, do_channel, do_count, [2000], [2000])
    # device.ioThinx_DO_SetPwmStarts(do_slot, [1])

    # # reload config
    # device.ioThinx_IO_Config_Reload()
    # do_values = device.ioThinx_DO_GetValues(do_slot)
    # do_values[do_channel] = 1
    # device.ioThinx_DO_SetValues(do_slot, do_values)

    # print("do_values = {}".format(do_values))

    # # set value
    # while True:
    #     # invert do value
    #     # if do_values[do_channel] == 0:
    #     #     do_values[do_channel] = 1
    #     # else:
    #     #     do_values[do_channel] = 0
    #     # device.ioThinx_DO_SetValues(do_slot, do_values)
    #     print("[ {}:{}] DO value = {}".format(do_slot, do_channel, do_values[do_channel]))
    #     if input("Press 'q' to exit. other keys to continue") == 'q':
    #         break


if __name__ == '__main__':
    main()
```

---

## FP+-
В чем разница между модулями дополнительного питания 45MR-7210 и 45MR-7820 ?
- 45MR-7210 – это дополнительный модуль питания, когда суммарное потребление подключаемых модулей превышает 1 A;
- 45MR-7820 – это модуль расширения с дополнительными точками подключения к шине FP+/FP- 

Для просчёта энергопотребления контроллера и шлюза ioThinx у MOXA есть онлайн калькулятор для автоматического расчёта места установки модулей питания - http://iothinxcalculator.moxa.com/

---

Что подразумевается под шиной fp+/fp-?

Это шина для подключения к линии питания каналов ввода/вывода (Field Power). Она используется в основном на каналах DI. Если нет внешней шины, через которую можно подключать каналы к общей линии FP+/FP- головного модуля (или модуля питания 45MR-7210), то для этого можно использовать модули 45MR-7820.


![02](./img/01.png)

---
DI

![di](./img/di.png)

---
DO

![do](./img/do.png)

## 1

https://www.moxa.com/en/products/industrial-edge-connectivity/controllers-and-ios/advanced-controllers-and-i-os/iothinx-4530-series


## apt-get update
```
echo "deb http://archive.debian.org/debian stretch main contrib non-free" > /etc/apt/sources.list
sudo apt-get update  
```
---
```
sudo vim /etc/apt/sources.list
```
```
deb mirror://debian.moxa.com/debian/mirrors stretch main contrib non-free

deb  http://archive.debian.org/debian stretch main contrib non-free
#deb-src  http://deb.debian.org/debian stretch main contrib non-free

deb  http://archive.debian.org/debian stretch-updates main contrib non-free
#deb-src  http://deb.debian.org/debian stretch-updates main contrib non-free

deb  http://archive.debian.org/debian stretch-backports main contrib non-free
#deb-src  http://deb.debian.org/debian stretch-backports main contrib non-free

#deb  http://security.debian.org/ stretch/updates main contrib non-free
deb  http://security.debian.org/debian-security stretch/updates main contrib non-free
#deb-src  http://security.debian.org/ stretch/updates main contrib non-free
```
---
OLD

```
deb mirror://debian.moxa.com/debian/mirrors stretch main contrib non-free

deb  http://deb.debian.org/debian stretch main contrib non-free
#deb-src  http://deb.debian.org/debian stretch main contrib non-free

deb  http://deb.debian.org/debian stretch-updates main contrib non-free
#deb-src  http://deb.debian.org/debian stretch-updates main contrib non-free

deb  http://deb.debian.org/debian stretch-backports main contrib non-free
#deb-src  http://deb.debian.org/debian stretch-backports main contrib non-free

deb  http://security.debian.org/ stretch/updates main contrib non-free
#deb-src  http://security.debian.org/ stretch/updates main contrib non-free
```

### Фиксик
До
```
vim /etc/apt/sources.list
```
```
deb mirror://debian.moxa.com/debian/mirrors stretch main contrib non-free

deb  http://deb.debian.org/debian stretch main contrib non-free
#deb-src  http://deb.debian.org/debian stretch main contrib non-free

deb  http://deb.debian.org/debian stretch-updates main contrib non-free
#deb-src  http://deb.debian.org/debian stretch-updates main contrib non-free

deb  http://deb.debian.org/debian stretch-backports main contrib non-free
#deb-src  http://deb.debian.org/debian stretch-backports main contrib non-free

deb  http://security.debian.org/ stretch/updates main contrib non-free
#deb-src  http://security.debian.org/ stretch/updates main contrib non-free
```



