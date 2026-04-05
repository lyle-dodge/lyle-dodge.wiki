*Configure Nested Virtualization in Hyper-V (for a specific vm) [source](https://docs.microsoft.com/en-us/virtualization/hyper-v-on-windows/user-guide/nested-virtualization)*

```powershell
Set-VMProcessor -VMName <VMName> -ExposeVirtualizationExtensions $true
```

*Split a >4GB iso wim file [source](https://www.neowin.net/forum/topic/1242296-windows-server-2012-r2-dc-edition-uefi-install-nightmare/?do=findComment&comment=596707506)*

```cmd
dism /split-image /imagefile:sources\install.wim /swmfile:sources\install.swm /filesize:4095 /checkintegrity
```

*Bypass Windows 11 Requirements for Hyper-V lab setup*

```
regedit (SHIFT+F10)
HKEY_LOCAL_MACHINE\SYSTEM\Setup -> New Key "LabConfig"
New DWORD (32) with value set to 1 -> BypassTPMCheck, BypassRAMCheck, BypassSecureBootCheck
```

*Updating Ubuntu in one line*

```bash
sudo apt update -y && sudo apt upgrade -y && sudo apt dist-upgrade -y && sudo apt autoremove -y && sudo apt auto-clean -y
```
