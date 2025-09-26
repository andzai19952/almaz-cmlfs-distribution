
Get a list with modules enabled on your machine:
```
make localyesconfig
```

You will see the next output:

```
WARNING: RAID6_PQ is required, but nothing in the
  current config selects it.
WARNING: UVC_COMMON is required, but nothing in the
  current config selects it.
WARNING: BT_RTL is required, but nothing in the
  current config selects it.
WARNING: BT_BCM is required, but nothing in the
  current config selects it.
WARNING: DRM_GPUVM is required, but nothing in the
  current config selects it.
WARNING: XOR_BLOCKS is required, but nothing in the
  current config selects it.
WARNING: VHOST_IOTLB is required, but nothing in the
  current config selects it.
WARNING: KVM_XFER_TO_GUEST_WORK is required, but nothing in the
  current config selects it.
WARNING: CRYPTO_USER_API is required, but nothing in the
  current config selects it.
WARNING: VIDEOBUF2_V4L2 is required, but nothing in the
  current config selects it.
WARNING: DRM_EXEC is required, but nothing in the
  current config selects it.
WARNING: SLHC is required, but nothing in the
  current config selects it.
WARNING: DRM_TTM_HELPER is required, but nothing in the
  current config selects it.
WARNING: VHOST is required, but nothing in the
  current config selects it.
WARNING: VIDEOBUF2_CORE is required, but nothing in the
  current config selects it.
WARNING: DRM_SCHED is required, but nothing in the
  current config selects it.
WARNING: VIDEOBUF2_MEMOPS is required, but nothing in the
  current config selects it.
WARNING: INTEL_RAPL_CORE is required, but nothing in the
  current config selects it.
WARNING: IRQ_BYPASS_MANAGER is required, but nothing in the
  current config selects it.
WARNING: VIRTIO_VSOCKETS_COMMON is required, but nothing in the
  current config selects it.
WARNING: VIDEOBUF2_VMALLOC is required, but nothing in the
  current config selects it.
WARNING: TAP is required, but nothing in the
  current config selects it.
WARNING: RAID6_PQ is required, but nothing in the
  current config selects it.
WARNING: UVC_COMMON is required, but nothing in the
  current config selects it.
WARNING: BT_RTL is required, but nothing in the
  current config selects it.
WARNING: BT_BCM is required, but nothing in the
  current config selects it.
WARNING: DRM_GPUVM is required, but nothing in the
  current config selects it.
WARNING: XOR_BLOCKS is required, but nothing in the
  current config selects it.
WARNING: VHOST_IOTLB is required, but nothing in the
  current config selects it.
WARNING: KVM_XFER_TO_GUEST_WORK is required, but nothing in the
  current config selects it.
WARNING: CRYPTO_USER_API is required, but nothing in the
  current config selects it.
WARNING: VIDEOBUF2_V4L2 is required, but nothing in the
  current config selects it.
WARNING: DRM_EXEC is required, but nothing in the
  current config selects it.
WARNING: SLHC is required, but nothing in the
  current config selects it.
WARNING: DRM_TTM_HELPER is required, but nothing in the
  current config selects it.
WARNING: VHOST is required, but nothing in the
  current config selects it.
WARNING: VIDEOBUF2_CORE is required, but nothing in the
  current config selects it.
WARNING: DRM_SCHED is required, but nothing in the
  current config selects it.
WARNING: VIDEOBUF2_MEMOPS is required, but nothing in the
  current config selects it.
WARNING: INTEL_RAPL_CORE is required, but nothing in the
  current config selects it.
WARNING: IRQ_BYPASS_MANAGER is required, but nothing in the
  current config selects it.
WARNING: VIRTIO_VSOCKETS_COMMON is required, but nothing in the
  current config selects it.
WARNING: VIDEOBUF2_VMALLOC is required, but nothing in the
  current config selects it.
WARNING: TAP is required, but nothing in the
  current config selects it.
module cuse did not have configs CONFIG_CUSE
module mei_pxp did not have configs CONFIG_INTEL_MEI_PXP
module videobuf2_memops did not have configs CONFIG_VIDEOBUF2_MEMOPS
module vhost_iotlb did not have configs CONFIG_VHOST_IOTLB
module vsock did not have configs CONFIG_VSOCKETS
module mxm_wmi did not have configs CONFIG_MXM_WMI
module i2c_mux did not have configs CONFIG_I2C_MUX
module dell_smm_hwmon did not have configs CONFIG_SENSORS_DELL_SMM
module mei_hdcp did not have configs CONFIG_INTEL_MEI_HDCP
module videodev did not have configs CONFIG_VIDEO_DEV
module kvm_intel did not have configs CONFIG_KVM_INTEL
module videobuf2_vmalloc did not have configs CONFIG_VIDEOBUF2_VMALLOC
module algif_skcipher did not have configs CONFIG_CRYPTO_USER_API_SKCIPHER
module coretemp did not have configs CONFIG_SENSORS_CORETEMP
module uhid did not have configs CONFIG_UHID
module uvc did not have configs CONFIG_UVC_COMMON
module intel_rapl_msr did not have configs CONFIG_INTEL_RAPL
module videobuf2_common did not have configs CONFIG_VIDEOBUF2_CORE
module btrfs did not have configs CONFIG_BTRFS_FS
module nouveau did not have configs CONFIG_DRM_NOUVEAU
module ppp_generic did not have configs CONFIG_PPP
module vhost_vsock did not have configs CONFIG_VHOST_VSOCK
module vfio_iommu_type1 did not have configs CONFIG_VFIO_IOMMU_TYPE1
module snd_hda_codec_idt did not have configs CONFIG_SND_HDA_CODEC_SIGMATEL
module tun did not have configs CONFIG_TUN
module vmw_vsock_virtio_transport_common did not have configs CONFIG_VIRTIO_VSOCKETS_COMMON
module tap did not have configs CONFIG_TAP
module videobuf2_v4l2 did not have configs CONFIG_VIDEOBUF2_V4L2
module drm_exec did not have configs CONFIG_DRM_EXEC
module pcspkr did not have configs CONFIG_INPUT_PCSPKR
module gpu_sched did not have configs CONFIG_DRM_SCHED
module joydev did not have configs CONFIG_INPUT_JOYDEV
module at24 did not have configs CONFIG_EEPROM_AT24
module irqbypass did not have configs CONFIG_IRQ_BYPASS_MANAGER
module iTCO_wdt did not have configs CONFIG_ITCO_WDT
module af_alg did not have configs CONFIG_CRYPTO_USER_API
module hci_vhci did not have configs CONFIG_BT_HCIVHCI
module sha1_ssse3 did not have configs CONFIG_CRYPTO_SHA1_SSSE3
module aesni_intel did not have configs CONFIG_CRYPTO_AES_NI_INTEL
module btbcm did not have configs CONFIG_BT_BCM
module snd_hda_codec_hdmi did not have configs CONFIG_SND_HDA_CODEC_HDMI
module slhc did not have configs CONFIG_SLHC
module drm_gpuvm did not have configs CONFIG_DRM_GPUVM
module intel_powerclamp did not have configs CONFIG_INTEL_POWERCLAMP
module sha512_ssse3 did not have configs CONFIG_CRYPTO_SHA512_SSSE3
module tiny_power_button did not have configs CONFIG_ACPI_TINY_POWER_BUTTON
module vhost_net did not have configs CONFIG_VHOST_NET
module iommufd did not have configs CONFIG_IOMMUFD
module btusb did not have configs CONFIG_BT_HCIBTUSB
module ums_realtek did not have configs CONFIG_USB_STORAGE_REALTEK
module intel_pmc_bxt did not have configs CONFIG_MFD_INTEL_PMC_BXT
module ghash_clmulni_intel did not have configs CONFIG_CRYPTO_GHASH_CLMUL_NI_INTEL
module iTCO_vendor_support did not have configs CONFIG_ITCO_WDT
module userio did not have configs CONFIG_USERIO
module uinput did not have configs CONFIG_INPUT_UINPUT
module vhost did not have configs CONFIG_VHOST
module algif_hash did not have configs CONFIG_CRYPTO_USER_API_HASH
module lpc_ich did not have configs CONFIG_LPC_ICH
module drm_ttm_helper did not have configs CONFIG_DRM_TTM_HELPER
module ath3k did not have configs CONFIG_BT_ATH3K
module polyval_clmulni did not have configs CONFIG_CRYPTO_POLYVAL_CLMUL_NI
module uvcvideo did not have configs CONFIG_USB_VIDEO_CLASS
module serio_raw did not have configs CONFIG_SERIO_RAW
module rc_core did not have configs CONFIG_RC_CORE
module vfio did not have configs CONFIG_VFIO
module mc did not have configs CONFIG_MEDIA_SUPPORT
module qrtr did not have configs CONFIG_QRTR
module xor did not have configs CONFIG_XOR_BLOCKS
module btrtl did not have configs CONFIG_BT_RTL
module uas did not have configs CONFIG_USB_UAS
module cec did not have configs CONFIG_CEC_CORE CONFIG_RAS_CEC
module raid6_pq did not have configs CONFIG_RAID6_PQ
module i2c_dev did not have configs CONFIG_I2C_CHARDEV
module intel_rapl_common did not have configs CONFIG_INTEL_RAPL_CORE
```
Find out all of required modules:

spl is not in kernel
zfs is not as well
intel_oc_wdt is not as well
crc32c_cryptoapi our kernel don't use it

SLHC:
Enable PPP, SLIP, SLIP_COMPRESSED and SLHC will be selected:
```
  │     -> Device Drivers                      
  │       -> Network device support (NETDEVICES [=y])        
  │ (1)     -> PPP (point-to-point protocol) support (PPP [=n]) 
  
  │     -> Device Drivers  
  │       -> Network device support (NETDEVICES [=y])          
  │ (1)     -> SLIP (serial line) support (SLIP [=n])       

  │     -> Device Drivers
  │       -> Network device support (NETDEVICES [=y])       
  │ (1)     -> CSLIP compressed headers (SLIP_COMPRESSED [=n])                                 
```
ATH_COMMON and ATH9K_HW:
Enable ATH9K and ATH_COMMON, ATH9K_HW and ATH9K_COMMON will be selected:
```
  │     -> Device Drivers    
  │       -> Network device support (NETDEVICES [=y])          
  │         -> Wireless LAN (WLAN [=y])                        
  │           -> Atheros/Qualcomm devices (WLAN_VENDOR_ATH [=y])                                 
  │ (1)         -> Atheros 802.11n wireless cards support (ATH9K [=y])                           

```
KVM_XFER_TO_GUEST_WORK:
Enable KVM and specific driver and KVM_X86, KVM_XFER_TO_GUEST_WORK, IRQ_BYPASS_MANAGER will be selected:
```
  │     -> Virtualization (VIRTUALIZATION [=y])                
  │ (1)   -> Kernel-based Virtual Machine (KVM) support (KVM [=n])                               
  │         <*>     KVM for Intel (and compatible) processors support                      
  │         < >     KVM for AMD processors support (NEW) 
  │         [*]     System Management Mode emulation (NEW)                                 
  │         [*]     Support for Microsoft Hyper-V emulation (NEW)                          
  │         [ ]     Support for Xen hypercall interface (NEW)                            
```
XOR_BLOCKS:
choose BTRFS, BCACHEFS, ASYNC_XOR, ASYNC_RAID6_RECOV, MD_RAID456, DM_INTEGRITY
```
  │     -> Device Drivers    
  │       -> Multiple devices driver support (RAID and LVM) (MD [=y])                          
  │ (1)     -> RAID-4/RAID-5/RAID-6 mode (MD_RAID456 [=n])   
```
INTEL_RAPL_CORE:
Choose INTEL_RAPL and INTEL_RAPL_CORE will be selected:
```
  │     -> Device Drivers  
  │ (1)   -> Generic powercap sysfs driver (POWERCAP [=n])     
  │         -> Intel RAPL Support via MSR Interface (INTEL_RAPL [=n])
```
VHOST_IOTLB and VHOST:
Choose driver in VHOST DRIVERS menu:
```
  │     -> Device Drivers  
  │       -> VHOST drivers (VHOST_MENU [=y])                 
  │         <*>   Host kernel accelerator for virtio net   
  │         [*]   Cross-endian support for vhost       
```
BT_RTL:
Enable BLUETOOTH:
```
  │     -> Networking support (NET [=y])                      
  │ (1)   -> Bluetooth subsystem support (BT [=n])          
```
DRM_EXEC, DRM_SCHED and DRM_TTM_HELPER:
DRM_EXEC, DRM_SCHED and DRM_TTM_HELPER all together depend on your GPU DRM driver:
```
  │ Selected by [n]:         
  │   - DRM_KUNIT_TEST [=n] && HAS_IOMEM [=y] && DRM [=y] && KUNIT [=n] && MMU [=y]           
  │   - DRM_GPUVM [=n] && HAS_IOMEM [=y] && DRM [=y]        
  │   - DRM_RADEON [=n] && HAS_IOMEM [=y] && DRM [=y] && PCI [=y] && MMU [=y] && (AGP [=y] || !AGP [=y])                         
  │   - DRM_AMDGPU [=n] && HAS_IOMEM [=y] && DRM [=y] && PCI [=y] && MMU [=y] && !UML         
  │   - DRM_NOUVEAU [=n] && HAS_IOMEM [=y] && DRM [=y] && PCI [=y] && MMU [=y]                 
  │   - DRM_XE [=n] && HAS_IOMEM [=y] && DRM [=y] && PCI [=y] && MMU [=y] && (m [=m] && MODULES [=y] || KUNIT [=n]=y [=y])       
  │   - DRM_XE [=n] && HAS_IOMEM [=y] && DRM [=y] && PCI [=y] && MMU [=y] && (m [=m] && MODULES [=y] || KUNIT [=n]=y [=y])       
  │   - DRM_QXL [=n] && HAS_IOMEM [=y] && DRM [=y] && PCI [=y] && MMU [=y] && HAS_IOPORT [=y]  
  │   - DRM_MSM [=n] && HAS_IOMEM [=y] && DRM [=y] && (ARCH_QCOM || SOC_IMX5 || COMPILE_TEST [=n]) && COMMON_CLK [=n] && IOMMU_SUPPORT [=y] && OF [=n] && (QCOM_AO 
  │   - DRM_PANTHOR [=n] && HAS_IOMEM [=y] && DRM [=y] && (ARM || ARM64 || COMPILE_TEST [=n]) && !GENERIC_ATOMIC64 [=n] && MMU [=y]                          
  │   - DRM_POWERVR [=n] && HAS_IOMEM [=y] && ARM64 && DRM [=y] && PM [=y]                    
```
In my case, i have DRM_NOUVEAU:
```
  │     -> Device Drivers  
  │       -> Graphics support                                
  │         -> Direct Rendering Manager (XFree86 4.1.0 and higher DRI support) (DRM [=y])      
  │ (1)       -> Nouveau (NVIDIA) cards (DRM_NOUVEAU [=n])   

```
I915 GPU driver selected earlier.

VIDEOBUF2_CORE and UVC_COMMON:
1. Enable MEDIA_SUPPORT:
```
  │     -> Device Drivers 
  │ (1)   -> Multimedia support (MEDIA_SUPPORT [=n])           

```
2. Enable VIDEO_DEV:
```
  │     -> Device Drivers  
  │ (1)   -> Multimedia support (MEDIA_SUPPORT [=y])         
  │         -> Media core support                            
  │           -> Video4Linux core (VIDEO_DEV [=n])             

```
3. Disable filter media drivers:

```
  │ │         --- Multimedia support                         
  │ │         [ ]   Filter media drivers                     
  │ │         [ ]   Autoselect ancillary drivers (tuners, sensors, i2c, spi, frontends) (NEW)  
  │ │               Media device types  ----                 
  │ │               Media core support  --->                 
  │ │               Video4Linux options  --->                
  │ │               Media controller options  --->           
  │ │               Digital TV options  --->                 
  │ │               Media drivers  --->                      
  │ │               Media ancillary drivers  --->          
```
VIDEOBUF2_VMALLOC and VIDEOBUF2_V4L2:
Choose whatever videodevices you will use:
1. MEDIA_USB_SUPPORT and USB_VIDEO_CLASS:
```
MEDIA_USB_SUPPORT
  │     -> Device Drivers  
  │       -> Multimedia support (MEDIA_SUPPORT [=y])         
  │         -> Media drivers                                 
  │           -> Media USB Adapters (MEDIA_USB_SUPPORT [=n])
USB_VIDEO_CLASS
  │     -> Device Drivers  
  │       -> Multimedia support (MEDIA_SUPPORT [=y])         
  │         -> Media drivers                                 
  │           -> Media USB Adapters (MEDIA_USB_SUPPORT [=y]) 
  │             -> USB Video Class (UVC) (USB_VIDEO_CLASS [=y])
```
2. USB_GADGET and USB_G_WEBCAM:
```
USB_GADGET
  │     -> Device Drivers 
  │       -> USB support (USB_SUPPORT [=y])                  
  │ (1)     -> USB Gadget Support (USB_GADGET [=n])                   
USB_G_WEBCAM: 
  │     -> Device Drivers  
  │       -> USB support (USB_SUPPORT [=y])                  
  │         -> USB Gadget Support (USB_GADGET [=y])          
  │           -> USB Gadget precomposed configurations       
  │ (1)         -> USB Webcam Gadget (USB_G_WEBCAM [=n])     
```
ACPI_PLATFORM_PROFILE:
You must satisfy one of a lot of options:
In my case, I use Dell PC
```
  │   - DELL_PC [=n] && X86_PLATFORM_DEVICES [=y] && X86_PLATFORM_DRIVERS_DELL [=n] && ACPI [=y] && DMI [=y] && DELL_SMBIOS [=n]  
```
```
DELL_PC
  │     -> Device Drivers  
  │       -> X86 Platform Specific Device Drivers (X86_PLATFORM_DEVICES [=y])                  
  │ (1)     -> Dell X86 Platform Specific Device Drivers (X86_PLATFORM_DRIVERS_DELL [=n])      
  │           -> Dell PC Extras (DELL_PC [=n])               
  │           -> Dell SMBIOS driver (DELL_SMBIOS [=n])      

```
VIRTIO_VSOCKETS_COMMON and VHOST_VSOCK:
Enable VSOCKETS and VIRTIO_VSOCKETS:
```
  │     -> Networking support (NET [=y])                     
  │       -> Networking options                              
  │ (1)     -> Virtual Socket protocol (VSOCKETS [=n])   
  │           -> virtio transport for Virtual Sockets (VIRTIO_VSOCKETS [=n])
              -> vhost virtio-vsock driver (VHOST_VSOCK [=n])
```
CRYPTO_USER_API:
Choose support of CRYPTO API for userspace:
```
  │     -> Cryptographic API (CRYPTO [=y])               
  │       -> Userspace interface                             
  │ (1)     -> AEAD cipher algorithms (CRYPTO_USER_API_AEAD [=n])                              
  │ (3)     -> Hash algorithms (CRYPTO_USER_API_HASH [=n])  
  │ (4)     -> RNG (random number generator) algorithms (CRYPTO_USER_API_RNG [=n])
  │ (6)     -> Symmetric key cipher algorithms (CRYPTO_USER_API_SKCIPHER [=n])
```
BT_MTK, BT_ATH3K, BT_INTEL, BT_BCM:
1. Enable SERIAL_DEV_BUS:
```
  │     -> Device Drivers  
  │       -> Character devices                               
  │ (1)     -> Serial device bus (SERIAL_DEV_BUS [=n])         
```
2. Choose next options enables BT stuff:
```
  │     -> Networking support (NET [=y])                     
  │ (2)   -> Bluetooth subsystem support (BT [=n])           
  │         -> Bluetooth device drivers                      
  |           <*> HCI USB driver                           
  │ │         [ ]   Enable USB autosuspend for Bluetooth USB devices by default (NEW)        
  │ │         [*]   Enable USB poll_sync for Bluetooth USB devices by default (NEW)          
  │ │         [ ]   Automatically adjust alternate setting for Isoc endpoints (NEW)          
  │ │         [*]   Broadcom protocol support (NEW)        
  │ │         [*]   MediaTek protocol support              
  │ │         [*]   Realtek protocol support (NEW)         
  │ │         < > HCI SDIO driver                          
  │ │         <*> HCI UART driver                         
  │ │         -*-   UART (H4) protocol support             
  │ │         [*]   BCSP protocol support                  
  │ │         [*]   Atheros AR300x serial support         
  │ │         [ ] HCILL protocol support (NEW)            
  │ │         [ ] Three-wire UART (H5) protocol support (NEW)                               
  │ │         [ ] Qualcomm Atheros protocol support (NEW)  
  │ │         [*] Intel AG6XX protocol support            
  │ │         [ ] Marvell protocol support (NEW)          
  │ │         [ ] Amlogic protocol support (NEW)          
  │ │         < > HCI BCM203x USB driver                   
  │ │         < > HCI BCM4377/4378/4387/4388 PCIe driver  
  │ │         < > HCI BPA10x USB driver                    
  │ │         < > HCI BlueFRITZ! USB driver                
  │ │         < > HCI DTL1 (PC Card) driver                
  │ │         < > HCI BT3C (PC Card) driver               
  │ │         < > HCI BlueCard (PC Card) driver (NEW)      
  │ │         <*> HCI VHCI (Virtual HCI device) driver (NEW)                                
  │ │         < > Marvell Bluetooth driver support (NEW)  
  │ │         <*> Atheros firmware download driver    
  │ │         <*> MediaTek HCI UART driver                   
  │ │         < > Virtio Bluetooth driver                 
  │ │         < > NXP protocol support (NEW)               
  │ │         <*> Intel HCI PCIe driver                   
```
TAP:
Two options: MACVTAP and MACVLAN or IPVTAP and IPVLAN. I use Dell PC, which is not iMac, so choose is obvious:
```
  │     -> Device Drivers                                                                                                                                          
  │       -> Network device support (NETDEVICES [=y])                                                                                                              
  │         -> Network core driver support (NET_CORE [=y])                                                                                                         
  │ (1)       -> IP-VLAN support (IPVLAN [=n])                                                                                                                     
  │             -> IP-VLAN based tap driver (IPVTAP [=n])                                                                                                          

```
SENSORS_DELL_SMM:
```
  │     -> Device Drivers                                                                                                                                          
  │       -> Hardware Monitoring support (HWMON [=y])                                                                                                              
  │ (1)     -> Dell laptop SMM BIOS hwmon driver (SENSORS_DELL_SMM [=n])                                                                                             

```
USB_STORAGE_REALTEK:
```
  │     -> Device Drivers                                                                                                                                          
  │       -> USB support (USB_SUPPORT [=y])                                                                                                                        
  │         -> USB Mass Storage support (USB_STORAGE [=y])                                                                                                         
  │ (1)       -> Realtek Card Reader support (USB_STORAGE_REALTEK [=n])                                                                                            
```
ITCO_WDT:
```
  │     -> Device Drivers                                                                                                                                          
  │       -> Watchdog Timer Support (WATCHDOG [=y])                                                                                                                
  │ (1)     -> Intel TCO Timer/Watchdog (ITCO_WDT [=n])                                                                                                           
```
SERIO_RAW:
```
  │     -> Device Drivers                                                                                                                                            
  │       -> Input device support                                                                                                                                  
  │         -> Hardware I/O ports                                                                                                                                  
  │ (1)       -> Raw access to serio ports (SERIO_RAW [=n])                                                                                                        
```
VHOST:
```
  │     -> Device Drivers                                                                                                                                          
  │ (2)   -> VHOST drivers (VHOST_MENU [=n])                                                                                                                        
```
SND_HDA_CODEC_SIGMATEL and other sound stuff:
```
  │     -> Device Drivers                                                                                                                                          
  │       -> Sound card support (SOUND [=y])                                                                                                                       
  │         -> Advanced Linux Sound Architecture (SND [=y])                                                                                                        
  │           -> HD-Audio                                                                                                                                         
  │                <*> HD Audio PCI                                                                                                
  │                [*] Build hwdep interface for HD-audio driver                                                                    
  │                [ ] Allow dynamic codec reconfiguration                                                                          
  │                [ ] Support digital beep via input layer                                                                         
  │                [ ] Support initialization patch loading for HD-audio                                                            
  │                < > Build Realtek HD-audio codec support                                                                         
  │                <*> Build Analog Devices HD-audio codec support                                                                  
  │                <*> Build IDT/Sigmatel HD-audio codec support                                                                    
  │                < > Build VIA HD-audio codec support                                                                             
  │                <*> Build HDMI/DisplayPort HD-audio codec support                                                                
  │                < > Build Cirrus Logic codec support                                                                             
  │                < > Build Cirrus Logic HDA bridge support                                                                        
  │                < > Build Conexant HD-audio codec support                                                                        
  │                < > Build Senarytech HD-audio codec support                                                                      
  │                < > Build Creative CA0110-IBG codec support                                                                      
  │                < > Build Creative CA0132 codec support                                                                          
  │                < > Build C-Media HD-audio codec support                                                                         
  │                < > Build Silicon Labs 3054 HD-modem codec support                                                               
  │                -*- Enable generic HD-audio codec parser                                                                         
  │                (0) Default time-out for HD-audio power-save mode                                                               
  │                [ ] Enable Silent Stream always for HDMI                                                                        
  │                [ ] Use the device identifier field for controls                                                                   

```
JOYDEV:
```
  │     -> Device Drivers                                                                                                                                          
  │       -> Input device support                                                                                                                                  
  │         -> Generic input layer (needed for keyboard, mouse, ...) (INPUT [=y])                                                                                  
  │ (1)       -> Joystick interface (INPUT_JOYDEV [=n])                                                                                                            
```
RAS_CEC:
1. Enable MEMORY_FAILURE tracking subsystem:
```
  │     -> Memory Management options                                                                                                                               
  │ (1)   -> Enable recovery from hardware memory errors (MEMORY_FAILURE [=n])                                                                                     
```
2. Enable RAS_CEC:
```
  │     -> Device Drivers                                                                                                                                          
  │       -> Reliability, Availability and Serviceability (RAS) features (RAS [=y])                                                                                
  │ (1)     -> Correctable Errors Collector (RAS_CEC [=n])                                                                                                         
```
INPUT_PCSPKR:
```
  │     -> Device Drivers                                                                                                                                          
  │       -> Input device support                                                                                                                                  
  │         -> Generic input layer (needed for keyboard, mouse, ...) (INPUT [=y])                                                                                  
  │           -> Miscellaneous devices (INPUT_MISC [=y])                                                                                                           
  │ (1)         -> PC Speaker support (INPUT_PCSPKR [=n])                                                                                                          
```
I2C_CHARDEV and I2C_MUX:
```
  │     -> Device Drivers                                                                                                                                          
  │       -> I2C support                                                                                                                                          
  │         -> I2C support                                                                                                                              
  │ (1)       -> I2C device interface                                                                                                           
  │ (1)       -> I2C bus multiplexing support                                                                                                           
```
UHID:
```
  │     -> Device Drivers                                                                                                                                          
  │       -> HID bus support (HID_SUPPORT [=y])                                                                                                                    
  │         -> HID bus core support (HID [=y])                                                                                                                     
  │ (1)       -> User-space I/O driver support for HID subsystem (UHID [=n])                                                                                       
```
TUN:
```
  │     -> Device Drivers                                                                                                                                          
  │       -> Network device support (NETDEVICES [=y])                                                                                                              
  │         -> Network core driver support (NET_CORE [=y])                                                                                                         
  │ (1)       -> Universal TUN/TAP device driver support (TUN [=n])                                                                                               

```
CRYPTO_POLYVAL_CLMUL_NI:
```
  │     -> Cryptographic API (CRYPTO [=y])                                                                                                                         
  │       -> Accelerated Cryptographic Algorithms for CPU (x86)                                                                                                   
  │ (1)     -> Hash functions: POLYVAL (CLMUL-NI) (CRYPTO_POLYVAL_CLMUL_NI [=n])                                                                                   
```
CRYPTO_SHA512_SSSE3, CRYPTO_SHA1_SSSE3:
Tip: Implement all!
```
  │     -> Cryptographic API (CRYPTO [=y])                                                                                                                         
  │       -> Accelerated Cryptographic Algorithms for CPU (x86)                                                                                                    
  │ (1)     -> Hash functions: SHA-384 and SHA-512 (SSSE3/AVX/AVX2) (CRYPTO_SHA512_SSSE3 [=n]) 
            <*> Hash functions: SHA-1 (SSSE3/AVX/AVX2/SHA-NI)
            <*> Hash functions: GHASH (CLMUL-NI)
            <*> Ciphers: AES, modes: ECB, CBC, CTS, CTR, XCTR, XTS, GCM (AES-NI/VAES)
            
```
ACPI_TINY_POWER_BUTTON:
```
  │     -> Power management and ACPI options                                                                                                                         
  │ (1)   -> ACPI (Advanced Configuration and Power Interface) Support (ACPI [=y])                                                                                 
  │         -> Tiny Power Button Driver (ACPI_TINY_POWER_BUTTON [=n])                                                                                              
```
INTEL_MEI_HDCP:
```
  │     -> Device Drivers                                                                                                                                          
  │       -> Misc devices                                                                                                                                          
  │         -> Intel Management Engine Interface (INTEL_MEI [=y])                                                                                                  
  │ (1)       -> Intel HDCP2.2 services of ME Interface (INTEL_MEI_HDCP [=n])                                                                                        

```
INTEL_POWERCLAMP:
```
  │     -> Device Drivers                                                                                                                                          
  │       -> Thermal drivers (THERMAL [=y])                                                                                                                        
  │         -> Intel thermal drivers                                                                                                                               
  │ (1)       -> Intel PowerClamp idle injection driver (INTEL_POWERCLAMP [=n])                                                                                    

```
SENSORS_CORETEMP:
```
  │     -> Device Drivers                                                                                                                                          
  │       -> Hardware Monitoring support (HWMON [=y])                                                                                                              
  │ (1)     -> Intel Core/Core2/Atom temperature sensor (SENSORS_CORETEMP [=n])                                                                                    
```
INPUT_UINPUT:
```
  │     -> Device Drivers                                                                                                                                         
  │       -> Input device support                                                                                                                                  
  │         -> Generic input layer (needed for keyboard, mouse, ...) (INPUT [=y])                                                                                  
  │           -> Miscellaneous devices (INPUT_MISC [=y])                                                                                                           
  │ (1)         -> User level driver support (INPUT_UINPUT [=n])                                                                                                   
```
QRTR:
```
  │     -> Networking support (NET [=y])                                                                                                                           
  │       -> Networking options                                                                                                                                    
  │ (1)     -> Qualcomm IPC Router support (QRTR [=n])                                                                                                            
```
USERIO:
```
  │     -> Device Drivers                                                                                                                                          
  │       -> Input device support                                                                                                                                 
  │         -> Hardware I/O ports                                                                                                                                  
  │ (1)       -> User space serio port driver support (USERIO [=n])                                                                                               
```
VFIO:
```
  │     -> Device Drivers                                                                                                                                          
  │ (1)   -> VFIO Non-Privileged userspace driver framework (VFIO [=n])                                                                                            
```
BT_RFCOMM and BT_BNEP:
```
  │     -> Networking support (NET [=y])                                                                                                                           
  │       -> Bluetooth subsystem support (BT [=y])                                                                                                                
  │         -> Bluetooth Classic (BR/EDR) features (BT_BREDR [=y])                                                                                                 
  │ (1)       -> RFCOMM protocol support (BT_RFCOMM [=n])                                                                                                          
```
EEPROM_AT24:
```
  │     -> Device Drivers                                                                                                                                          
  │       -> Misc devices                                                                                                                                          
  │         -> EEPROM support                                                                                                                                      
  │ (1)       -> I2C EEPROMs / RAMs / ROMs from most vendors (EEPROM_AT24 [=n])                                                                                    
```
RC_CORE:
```
  │     -> Device Drivers                                                                                                                                          
  │ (1)   -> Remote Controller support (RC_CORE [=n])                                                                                                              
```
INTEL_MEI_PXP:
```
  │     -> Device Drivers                                                                                                                                          
  │       -> Misc devices                                                                                                                                          
  │         -> Intel Management Engine Interface (INTEL_MEI [=y])                                                                                                  
  │ (1)       -> Intel PXP services of ME Interface (INTEL_MEI_PXP [=n])                                                                                          
```
USB_UAS:
```
  │     -> Device Drivers                                                                                                                                          
  │       -> USB support (USB_SUPPORT [=y])                                                                                                                        
  │         -> USB Mass Storage support (USB_STORAGE [=y])                                                                                                         
  │ (1)       -> USB Attached SCSI (USB_UAS [=n])                                                                                                                  
```
IOMMUFD:
```
  │     -> Device Drivers                                                                                                                                          
  │       -> IOMMU Hardware Support (IOMMU_SUPPORT [=y])                                                                                                           
  │ (1)     -> IOMMU Userspace API (IOMMUFD [=n])                                                                                                                 
```

```
module ntfs3 did not have configs CONFIG_NTFS3_FS
module btrfs did not have configs CONFIG_BTRFS_FS
module cuse did not have configs CONFIG_CUSE
module vfio_iommu_type1 did not have configs CONFIG_VFIO_IOMMU_TYPE1
module drm_client_lib did not have configs CONFIG_DRM_CLIENT_LIB
module fuse did not have configs CONFIG_FUSE_FS
```
```
crc32c_cryptoapi config not found!!
intel_oc_wdt config not found!!
zfs config not found!!
spl config not found!!
WARNING: ATH9K_HW is required, but nothing in the
  current config selects it.
WARNING: BT_RTL is required, but nothing in the
  current config selects it.
WARNING: ACPI_PLATFORM_PROFILE is required, but nothing in the
  current config selects it.
WARNING: ATH_COMMON is required, but nothing in the
  current config selects it.
WARNING: DRM_TTM_HELPER is required, but nothing in the
  current config selects it.
WARNING: DRM_SCHED is required, but nothing in the
  current config selects it.
WARNING: SLHC is required, but nothing in the
  current config selects it.
WARNING: VIRTIO_VSOCKETS_COMMON is required, but nothing in the
  current config selects it.
WARNING: KVM_XFER_TO_GUEST_WORK is required, but nothing in the
  current config selects it.
WARNING: VHOST is required, but nothing in the
  current config selects it.
WARNING: ATH9K_COMMON is required, but nothing in the
  current config selects it.
WARNING: DRM_EXEC is required, but nothing in the
  current config selects it.
WARNING: BT_BCM is required, but nothing in the
  current config selects it.
WARNING: TAP is required, but nothing in the
  current config selects it.
WARNING: INTEL_RAPL_CORE is required, but nothing in the
  current config selects it.
WARNING: RAID6_PQ is required, but nothing in the
  current config selects it.
WARNING: BT_MTK is required, but nothing in the
  current config selects it.
WARNING: VIDEOBUF2_VMALLOC is required, but nothing in the
  current config selects it.
WARNING: IRQ_BYPASS_MANAGER is required, but nothing in the
  current config selects it.
WARNING: UVC_COMMON is required, but nothing in the
  current config selects it.
WARNING: XOR_BLOCKS is required, but nothing in the
  current config selects it.
WARNING: CRYPTO_USER_API is required, but nothing in the
  current config selects it.
WARNING: BT_INTEL is required, but nothing in the
  current config selects it.
WARNING: VIDEOBUF2_MEMOPS is required, but nothing in the
  current config selects it.
WARNING: DRM_GPUVM is required, but nothing in the
  current config selects it.
WARNING: VIDEOBUF2_V4L2 is required, but nothing in the
  current config selects it.
WARNING: VIDEOBUF2_CORE is required, but nothing in the
  current config selects it.
WARNING: VHOST_IOTLB is required, but nothing in the
  current config selects it.
module vfio did not have configs CONFIG_VFIO
module serio_raw did not have configs CONFIG_SERIO_RAW
module snd_hda_codec_hdmi did not have configs CONFIG_SND_HDA_CODEC_HDMI
module bnep did not have configs CONFIG_BT_BNEP
module ntfs3 did not have configs CONFIG_NTFS3_FS
module i2c_mux did not have configs CONFIG_I2C_MUX
module xor did not have configs CONFIG_XOR_BLOCKS
module videobuf2_memops did not have configs CONFIG_VIDEOBUF2_MEMOPS
module vfio_iommu_type1 did not have configs CONFIG_VFIO_IOMMU_TYPE1
module vsock did not have configs CONFIG_VSOCKETS
module uas did not have configs CONFIG_USB_UAS
module joydev did not have configs CONFIG_INPUT_JOYDEV
module qrtr did not have configs CONFIG_QRTR
module ath3k did not have configs CONFIG_BT_ATH3K
module ghash_clmulni_intel did not have configs CONFIG_CRYPTO_GHASH_CLMUL_NI_INTEL
module intel_pmc_bxt did not have configs CONFIG_MFD_INTEL_PMC_BXT
module btbcm did not have configs CONFIG_BT_BCM
module af_alg did not have configs CONFIG_CRYPTO_USER_API
module i2c_dev did not have configs CONFIG_I2C_CHARDEV
module tun did not have configs CONFIG_TUN
module drm_gpuvm did not have configs CONFIG_DRM_GPUVM
module nouveau did not have configs CONFIG_DRM_NOUVEAU
module videobuf2_common did not have configs CONFIG_VIDEOBUF2_CORE
module gpu_sched did not have configs CONFIG_DRM_SCHED
module ums_realtek did not have configs CONFIG_USB_STORAGE_REALTEK
module cuse did not have configs CONFIG_CUSE
module iommufd did not have configs CONFIG_IOMMUFD
module vhost_vsock did not have configs CONFIG_VHOST_VSOCK
module mei_pxp did not have configs CONFIG_INTEL_MEI_PXP
module iTCO_vendor_support did not have configs CONFIG_ITCO_WDT
module irqbypass did not have configs CONFIG_IRQ_BYPASS_MANAGER
module polyval_clmulni did not have configs CONFIG_CRYPTO_POLYVAL_CLMUL_NI
module drm_ttm_helper did not have configs CONFIG_DRM_TTM_HELPER
module uinput did not have configs CONFIG_INPUT_UINPUT
module userio did not have configs CONFIG_USERIO
module dell_smbios did not have configs CONFIG_DELL_SMBIOS
module platform_profile did not have configs CONFIG_ACPI_PLATFORM_PROFILE
module rc_core did not have configs CONFIG_RC_CORE
module dcdbas did not have configs CONFIG_DCDBAS
module kvm_intel did not have configs CONFIG_KVM_INTEL
module ath did not have configs CONFIG_ATH_COMMON
module vmw_vsock_virtio_transport_common did not have configs CONFIG_VIRTIO_VSOCKETS_COMMON
module vhost_iotlb did not have configs CONFIG_VHOST_IOTLB
module intel_rapl_msr did not have configs CONFIG_INTEL_RAPL
module ecdh_generic did not have configs CONFIG_CRYPTO_ECDH
module lpc_ich did not have configs CONFIG_LPC_ICH
module coretemp did not have configs CONFIG_SENSORS_CORETEMP
module videodev did not have configs CONFIG_VIDEO_DEV
module btintel did not have configs CONFIG_BT_INTEL CONFIG_BT_INTEL_PCIE
module ppp_generic did not have configs CONFIG_PPP
module algif_hash did not have configs CONFIG_CRYPTO_USER_API_HASH
module dell_wmi did not have configs CONFIG_DELL_WMI
module sha1_ssse3 did not have configs CONFIG_CRYPTO_SHA1_SSSE3
module btusb did not have configs CONFIG_BT_HCIBTUSB
module videobuf2_vmalloc did not have configs CONFIG_VIDEOBUF2_VMALLOC
module dell_wmi_descriptor did not have configs CONFIG_DELL_WMI_DESCRIPTOR
module intel_powerclamp did not have configs CONFIG_INTEL_POWERCLAMP
module cec did not have configs CONFIG_CEC_CORE CONFIG_RAS_CEC
module slhc did not have configs CONFIG_SLHC
module drm_exec did not have configs CONFIG_DRM_EXEC
module mei_hdcp did not have configs CONFIG_INTEL_MEI_HDCP
module drm_client_lib did not have configs CONFIG_DRM_CLIENT_LIB
module videobuf2_v4l2 did not have configs CONFIG_VIDEOBUF2_V4L2
module btrtl did not have configs CONFIG_BT_RTL
module fuse did not have configs CONFIG_FUSE_FS
module btrfs did not have configs CONFIG_BTRFS_FS
module tap did not have configs CONFIG_TAP
module btmtk did not have configs CONFIG_BT_MTK
module rfcomm did not have configs CONFIG_BT_RFCOMM
module uvcvideo did not have configs CONFIG_USB_VIDEO_CLASS
module ath9k did not have configs CONFIG_ATH9K
module algif_skcipher did not have configs CONFIG_CRYPTO_USER_API_SKCIPHER
module at24 did not have configs CONFIG_EEPROM_AT24
module snd_hda_codec_generic did not have configs CONFIG_SND_HDA_GENERIC
module snd_hda_codec_idt did not have configs CONFIG_SND_HDA_CODEC_SIGMATEL
module sha512_ssse3 did not have configs CONFIG_CRYPTO_SHA512_SSSE3
module hci_vhci did not have configs CONFIG_BT_HCIVHCI
module tiny_power_button did not have configs CONFIG_ACPI_TINY_POWER_BUTTON
module iTCO_wdt did not have configs CONFIG_ITCO_WDT
module mxm_wmi did not have configs CONFIG_MXM_WMI
module uvc did not have configs CONFIG_UVC_COMMON
module ath9k_hw did not have configs CONFIG_ATH9K_HW
module pcspkr did not have configs CONFIG_INPUT_PCSPKR
module aesni_intel did not have configs CONFIG_CRYPTO_AES_NI_INTEL
module raid6_pq did not have configs CONFIG_RAID6_PQ
module bluetooth did not have configs CONFIG_BT
module vhost_net did not have configs CONFIG_VHOST_NET
module uhid did not have configs CONFIG_UHID
module mc did not have configs CONFIG_MEDIA_SUPPORT
module dell_smm_hwmon did not have configs CONFIG_SENSORS_DELL_SMM
module ath9k_common did not have configs CONFIG_ATH9K_COMMON
module intel_rapl_common did not have configs CONFIG_INTEL_RAPL_CORE
module dell_laptop did not have configs CONFIG_DELL_LAPTOP
module vhost did not have configs CONFIG_VHOST
```
