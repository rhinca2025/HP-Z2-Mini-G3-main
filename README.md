

EFI Files for HP Z2 Mini G3 (Work in Progress)

## Specs:
- System Model	HP Z2 Mini G3 Workstation	
- System Type	x64-based PC	
- Processor	Intel(R) Core(TM) i7-7700 CPU @ 3.60GHz, 3601 Mhz, 4 Core(s), 8 Logical Processor(s)
- iGPU: Intel(R) HD Graphics 630
- eGPU: NVIDIA Quadro M620
- PCIe: Intel(R) Xeon(R) E3 - 1200/1500 v5/6th Gen Intel(R) Core(TM) PCIe Controller (x16)
- Wi-Fi: Intel(R) Dual Band Wireless-AC 8265
- Ethernet: Intel(R) Ethernet Connection I219-LM
- Audio: Realtek High Definition Audio
- Audio: Intel(R) Display Audio
- USB: Intel(R) USB 3.0 eXtensible Host Controller
- BIOS Version/Date	HP N53 Ver. 01.91, 1/30/2024	
- SMBIOS Version	2.7	
- Embedded Controller Version	5.55	
- BIOS Mode	UEFI	
- Secure Boot State	Off

## Peripherals:
- Dual HP EliteDisplay E272q
- Logitech G305
- HP Keyboard 320K
- BT Speaker Sony SRS-XB30
- Lenovo 500 Camera
- Sennheiser USB Headset (voip)

## Current OS
- TBD

## Bootloader
- [OpenCore](https://dortania.github.io/OpenCore-Install-Guide/) 

## Awsome apps i use in all my hacks.
- [Tiles](https://freemacsoft.net/tiles/)
- [SensibleSideButtons](https://sensible-side-buttons.archagon.net)
- [iStat Menus](https://bjango.com/mac/istatmenus/)
- [MonitorControl](https://github.com/MonitorControl/MonitorControl)

## BIOS Settings
- Advanced -> HP Sure Recover
  - All is **Off**

- Advanced -> Boot Options
  - Startup Delay 5
  - Disable **Fast Boot**
  - Disable **CD-ROM Boot**
  - Enable **USB Storage Boot**
  - Disable **Network (PXE) Boot**
  - After Power Loss **Power Off**
  - UEFI & Legacy Boot order, is up to you.
  
- Advanced -> Secure Boot Configuration
  - Select **Legacy Support Disable and Secure Boot Disable**
  - Everything else unchecked.

- Advanced -> System Options
  - Enable **Turbo-boost**
  - Enable **Hyperthreading**
  - Enable **Multi-processor**
  - Enable **Virtualization Technology (VTx)**
  - Disable **Virtualization Technology for Directed I/O (VTd)**
  - Enable **Allow PCIe/PCI SERR# Interrupt**
  - Everything else unchecked.

- Advanced -> Built-in Device Options
  - Enable **Embedded LAN Controller**
  - Disable **Wake on LAN**
  - Disable **Dust Filter**
  - Video memory size **512MB**
  - Enable **Audio Device**
  - Enable **Microphone**
  - Enable **Internal Speakers**
  - Idle Fan Speed set @ **10%**
  - Enable **M.2 USB / Bluetooth**
  - Everything else unchecked.

- Advanced -> Port Options
  - Disable **eSATA Port**
  - Everything else **Enabled**
  - Restrict USB Devices **Allow all USB Devices**

- Advanced > Option ROM Launch Policy
  - Configure Option ROM Launch Policy **All UEFI**

- Advanced -> Power Management Options
  - Runtime Power Management **Enable**
  - Extended Idle Power States **Enable**
  - S4/S5 Maximum Power Savings **Disable**
  - SATA Power Management **Enable**
  - Allow waking from S4/S5 via keyboard/mouse **Disable**
  - Unique Sleep State Blink Rates **Disable** 

- Advanced -> Remote Management Options
  - Intel Management Engine is **enabled**
  - Everything else unchecked or greyed out.

- Advanced -> Slot Settings
  - All slots **enabled** and **auto**
