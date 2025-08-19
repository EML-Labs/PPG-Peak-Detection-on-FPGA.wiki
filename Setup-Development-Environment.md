# VHDL Development Setup on macOS

This guide will help you set up a VHDL development environment on macOS using **GHDL** as the compiler/simulator and **GTKWave** as the waveform visualizer.  

---

## 1. Install Homebrew (if not already installed)

Homebrew is the package manager we’ll use to install tools.  
Open a terminal and run:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
After installation, make sure Homebrew is in your PATH:

```bash
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

## 2. Install GHDL (VHDL Compiler & Simulator)

GHDL is an open-source VHDL compiler and simulator. Install it with:

```bash
brew install --cask ghdl
```

Verify installation:

```bash
ghdl --version
```

## 3. Install GTKWave (Waveform Visualizer)

GTKWave is not distributed via Homebrew for macOS.
Instead, build it from source following the [official instructions](https://gtkwave.github.io/gtkwave/install/mac.html)

### Step 3.1 – Install Required Dependencies

```bash
brew install desktop-file-utils shared-mime-info gobject-introspection gtk-mac-integration meson ninja pkg-config gtk+3 gtk4
```

### Step 3.2 – Clone GTKWave Repository

```bash
git clone https://github.com/gtkwave/gtkwave.git
cd gtkwave
```

### Step 3.3 – Configure the Build

```bash
meson setup build --prefix=/opt
```

### Step 3.4 – Build and Install

```bash
meson compile -C build
meson install -C build
```

Add /opt/bin to your PATH so gtkwave is accessible

```bash
echo 'export PATH="/opt/bin:$PATH"' >> ~/.zprofile
source ~/.zprofile
```

Verify installation

```bash
gtkwave --version
```
