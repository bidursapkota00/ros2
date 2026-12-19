# ROS 2 Guide

![Bidur Sapkota](https://www.bidursapkota.com.np/images/gravatar.webp "Bidur Sapkota - Developer")&nbsp;[Bidur Sapkota](https://www.bidursapkota.com.np/)

![ROS 2 Guide by Bidur Sapkota](images/ros-1200.webp "ROS 2 Guide - Blog by Bidur Sapkota")

## Table of Contents

1. [What & Why ROS 2](#what--why-ros-2)
2. [Choosing a ROS 2 Distribution & OS](#choosing-a-ros-2-distribution--os)
3. [Ubuntu 24.04 Setup (Native or VirtualBox VM)](#ubuntu-2404-setup-native-or-virtualbox-vm)
4. [Development Tools & IDE Setup](#development-tools--ide-setup)
5. [Install ROS 2 Jazzy on Ubuntu 24.04](#install-ros-2-jazzy-on-ubuntu-2404)
6. [Environment Setup](#environment-setup)
7. [Demo Verification](#demo-verification)

---

## What & Why ROS 2

**ROS 2 (Robot Operating System 2)** is an open-source robotics middleware and framework—the successor to ROS 1—designed to build modular, scalable, and reusable robot software.

### Core Capabilities

| Concept                      | Description                                                                                                               |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **Modularity (Nodes)**       | Split robot software into independent subprograms called **nodes** (e.g., camera, hardware driver, joystick, navigation). |
| **Communication Tools**      | Standard pub/sub topics, request/response services, actions, and parameters connect nodes seamlessly.                     |
| **Don't Reinvent the Wheel** | Plug-and-play libraries for kinematics, path planning, SLAM, and visualization save months of development time.           |
| **Language Agnostic**        | Write performance-critical nodes in **C++** and high-level logic in **Python** within the same application.               |
| **Open-Source Ecosystem**    | Active community, standardized tooling, and hardware drivers reusable across different robot platforms.                   |

### When to Use ROS 2

```text
Simple microcontroller task (e.g., servo door on motion trigger)
  └── Single script / Arduino firmware is enough

Multi-component robot (e.g., mobile robot with GPS, camera, lidar, motor drivers, navigation)
  └── Use ROS 2 to decouple subsystems and standardize inter-process communication
```

### Node Communication Overview

```text
┌──────────────┐       Topics / Services       ┌──────────────────────┐
│  Camera Node │ ────────────────────────────▶ │   Navigation Node    │
└──────────────┘                               └──────────────────────┘
                                                          │
┌──────────────┐                                          ▼
│ Joystick Node│ ────────────────────────────▶ ┌──────────────────────┐
└──────────────┘                               │ Hardware Driver Node │
                                               └──────────────────────┘
```

---

## Choosing a ROS 2 Distribution & OS

ROS 2 releases follow an **alphabetical naming scheme** with a new distribution released every year around **May 23**. Releases alternate between **LTS** (Long-Term Support, 5 years) and **Non-LTS** (1.5 years).

### Recent ROS 2 Distributions

| Distribution                    | Release Date | EOL Date | Support Type        | Target Ubuntu    |
| ------------------------------- | ------------ | -------- | ------------------- | ---------------- |
| **Humble Hawksbill** (`humble`) | May 23, 2022 | May 2027 | LTS (5 years)       | Ubuntu 22.04     |
| **Iron Irwini** (`iron`)        | May 23, 2023 | Dec 2024 | Non-LTS (1.5 years) | Ubuntu 22.04     |
| **Jazzy Jalisco** (`jazzy`)     | May 23, 2024 | May 2029 | **LTS (5 years)**   | **Ubuntu 24.04** |
| **Kilted Kaiju** (`kilted`)     | May 23, 2025 | Nov 2026 | Non-LTS (1.5 years) | Ubuntu 24.04     |
| **Lyrical Luth** (`lyrical`)    | May 22, 2026 | May 2031 | LTS (5 years)       | Ubuntu 26.04     |

> [!TIP]
> Stick to an **LTS distribution** (such as **ROS 2 Jazzy**) that has been out for at least a few months so core packages, community drivers, and tutorials are stable and widely available.

### Supported Operating Systems

| OS                   | Tier / Recommendation                                                                            |
| -------------------- | ------------------------------------------------------------------------------------------------ |
| **Ubuntu 24.04 LTS** | **Tier 1 (Recommended)** — Native `.deb` packages, full tool compatibility, fewest setup issues. |
| **Windows**          | Tier 1/2 depending on release — More setup friction with build tools and paths.                  |
| **macOS**            | Tier 3 — Not recommended for production or beginner workflows.                                   |

---

## Ubuntu 24.04 Setup (Native or VirtualBox VM)

You have two options for running **Ubuntu 24.04 LTS**:

1. **Dual Boot (Recommended):** Best performance, direct hardware/USB/GPU access for real robots.
2. **VirtualBox VM:** Ideal for learning ROS 2 basics if you cannot modify your host partitions (e.g., a work machine).

> [!NOTE]
> If you already have **Ubuntu 24.04 LTS** installed natively or via dual boot, skip ahead to [Development Tools & IDE Setup](#development-tools--ide-setup).

### 1. Download Ubuntu 24.04 ISO & VirtualBox

- **Ubuntu 24.04 Desktop ISO** (~6 GB): Download from [releases.ubuntu.com](https://releases.ubuntu.com/24.04/) (Desktop image).
- **VirtualBox**: Download the installer for your host OS from [virtualbox.org](https://www.virtualbox.org/).

### 2. Create & Configure the Virtual Machine

Create a new VM in VirtualBox with the following recommended settings:

| Setting                   | Recommended Value                                   | Notes                                       |
| ------------------------- | --------------------------------------------------- | ------------------------------------------- |
| **Name / OS**             | `Ubuntu 24.04 ROS2` (Linux / Ubuntu 64-bit)         | Select the downloaded `.iso` image          |
| **Unattended Install**    | **Check "Skip Unattended Installation"**            | Avoids installer issues; configure manually |
| **RAM**                   | `6–8 GB` (if 16 GB host) / `4 GB` (if 8 GB host)    | Adjustable later in VM settings             |
| **CPU**                   | Half of host cores (e.g., `4` on an 8-core host)    | Keep within VirtualBox's green slider range |
| **Virtual Hard Disk**     | `30–40 GB` (dynamically allocated)                  | Only consumes space as files are added      |
| **System → Acceleration** | Disable **Nested Paging**                           | Helps avoid VM stability issues             |
| **Display**               | Video Memory: `128 MB`, uncheck **3D Acceleration** | Prevents GUI glitches inside Ubuntu VM      |

### 3. Install Ubuntu Inside the VM

1. Start the VM and select **Try or Install Ubuntu** from the boot menu.
2. Choose your language (**English**), keyboard layout, and **Wired connection** (shares your host internet).
3. If prompted to update the installer, update it and relaunch **Install Ubuntu** from the desktop.
4. Select **Interactive installation** → **Default selection** (essentials + web browser).
5. Check **Install third-party software for graphics and Wi-Fi hardware** (recommended for display/GPU compatibility).
6. Choose **Erase disk and install Ubuntu** (this only formats the virtual disk, not your host drive).
7. Create a simple username (e.g., `ed`), hostname (e.g., `ed-vm`), and password, then click **Install**.
8. When installation finishes, click **Restart Now**, press `Enter` at the _"Please remove the installation medium"_ prompt, and log in.

### 4. Update Ubuntu & Install VirtualBox Guest Additions

Open a terminal inside Ubuntu and update all system packages first:

```bash
sudo apt update && sudo apt upgrade -y
```

Install the build dependencies required for VirtualBox Guest Additions (enables automatic window resizing and bidirectional clipboard):

```bash
sudo apt install -y build-essential gcc make perl dkms
```

Then mount and run the Guest Additions installer:

1. In the VirtualBox top menu, click **Devices → Insert Guest Additions CD image...**
2. Open the mounted CD folder, right-click inside it, and choose **Open in Terminal**.
3. Verify the files and run the installer:

```bash
ls
sudo ./VBoxLinuxAdditions.run
```

4. Shut down the VM cleanly (`sudo poweroff` or via the desktop power menu), start it again from VirtualBox Manager, and eject the virtual CD icon from the desktop/dock.
5. Enable copy/paste via **Devices → Shared Clipboard → Bidirectional**.

---

## Development Tools & IDE Setup

### 1. Terminator (Split-Pane Terminal)

ROS 2 workflows frequently require running multiple nodes and inspection commands side by side. **Terminator** lets you split a single window into multiple terminals:

```bash
sudo apt install -y terminator
```

| Shortcut           | Action                         |
| ------------------ | ------------------------------ |
| `Ctrl + Shift + O` | Split terminal horizontally    |
| `Ctrl + Shift + E` | Split terminal vertically      |
| `Ctrl + Shift + X` | Toggle zoom on active terminal |
| `Ctrl + Shift + W` | Close active terminal pane     |

### 2. Visual Studio Code & Extensions

Install **VS Code** via Snap:

```bash
sudo snap install code --classic
```

Launch VS Code (`code` from terminal or via Applications) and install these extensions from the Extensions panel (`Ctrl + Shift + X`):

| Extension | Publisher | Purpose                                                      |
| --------- | --------- | ------------------------------------------------------------ |
| **ROS**   | Microsoft | ROS 1 / ROS 2 support (also pulls in Python & C/C++ support) |
| **CMake** | `twxs`    | Syntax highlighting for `CMakeLists.txt` files               |

### 3. Lightweight Text Editor

For quick config edits (such as `~/.bashrc`), use **gedit**, **nano**, or **vim**:

```bash
sudo apt install -y gedit
```

---

## Install ROS 2 Jazzy on Ubuntu 24.04

Follow the official [ROS 2 Jazzy Ubuntu (deb packages)](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html) installation steps.

### 1. Set Locale (UTF-8)

Verify that your system locale supports `UTF-8`:

```bash
locale  # check for UTF-8

sudo apt update && sudo apt install -y locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8

locale  # verify settings
```

### 2. Enable Required Repositories

Enable the Ubuntu `universe` repository and configure the official ROS 2 apt repository using `ros2-apt-source`:

```bash
sudo apt install -y software-properties-common
sudo add-apt-repository universe
```

Install `curl` and configure the `ros2-apt-source` package:

```bash
sudo apt update && sudo apt install -y curl
export ROS_APT_SOURCE_VERSION=$(curl -fsSL -o /dev/null -w '%{url_effective}' https://github.com/ros-infrastructure/ros-apt-source/releases/latest | awk -F/ '{print $NF}')
curl -L -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo ${UBUNTU_CODENAME:-${VERSION_CODENAME}})_all.deb"
sudo dpkg -i /tmp/ros2-apt-source.deb
```

### 3. Update & Upgrade Packages

Refresh your apt index and upgrade existing packages before installing ROS 2:

```bash
sudo apt update
sudo apt upgrade -y
```

Verify that `packages.ros.org/ros2` appears in the `apt update` output, confirming the ROS 2 source is active.

### 4. Install ROS 2 Packages & Dev Tools

Choose the installation variant suited for your machine:

| Package              | Contents                                                      | Best For                                               |
| -------------------- | ------------------------------------------------------------- | ------------------------------------------------------ |
| `ros-jazzy-desktop`  | ROS 2 core, RViz, GUI tools, demos, and tutorials             | **Development workstations & learning (Recommended)**  |
| `ros-jazzy-ros-base` | Communication libraries, message packages, CLI tools (no GUI) | Headless robots / embedded boards (e.g., Raspberry Pi) |

Install **Desktop** (recommended) along with **ROS development tools** (`colcon`, `rosdep`, compilers, etc.):

```bash
sudo apt install -y ros-jazzy-desktop
sudo apt install -y ros-dev-tools
```

> [!NOTE]
> `ros-jazzy-desktop` installs 600+ packages and typically takes 5–10 minutes depending on your internet speed and hardware. Run `sudo apt update && sudo apt upgrade` periodically to pick up monthly ROS 2 package updates.

Clean up any unused dependencies:

```bash
sudo apt autoremove -y
```

---

## Environment Setup

ROS 2 installs into `/opt/ros/jazzy`. Running `ros2` in a fresh terminal initially fails until the setup script is sourced:

```bash
ros2
```

**Expected output (before sourcing):**

```text
ros2: command not found
```

Test sourcing the environment manually in the current terminal:

```bash
source /opt/ros/jazzy/setup.bash
ros2
```

**Expected output (after sourcing):**

```text
usage: ros2 [-h] [--use-python-default-buffering] Call `ros2 <command> -h` for more detailed usage. ...
```

To avoid sourcing `/opt/ros/jazzy/setup.bash` manually in every new terminal, append it to `~/.bashrc`.

#### **UPDATED** `~/.bashrc`

```bash
# Append to the end of ~/.bashrc
source /opt/ros/jazzy/setup.bash
```

Apply it via command line or open `~/.bashrc` in `gedit ~/.bashrc`:

```bash
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
```

Close all existing terminals, open a new terminal, and verify `ros2` is automatically available:

```bash
ros2 --help
```

---

## Demo Verification

Verify the installation by running the built-in `talker` (publisher) and `listener` (subscriber) demo nodes across two terminals.

### Run & Verify

In **Terminal 1**, start the C++ talker node:

```bash
ros2 run demo_nodes_cpp talker
```

**Expected output (Terminal 1):**

```text
[INFO] [1700000000.123456789] [talker]: Publishing: 'Hello World: 1'
[INFO] [1700000001.123456789] [talker]: Publishing: 'Hello World: 2'
[INFO] [1700000002.123456789] [talker]: Publishing: 'Hello World: 3'
```

In **Terminal 2**, start the listener node (C++ or Python—both communicate identically over ROS 2 topics):

```bash
# C++ listener
ros2 run demo_nodes_cpp listener

# Or Python listener (verifies cross-language communication)
ros2 run demo_nodes_py listener
```

**Expected output (Terminal 2):**

```text
[INFO] [1700000000.125000000] [listener]: I heard: [Hello World: 1]
[INFO] [1700000001.125000000] [listener]: I heard: [Hello World: 2]
[INFO] [1700000002.125000000] [listener]: I heard: [Hello World: 3]
```

Stop both nodes cleanly with `Ctrl + C` in each terminal.

> [!IMPORTANT]
> If Terminal 1 fails with `ros2: command not found`, confirm `source /opt/ros/jazzy/setup.bash` is saved at the bottom of `~/.bashrc` and restart your terminal. If Terminal 2 does not print incoming messages, verify the talker node is still running in Terminal 1.
