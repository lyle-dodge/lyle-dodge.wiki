Ubuntu 26.10
ROCM 10

With 64 GB of total system RAM, you should allocate 56 GB to the Radeon 780M's shared GTT memory pool, leaving 8 GB reserved for Ubuntu and background system processes so your machine doesn't swap or freeze during heavy inference.

```bash
sudo apt install pipx
pipx ensurepath
pipx install amd-debug-tools
amd-ttm --set 56
sudo reboot
```

https://rocm.docs.amd.com/en/docs-10.0.0/install/rocm-runfile-installer.html

# Add your user to the required GPU hardware access groups
sudo usermod -aG render,video $USER
