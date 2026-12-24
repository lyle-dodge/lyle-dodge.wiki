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



3. What Models Fit Comfortably in 56 GB

With 56 GB of unified memory and DDR5 bandwidth, your sweet spot is 4-bit quantized (Q4_K_M) GGUF models via llama.cpp or Ollama:
• 30B–32B Models (e.g., Qwen2.5-Coder-32B, Gemma-3-27B): Uses ~18–22 GB of memory, leaving massive room for 32k+ context windows and responsive token generation.
• 70B Models (e.g., Llama-3.3-70B Q4_K_M): Uses ~42–45 GB of memory. It will load and run completely off the 780M without spilling to disk, though expect slower generation speeds (~3–6 tokens/sec) due to system RAM bandwidth limits.
If you let me know which inference engine or AI tool you plan to run (e.g., llama.cpp, Ollama, vLLM, or ComfyUI), I can share the exact compile flags or environment variables needed to target gfx1103.
