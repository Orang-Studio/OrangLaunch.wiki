# OrangLauncher Build Tutorial

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Build from Source](#build-from-source)
3. [Build](#build)
6. [Troubleshooting](#troubleshooting)

## Prerequisites

### Required Software

- Python 3.13+
- Git
- pip (Python package manager)
- for nuitka: gcc, upx if want smaller
- Build tools for your OS

### OS-Specific Setup

**Linux (Debian/Ubuntu) (We don't have ubuntu ver yet)**:
```bash
sudo apt-get update
sudo apt-get install python3-dev python3-pip python3-venv build-essential
```

**Linux (Arch/Manjaro)**:
```bash
sudo pacman -S python python-pip base-devel
```

**Windows**:
1. Install Visual studio 
2. Open project
3. Select on top the architecture like x86
3. Press build

## Build from Source (LINUX ONLY!)
For windows just use visual studio

### 1. Clone Repository

```bash
git clone https://github.com/Orang-Studio/OrangLaunch.git
cd OrangLaunch
```

### 2. Create Virtual Environment

```bash
# Create venv
python -m venv .venv

# Activate (Linux)
source .venv/bin/activate

# Activate (Windows)
.venv\Scripts\activate
```

### 3. Install Dependencies

```bash
# Install from requirements
pip install -r packages.txt

### 4. Run Launcher

```bash
python launcher.py
```

### 4. Build

```bash
# Install build tools
pip install nuitka

# Create distribution

nuitka --follow-imports launcher.py \
    --standalone \
    --include-data-files="oranglauncher/*=oranglauncher/" \
    --disable-console \
    --enable-plugin=tk-inter \
    --output-filename=oranglauncher

# It should build C version of this
```

### Building with PyInstaller

Alternative executable builder.

```bash
# Install PyInstaller
pip install pyinstaller

# Create spec file
pyi-makespec launcher.py \
    --name=oranglauncher \
    --standalone \
    --add-data "oranglauncher;oranglauncher" \
    --contents-directory internal \
    --enable-plugin=tk-inter \
    --onefile

# Build executable
pyinstaller launcher.spec
```

## Troubleshooting

### Module Not Found Errors

```bash
# Ensure all dependencies installed
pip install -r packages.txt

# Verify pygame SDL2 backend
python -c "import pygame; pygame.init(); print(pygame.mixer.get_init())"

# Install missing system libraries (Linux)
sudo pacman -Syu libsdl2-2.0 libsdl2-mixer-2.0
```

### Missing Resources

```bash
# Verify
ls oranglauncher/images/
ls oranglauncher/images/icons/
ls oranglauncher/locales/
```
---