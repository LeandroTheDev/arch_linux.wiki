Using the iGPU (Intel/AMD) with NVIDIA external graphics GPU

- [Download nvidia proprietary drivers](https://github.com/LeandroTheDev/arch_linux/wiki/NVIDIA-Driver-Installation)
### Installing prime to execute the program/game with nvdia gpu
- sudo pacman -S nvidia-prime

### Running
- for every program or game run with: ``prime-run``

### Steam example with mangohud and gamemoderun
- prime-run gamemoderun mangohud %command%