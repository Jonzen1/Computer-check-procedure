Computer Check Procedure
========================
https://oldyesoft.22web.org/goto/pcblog/

## 火牛 Power Supply/AC Adapter

## 機身 Body

變形 notebook 須當面摺合開關檢查清楚

👉🏼要求 Seller 開合示範

## 喇叭 Speaker

## 上網 Wireless Network

## BIOS

> **一律先hold key後Power**

**Sony**:        F2/Assis, F11 boot menu

- ▲             先F3/F4後Power
- ▲             For TR2E , [Esc] boot menu

**Lenovo**:      F1, F12 boot nenu

- ▲             Enter to interrupt startup

**DELL**:        F2, F12 boot menu

**Toshiba**:     F2, Insert, Esc

**Fujitsu**:     F2/Support

- ▲平板:         Vol- & Power

**Microsoft**:   Vol+ & Power

**ASUS**:        F2/Del

- ▲電競掌機:      Vol- & Power

**MSI, Gigabyte** 底板 : Del

**ASRock**: F2

## 電池
Windows 8 or newer:

```
powercfg /batteryreport
```
```
%userprofile%
```
Full÷Design×100

## RAM
```
wmic memorychip get devicelocator, capacity, speed, partnumber, manufacturer
```
```
wmic memorychip list full
```
Powershell:
```
Get-CimInstance -ClassName Win32_PhysicalMemory
```
---
![DDR to DDR4 centimetre](https://i.ytimg.com/vi/fBF8eIbHxyk/maxresdefault.jpg)
![DDR to DDR3 centimetre](https://www.szyunze.com/wp-content/uploads/2023/08/DDR-DDR2-DDR3-751x800.jpg)

## 架生

- [ ] Screwdriver
- [ ] HDMI cable
- [ ] VGA cable adapter
- [ ] CHERRY G84-4100
- [ ] Microsoft Basic Optical Mouse / CHERRY Wheelmouse optical
- [ ] USB hub (Orico/lenovo/Philips)
- [ ] USB port extension (old Logitech one, 非延長線)
- [ ] Battery powered, Bluetooth AUX speaker
- [ ] AUX 3.5mm cable
- [ ] USB WiFi Receiver
---
### USB Storage
- [ ] DRIVER of USB WiFi Receiver
- [ ] CoreTemp
- [ ] CPU-Z
- [ ] GPU-Z TechPowerUp
- [ ] HWinfo32_64
- [ ] CrystralDiskInfo
### Ventoy Bootable USB

If issues occurred, disable Secure Boot.