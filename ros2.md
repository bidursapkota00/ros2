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
8. [Create & Setup a ROS 2 Workspace](#create--setup-a-ros-2-workspace)
9. [Create a ROS 2 Python Package](#create-a-ros-2-python-package)
10. [Create a ROS 2 C++ Package](#create-a-ros-2-c-package)
11. [What is a ROS 2 Node?](#what-is-a-ros-2-node)
12. [Create & Run a Python Node](#create--run-a-python-node)
13. [Create & Run a C++ Node](#create--run-a-c-node)
14. [ROS 2 Client Libraries (rcl, rclcpp, rclpy)](#ros-2-client-libraries-rcl-rclcpp-rclpy)
15. [OOP Node Templates (Python & C++)](#oop-node-templates-python--c)
16. [Introspecting Nodes with ROS 2 CLI](#introspecting-nodes-with-ros-2-cli)
17. [Renaming Nodes at Runtime (Remapping)](#renaming-nodes-at-runtime-remapping)
18. [Colcon Build Options & Symlink Install](#colcon-build-options--symlink-install)
19. [Visualizing the Node Graph with rqt_graph](#visualizing-the-node-graph-with-rqt_graph)
20. [Experimenting with turtlesim](#experimenting-with-turtlesim)
21. [Activity: Multi-Node Graph with Remapping](#activity-multi-node-graph-with-remapping)
22. [What is a ROS 2 Topic?](#what-is-a-ros-2-topic)
23. [Write a Python Publisher](#write-a-python-publisher)
24. [Write a Python Subscriber](#write-a-python-subscriber)
25. [Write a C++ Publisher](#write-a-c-publisher)
26. [Write a C++ Subscriber](#write-a-c-subscriber)
27. [Introspecting Topics with ROS 2 CLI](#introspecting-topics-with-ros-2-cli)
28. [Remapping Topics at Runtime](#remapping-topics-at-runtime)
29. [Monitoring Topics with rqt_graph](#monitoring-topics-with-rqt_graph)
30. [Experimenting with Topics in turtlesim](#experimenting-with-topics-in-turtlesim)
31. [Activity: Number Publisher & Counter Pipeline](#activity-number-publisher--counter-pipeline)
32. [Recording & Replaying Topic Data with ros2 bag](#recording--replaying-topic-data-with-ros2-bag)

---

## What & Why ROS 2

ROS 2 (Robot Operating System 2) is an open-source robotics middleware and framework—the successor to ROS 1—designed to build modular, scalable, and reusable robot software.

### Core Capabilities

| Concept                  | Description                                                                                                           |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------- |
| Modularity (Nodes)       | Split robot software into independent subprograms called nodes (e.g., camera, hardware driver, joystick, navigation). |
| Communication Tools      | Standard pub/sub topics, request/response services, actions, and parameters connect nodes seamlessly.                 |
| Don't Reinvent the Wheel | Plug-and-play libraries for kinematics, path planning, SLAM, and visualization save months of development time.       |
| Language Agnostic        | Write performance-critical nodes in C++ and high-level logic in Python within the same application.                   |
| Open-Source Ecosystem    | Active community, standardized tooling, and hardware drivers reusable across different robot platforms.               |

### When to Use ROS 2

- **Simple tasks** (e.g., opening a door with a servo on a motion trigger): A single script or microcontroller firmware is enough.
- **Multi-component robots** (e.g., mobile robot with GPS, camera, lidar, motor drivers, and navigation): Use ROS 2 to separate subsystems into independent nodes and standardize communication between them.

---

## Choosing a ROS 2 Distribution & OS

ROS 2 releases follow an alphabetical naming scheme with a new distribution released every year around May 23. Releases alternate between LTS (Long-Term Support, 5 years) and Non-LTS (1.5 years).

### Recent ROS 2 Distributions

| Distribution                | Release Date | EOL Date | Support Type        | Target Ubuntu |
| --------------------------- | ------------ | -------- | ------------------- | ------------- |
| Humble Hawksbill (`humble`) | May 23, 2022 | May 2027 | LTS (5 years)       | Ubuntu 22.04  |
| Iron Irwini (`iron`)        | May 23, 2023 | Dec 2024 | Non-LTS (1.5 years) | Ubuntu 22.04  |
| Jazzy Jalisco (`jazzy`)     | May 23, 2024 | May 2029 | LTS (5 years)       | Ubuntu 24.04  |
| Kilted Kaiju (`kilted`)     | May 23, 2025 | Nov 2026 | Non-LTS (1.5 years) | Ubuntu 24.04  |
| Lyrical Luth (`lyrical`)    | May 22, 2026 | May 2031 | LTS (5 years)       | Ubuntu 26.04  |

> Stick to an LTS distribution (such as ROS 2 Jazzy) that has been out for at least a few months so core packages, community drivers, and tutorials are stable and widely available.

### Supported Operating Systems

| OS               | Tier / Recommendation                                                                        |
| ---------------- | -------------------------------------------------------------------------------------------- |
| Ubuntu 24.04 LTS | Tier 1 (Recommended) — Native `.deb` packages, full tool compatibility, fewest setup issues. |
| Windows          | Tier 1/2 depending on release — More setup friction with build tools and paths.              |
| macOS            | Tier 3 — Not recommended for production or beginner workflows.                               |

---

## Ubuntu 24.04 Setup (Native or VirtualBox VM)

You have two options for running Ubuntu 24.04 LTS:

1. Dual Boot (Recommended): Best performance, direct hardware/USB/GPU access for real robots.
2. VirtualBox VM: Ideal for learning ROS 2 basics if you cannot modify your host partitions (e.g., a work machine).

> If you already have Ubuntu 24.04 LTS installed natively or via dual boot, skip ahead to [Development Tools & IDE Setup](#development-tools--ide-setup).

### 1. Download Ubuntu 24.04 ISO & VirtualBox

- Ubuntu 24.04 Desktop ISO (~6 GB): Download from [releases.ubuntu.com](https://releases.ubuntu.com/24.04/) (Desktop image).
- VirtualBox: Download the installer for your host OS from [virtualbox.org](https://www.virtualbox.org/).

### 2. Create & Configure the Virtual Machine

Create a new VM in VirtualBox with the following recommended settings:

| Setting               | Recommended Value                                | Notes                                       |
| --------------------- | ------------------------------------------------ | ------------------------------------------- |
| Name / OS             | `Ubuntu 24.04 ROS2` (Linux / Ubuntu 64-bit)      | Select the downloaded `.iso` image          |
| Unattended Install    | Check "Skip Unattended Installation"             | Avoids installer issues; configure manually |
| RAM                   | `6–8 GB` (if 16 GB host) / `4 GB` (if 8 GB host) | Adjustable later in VM settings             |
| CPU                   | Half of host cores (e.g., `4` on an 8-core host) | Keep within VirtualBox's green slider range |
| Virtual Hard Disk     | `30–40 GB` (dynamically allocated)               | Only consumes space as files are added      |
| System → Acceleration | Disable Nested Paging                            | Helps avoid VM stability issues             |
| Display               | Video Memory: `128 MB`, uncheck 3D Acceleration  | Prevents GUI glitches inside Ubuntu VM      |

### 3. Install Ubuntu Inside the VM

1. Start the VM and select Try or Install Ubuntu from the boot menu.
2. Choose your language (English), keyboard layout, and Wired connection (shares your host internet).
3. If prompted to update the installer, update it and relaunch Install Ubuntu from the desktop.
4. Select Interactive installation → Default selection (essentials + web browser).
5. Check Install third-party software for graphics and Wi-Fi hardware (recommended for display/GPU compatibility).
6. Choose Erase disk and install Ubuntu (this only formats the virtual disk, not your host drive).
7. Create a simple username (e.g., `ed`), hostname (e.g., `ed-vm`), and password, then click Install.
8. When installation finishes, click Restart Now, press `Enter` at the _"Please remove the installation medium"_ prompt, and log in.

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

1. In the VirtualBox top menu, click Devices → Insert Guest Additions CD image...
2. Open the mounted CD folder, right-click inside it, and choose Open in Terminal.
3. Verify the files and run the installer:

```bash
ls
sudo ./VBoxLinuxAdditions.run
```

4. Shut down the VM cleanly (`sudo poweroff` or via the desktop power menu), start it again from VirtualBox Manager, and eject the virtual CD icon from the desktop/dock.
5. Enable copy/paste via Devices → Shared Clipboard → Bidirectional.

---

## Development Tools & IDE Setup

### 1. Terminator (Split-Pane Terminal)

ROS 2 workflows frequently require running multiple nodes and inspection commands side by side. Terminator lets you split a single window into multiple terminals:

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

Install VS Code via Snap:

```bash
sudo snap install code --classic
```

Launch VS Code (`code` from terminal or via Applications) and install these extensions from the Extensions panel (`Ctrl + Shift + X`):

| Extension | Publisher | Purpose                                                      |
| --------- | --------- | ------------------------------------------------------------ |
| ROS       | Microsoft | ROS 1 / ROS 2 support (also pulls in Python & C/C++ support) |
| CMake     | `twxs`    | Syntax highlighting for `CMakeLists.txt` files               |

### 3. Lightweight Text Editor

For quick config edits (such as `~/.bashrc`), use gedit, nano, or vim:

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
| `ros-jazzy-desktop`  | ROS 2 core, RViz, GUI tools, demos, and tutorials             | Development workstations & learning (Recommended)      |
| `ros-jazzy-ros-base` | Communication libraries, message packages, CLI tools (no GUI) | Headless robots / embedded boards (e.g., Raspberry Pi) |

Install Desktop (recommended) along with ROS development tools (`colcon`, `rosdep`, compilers, etc.):

```bash
sudo apt install -y ros-jazzy-desktop
sudo apt install -y ros-dev-tools
```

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

> If Terminal 1 fails with `ros2: command not found`, confirm `source /opt/ros/jazzy/setup.bash` is saved at the bottom of `~/.bashrc` and restart your terminal. If Terminal 2 does not print incoming messages, verify the talker node is still running in Terminal 1.

---

## Create & Setup a ROS 2 Workspace

A ROS 2 workspace is the directory where you write, build, and install all packages for your application. While you can name it after your project (e.g., `my_robot_ws`), `ros2_ws` is the standard convention for learning and general development.

### 1. Create the Workspace Directory

Navigate to your home directory and create `ros2_ws` with a `src` subdirectory inside it:

```bash
cd ~
mkdir -p ros2_ws/src
cd ~/ros2_ws
```

All source code and packages you create will live inside `~/ros2_ws/src`.

### 2. Build the Workspace with `colcon`

Every time you add or update code, build from the workspace root (`~/ros2_ws`), never from inside `src/`:

```bash
cd ~/ros2_ws
colcon build
```

**Expected output:**

```text
Summary: 0 packages finished [0.15s]
```

> If `colcon` is not found, verify you installed `ros-dev-tools` (`sudo apt install -y ros-dev-tools`).

Inspect the workspace root after building:

```bash
ls
```

**Expected output:**

```text
build  install  log  src
```

| Directory  | Purpose                                                        |
| ---------- | -------------------------------------------------------------- |
| `src/`     | Your package source code (only folder you edit directly)       |
| `build/`   | Intermediate build files generated by `colcon`                 |
| `install/` | Compiled executables, libraries, and environment setup scripts |
| `log/`     | Build and runtime logs                                         |

### 3. Source the Workspace in `~/.bashrc`

Inside `~/ros2_ws/install/`, `colcon` generates `setup.bash` (sources both the global ROS 2 installation and this workspace) and `local_setup.bash` (sources only this workspace). To avoid sourcing `~/ros2_ws/install/setup.bash` manually in every terminal, add it to `~/.bashrc` after `/opt/ros/jazzy/setup.bash`.

#### **UPDATED** `~/.bashrc`

```bash
# Append after the global ROS 2 setup line
source /opt/ros/jazzy/setup.bash
source ~/ros2_ws/install/setup.bash
```

> Preserve the order in `~/.bashrc`: source `/opt/ros/jazzy/setup.bash` first, then `~/ros2_ws/install/setup.bash`.

Apply via command line (or edit with `gedit ~/.bashrc`), then open a new terminal to verify:

```bash
echo "source ~/ros2_ws/install/setup.bash" >> ~/.bashrc
```

### 4. Version Control (`.gitignore` for ROS 2)

If you initialize Git in your workspace (`~/ros2_ws`) or track ROS 2 packages in a repository, ignore auto-generated `colcon` build outputs, Python/pytest caches, and editor folders.

#### **CREATED** `~/ros2_ws/.gitignore`

```gitignore
# ROS 2 / colcon build artifacts
build/
install/
log/

# Python / setuptools / pytest caches
__pycache__/
*.py[cod]
*.egg-info/
.pytest_cache/

# VS Code (created when running `code .` in src/)
.vscode/
```

> Keep all source files generated by `ros2 pkg create` in Git—including 0-byte files like `resource/<pkg_name>` (required by `ament_python` via `setup.py`) and `<pkg_name>/__init__.py` (required for Python package imports).

---

## Create a ROS 2 Python Package

Packages organize your ROS 2 application into independent, reusable units (e.g., one package for camera processing, another for wheel control, and another for motion planning).

### 1. Generate the Python Package

Always create packages inside `~/ros2_ws/src`:

```bash
cd ~/ros2_ws/src
ros2 pkg create my_py_pkg --build-type ament_python --dependencies rclpy
```

- `my_py_pkg`: Package name (use `snake_case` with underscores).
- `--build-type ament_python`: Sets the build system to `ament_python` (`colcon` is the build tool; `ament` is the build system).
- `--dependencies rclpy`: Adds the ROS 2 Python client library (`rclpy`) as a dependency from the start.

**Expected output:**

```text
going to create a new package
package name: my_py_pkg
...
[WARNING]: Unknown license 'TODO: License declaration'. This has been set in the package.xml, but no LICENSE file has been created.
```

> The license warning is harmless during local learning and development. You only need to fill in license metadata if you distribute your package publicly (or pass `--license Apache-2.0` / `--license MIT` to `ros2 pkg create`—see [Add License Information](#4-add-license-information-optional-before-publishing)).

### 2. Inspect the Python Package Structure

Open VS Code from `~/ros2_ws/src` so Python and C++ IntelliSense resolve ROS 2 imports and headers correctly:

```bash
cd ~/ros2_ws/src
code .
```

```text
my_py_pkg/
├── my_py_pkg/
│   └── __init__.py       # Python source modules live here
├── resource/
│   └── my_py_pkg         # Package resource marker
├── test/                 # Linter & pytest unit tests
├── package.xml           # Package metadata and dependencies (required in every ROS 2 pkg)
├── setup.cfg             # Script installation paths
└── setup.py              # Entry points for installing Python executables
```

#### **CREATED** `~/ros2_ws/src/my_py_pkg/package.xml`

```xml
<?xml version="1.0"?>
<?xml-model href="http://download.ros.org/schema/package_format3.xsd" schematypens="http://www.w3.org/2001/XMLSchema"?>
<package format="3">
  <name>my_py_pkg</name>
  <version>0.0.0</version>
  <description>TODO: Package description</description>
  <maintainer email="ed@todo.todo">ed</maintainer>
  <license>TODO: License declaration</license>

  <depend>rclpy</depend>

  <test_depend>ament_copyright</test_depend>
  <test_depend>ament_flake8</test_depend>
  <test_depend>ament_pep257</test_depend>
  <test_depend>python3-pytest</test_depend>

  <export>
    <build_type>ament_python</build_type>
  </export>
</package>
```

### 3. Build the Package

Return to the workspace root and build `my_py_pkg` (using `--packages-select` to build only the target package):

```bash
cd ~/ros2_ws
colcon build --packages-select my_py_pkg
```

**Expected output:**

```text
Starting >>> my_py_pkg
Finished <<< my_py_pkg [1.10s]

Summary: 1 package finished [1.25s]
```

---

## Create a ROS 2 C++ Package

C++ packages use `ament_cmake` and have a completely different directory layout from Python packages.

### 1. Generate the C++ Package

From `~/ros2_ws/src`, create `my_cpp_pkg` with `rclcpp` (the ROS 2 C++ client library):

```bash
cd ~/ros2_ws/src
ros2 pkg create my_cpp_pkg --build-type ament_cmake --dependencies rclcpp
```

### 2. Inspect the C++ Package Structure

```text
my_cpp_pkg/
├── include/
│   └── my_cpp_pkg/       # Header files (.hpp / .h)
├── src/                  # C++ implementation files (.cpp)
├── CMakeLists.txt        # CMake build & install rules
└── package.xml           # Package metadata and dependencies
```

#### **CREATED** `~/ros2_ws/src/my_cpp_pkg/package.xml`

```xml
<?xml version="1.0"?>
<?xml-model href="http://download.ros.org/schema/package_format3.xsd" schematypens="http://www.w3.org/2001/XMLSchema"?>
<package format="3">
  <name>my_cpp_pkg</name>
  <version>0.0.0</version>
  <description>TODO: Package description</description>
  <maintainer email="ed@todo.todo">ed</maintainer>
  <license>TODO: License declaration</license>

  <buildtool_depend>ament_cmake</buildtool_depend>

  <depend>rclcpp</depend>

  <test_depend>ament_lint_auto</test_depend>
  <test_depend>ament_lint_common</test_depend>

  <export>
    <build_type>ament_cmake</build_type>
  </export>
</package>
```

### 3. Build the C++ Package

> Always run `colcon build` from `~/ros2_ws`. If you accidentally run `colcon build` inside `~/ros2_ws/src`, delete the stray folders immediately (`rm -rf build install log`) to avoid confusing build errors later.

Build from `~/ros2_ws`:

```bash
cd ~/ros2_ws
colcon build --packages-select my_cpp_pkg
```

**Expected output:**

```text
Starting >>> my_cpp_pkg
Finished <<< my_cpp_pkg [2.40s]

Summary: 1 package finished [2.55s]
```

### 4. Add License Information (Optional, Before Publishing)

If you plan to publish your Python or C++ package (e.g., on GitHub), replace the placeholder `TODO: License declaration` with a valid SPDX license such as `MIT`, `Apache-2.0`, or `BSD-3-Clause`.

**Option A — Set the license when creating a new package:**

```bash
ros2 pkg create my_pkg --build-type ament_python --license Apache-2.0 --dependencies rclpy
```

Passing `--license` removes the warning, writes `<license>Apache-2.0</license>` in `package.xml` (and `license='Apache-2.0'` in `setup.py` for Python), and generates a `LICENSE` file automatically.

**Option B — Add a license to an existing package:**

1. Add a `LICENSE` file in the package root (`~/ros2_ws/src/<pkg_name>/LICENSE`).
2. Update `<license>` (along with `<description>` and `<maintainer>`) in `package.xml`:

#### **UPDATED** `~/ros2_ws/src/<pkg_name>/package.xml`

```xml
  <description>My ROS 2 package description</description>
  <maintainer email="you@example.com">Your Name</maintainer>
  <license>Apache-2.0</license>
```

3. For **Python (`ament_python`)** packages, also match the fields in `setup.py` so `setuptools` and `colcon test` (`ament_copyright`) stay in sync:

#### **UPDATED** `~/ros2_ws/src/my_py_pkg/setup.py`

```python
    maintainer='Your Name',
    maintainer_email='you@example.com',
    description='My ROS 2 package description',
    license='Apache-2.0',
```

---

## What is a ROS 2 Node?

A node is a single-purpose executable subprogram inside a package (similar to a class in object-oriented programming). Nodes run as separate processes and communicate across packages via topics, services, actions, and parameters.

![ROS 2 Packages and Nodes Architecture](images/nodes.png "ROS 2 Packages and Nodes Architecture")

In a modular robot architecture:

- **Camera package:** A camera driver node captures frames and sends them to an image processing node.
- **Motion planning package:** A path correction node receives processed environment data and notifies the motion planning node.
- **Hardware control package:** A main control loop node drives motor hardware, while a state publisher node feeds position/status updates back to motion planning and path correction.

### Key Benefits of Nodes

| Benefit            | Description                                                                                          |
| ------------------ | ---------------------------------------------------------------------------------------------------- |
| Reduced Complexity | Separating concerns into small nodes keeps codebases maintainable as applications scale.             |
| Fault Tolerance    | Each node runs in its own process—crashing an experimental node won't crash critical hardware nodes. |
| Language Agnostic  | Write high-speed control nodes in C++ and high-level logic in Python in the same graph.              |

> Unique Node Names: Two running nodes cannot share the same name in the same ROS 2 graph. To run multiple instances of the same node, assign distinct names or place them in separate namespaces.

---

## Create & Run a Python Node

We will build our first Python node incrementally—starting with a minimal script, keeping it alive with `spin`, installing it for `ros2 run`, refactoring to OOP, and finally adding a periodic timer.

### 1. Minimal Hello World Node

Create `my_first_node.py` inside `~/ros2_ws/src/my_py_pkg/my_py_pkg/`:

```bash
cd ~/ros2_ws/src/my_py_pkg/my_py_pkg
touch my_first_node.py
```

#### **CREATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/my_first_node.py`

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node


def main(args=None):
    rclpy.init(args=args)
    node = Node("py_test")
    node.get_logger().info("Hello world")
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

Make the file executable and run it directly to verify the minimal code:

```bash
chmod +x my_first_node.py
./my_first_node.py
```

**Expected output:**

```text
[INFO] [1700000000.123456789] [py_test]: Hello world
```

Notice that the node prints `Hello world` and immediately exits because `rclpy.shutdown()` runs right after logging.

### 2. Keep the Node Alive with `rclpy.spin()`

Add `rclpy.spin(node)` before `rclpy.shutdown()` so the node stays alive and waits to process callbacks until interrupted.

#### **UPDATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/my_first_node.py`

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node


def main(args=None):
    rclpy.init(args=args)
    node = Node("py_test")
    node.get_logger().info("Hello world")
    rclpy.spin(node)
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

Run it again:

```bash
./my_first_node.py
```

**Expected output:**

```text
[INFO] [1700000000.123456789] [py_test]: Hello world
```

The terminal now stays open (spinning). Press `Ctrl + C` to exit cleanly.

### 3. Install & Run with `ros2 run`

Register an executable entry point in `setup.py` so ROS 2 can install and launch the node from anywhere via `ros2 run`.

#### **UPDATED** `~/ros2_ws/src/my_py_pkg/setup.py`

```python
from setuptools import find_packages, setup

package_name = 'my_py_pkg'

setup(
    name=package_name,
    version='0.0.0',
    packages=find_packages(exclude=['test']),
    data_files=[
        ('share/ament_index/resource_index/packages',
            ['resource/' + package_name]),
        ('share/' + package_name, ['package.xml']),
    ],
    install_requires=['setuptools'],
    zip_safe=True,
    maintainer='ed',
    maintainer_email='ed@todo.todo',
    description='TODO: Package description',
    license='TODO: License declaration',
    tests_require=['pytest'],
    entry_points={
        'console_scripts': [
            "py_node = my_py_pkg.my_first_node:main"
        ],
    },
)
```

- Entry point format: `"<executable_name> = <package_name>.<file_without_py>:<function_name>"`.

Follow the standard **Build → Source → Run** loop:

```bash
cd ~/ros2_ws
colcon build --packages-select my_py_pkg
source install/setup.bash
ros2 run my_py_pkg py_node
```

**Expected output:**

```text
[INFO] [1700000000.123456789] [py_test]: Hello world
```

Press `Ctrl + C` to stop the node.

> Keep these three distinct names clear:
>
> - **File name:** `my_first_node.py` (source file in `my_py_pkg/my_py_pkg/`)
> - **Executable name:** `py_node` (registered in `setup.py`, passed to `ros2 run`)
> - **Node name:** `py_test` (defined in code, printed in `[py_test]` logs)

### 4. Refactor to Object-Oriented Programming (OOP)

Writing nodes as classes inheriting from `rclpy.node.Node` is the official ROS 2 best practice and keeps growing nodes scalable.

#### **UPDATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/my_first_node.py`

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node


class MyNode(Node):

    def __init__(self):
        super().__init__("py_test")
        self.get_logger().info("Hello world")


def main(args=None):
    rclpy.init(args=args)
    node = MyNode()
    rclpy.spin(node)
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

Build, source, and run to verify the refactor preserves behavior:

```bash
cd ~/ros2_ws
colcon build --packages-select my_py_pkg
source install/setup.bash
ros2 run my_py_pkg py_node
```

**Expected output:**

```text
[INFO] [1700000000.123456789] [py_test]: Hello world
```

### 5. Add a Periodic Timer & Counter (Final Code)

Add a `counter_` attribute and a `1.0` second timer using `self.create_timer(1.0, self.timer_callback)` (passing the method reference without parentheses). When `rclpy.spin(node)` runs, it executes `timer_callback` every second.

#### **UPDATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/my_first_node.py`

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node


class MyNode(Node):

    def __init__(self):
        super().__init__("py_test")
        self.counter_ = 0
        self.get_logger().info("Hello world")
        self.create_timer(1.0, self.timer_callback)

    def timer_callback(self):
        self.get_logger().info("Hello " + str(self.counter_))
        self.counter_ += 1

def main(args=None):
    rclpy.init(args=args)
    node = MyNode()
    rclpy.spin(node)
    rclpy.shutdown()

if __name__ == "__main__":
    main()
```

> `colcon build` catches Python **syntax errors** during the build step, whereas runtime exceptions (like type mismatches or undefined attributes) appear only when you execute the node with `ros2 run`.

Build, source, and run:

```bash
cd ~/ros2_ws
colcon build --packages-select my_py_pkg
source install/setup.bash
ros2 run my_py_pkg py_node
```

**Expected output:**

```text
[INFO] [1700000000.123456789] [py_test]: Hello world
[INFO] [1700000001.123456789] [py_test]: Hello 0
[INFO] [1700000002.123456789] [py_test]: Hello 1
[INFO] [1700000003.123456789] [py_test]: Hello 2
```

Press `Ctrl + C` to stop the node.

---

## Create & Run a C++ Node

Follow the same incremental workflow in `my_cpp_pkg`. Unlike Python, C++ must be compiled via `CMakeLists.txt` before running.

### 1. Minimal Hello World Node & `CMakeLists.txt`

Create `my_first_node.cpp` inside `~/ros2_ws/src/my_cpp_pkg/src/`:

```bash
cd ~/ros2_ws/src/my_cpp_pkg/src
touch my_first_node.cpp
```

#### **CREATED** `~/ros2_ws/src/my_cpp_pkg/src/my_first_node.cpp`

```cpp
#include "rclcpp/rclcpp.hpp"

int main(int argc, char **argv)
{
    rclcpp::init(argc, argv);
    auto node = std::make_shared<rclcpp::Node>("cpp_test");
    RCLCPP_INFO(node->get_logger(), "Hello world");
    rclcpp::shutdown();
    return 0;
}
```

- ROS 2 C++ APIs use smart pointers (`std::make_shared`) for automatic memory management; use `->` to access methods on the `Node` object.
- Save the file right after adding `#include "rclcpp/rclcpp.hpp"` so VS Code's C++ IntelliSense picks up `rclcpp` symbols.

Next, register and install the `cpp_node` executable in `CMakeLists.txt` (removing the optional `if(BUILD_TESTING)` block for clarity).

#### **UPDATED** `~/ros2_ws/src/my_cpp_pkg/CMakeLists.txt`

```cmake
cmake_minimum_required(VERSION 3.8)
project(my_cpp_pkg)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

# find dependencies
find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)

add_executable(cpp_node src/my_first_node.cpp)
ament_target_dependencies(cpp_node rclcpp)

install(TARGETS
  cpp_node
  DESTINATION lib/${PROJECT_NAME}
)

ament_package()
```

- `add_executable`: Compiles `src/my_first_node.cpp` into an executable named `cpp_node`.
- `ament_target_dependencies`: Links `rclcpp` to `cpp_node`.
- `install(TARGETS ... DESTINATION lib/${PROJECT_NAME})`: Installs the binary into `install/my_cpp_pkg/lib/my_cpp_pkg/` so `ros2 run` can locate it.

Build, source, and run:

```bash
cd ~/ros2_ws
colcon build --packages-select my_cpp_pkg
source install/setup.bash
ros2 run my_cpp_pkg cpp_node
```

**Expected output:**

```text
[INFO] [1700000000.123456789] [cpp_test]: Hello world
```

Notice again the three separate identifiers: file (`my_first_node.cpp`), executable (`cpp_node`), and node name (`cpp_test`).

### 2. Keep the Node Alive with `rclcpp::spin()`

Add `rclcpp::spin(node);` before `rclcpp::shutdown();`.

#### **UPDATED** `~/ros2_ws/src/my_cpp_pkg/src/my_first_node.cpp`

```cpp
#include "rclcpp/rclcpp.hpp"

int main(int argc, char **argv)
{
    rclcpp::init(argc, argv);
    auto node = std::make_shared<rclcpp::Node>("cpp_test");
    RCLCPP_INFO(node->get_logger(), "Hello world");
    rclcpp::spin(node);
    rclcpp::shutdown();
    return 0;
}
```

Build, source, and run:

```bash
cd ~/ros2_ws
colcon build --packages-select my_cpp_pkg
source install/setup.bash
ros2 run my_cpp_pkg cpp_node
```

**Expected output:**

```text
[INFO] [1700000000.123456789] [cpp_test]: Hello world
```

The node stays alive until you press `Ctrl + C`.

### 3. Refactor to Object-Oriented Programming (OOP)

Define `class MyNode : public rclcpp::Node`, call the parent constructor `Node("cpp_test")`, and instantiate it with `std::make_shared<MyNode>()`.

#### **UPDATED** `~/ros2_ws/src/my_cpp_pkg/src/my_first_node.cpp`

```cpp
#include "rclcpp/rclcpp.hpp"

class MyNode : public rclcpp::Node
{
public:
    MyNode() : Node("cpp_test")
    {
        RCLCPP_INFO(this->get_logger(), "Hello world");
    }

private:
};

int main(int argc, char **argv)
{
    rclcpp::init(argc, argv);
    auto node = std::make_shared<MyNode>();
    rclcpp::spin(node);
    rclcpp::shutdown();
    return 0;
}
```

Build, source, and run:

```bash
cd ~/ros2_ws
colcon build --packages-select my_cpp_pkg
source install/setup.bash
ros2 run my_cpp_pkg cpp_node
```

**Expected output:**

```text
[INFO] [1700000000.123456789] [cpp_test]: Hello world
```

### 4. Add a Wall Timer & Counter (Final Code)

Add private members `rclcpp::TimerBase::SharedPtr timer_;` and `int counter_;`, initialize `counter_(0)`, and bind `timerCallback` to `this->create_wall_timer(...)`. No edits to `CMakeLists.txt` are needed since the source path and executable name did not change.

#### **UPDATED** `~/ros2_ws/src/my_cpp_pkg/src/my_first_node.cpp`

```cpp
#include "rclcpp/rclcpp.hpp"

class MyNode : public rclcpp::Node
{
public:
    MyNode() : Node("cpp_test"), counter_(0)
    {
        RCLCPP_INFO(this->get_logger(), "Hello world");
        timer_ = this->create_wall_timer(std::chrono::seconds(1),
                                         std::bind(&MyNode::timerCallback, this));
    }

private:
    void timerCallback()
    {
        RCLCPP_INFO(this->get_logger(), "Hello %d", counter_);
        counter_++;
    }

    rclcpp::TimerBase::SharedPtr timer_;
    int counter_;
};

int main(int argc, char **argv)
{
    rclcpp::init(argc, argv);
    auto node = std::make_shared<MyNode>();
    rclcpp::spin(node);
    rclcpp::shutdown();
    return 0;
}
```

Build, source, and run:

```bash
cd ~/ros2_ws
colcon build --packages-select my_cpp_pkg
source install/setup.bash
ros2 run my_cpp_pkg cpp_node
```

**Expected output:**

```text
[INFO] [1700000000.123456789] [cpp_test]: Hello world
[INFO] [1700000001.123456789] [cpp_test]: Hello 0
[INFO] [1700000002.123456789] [cpp_test]: Hello 1
[INFO] [1700000003.123456789] [cpp_test]: Hello 2
```

Press `Ctrl + C` to stop the node.

---

## ROS 2 Client Libraries (rcl, rclcpp, rclpy)

Both `rclcpp` and `rclpy` are built on top of `rcl` (ROS Client Library), a pure C library that exposes core ROS 2 functionality and bridges to the underlying DDS (Data Distribution Service) middleware handling inter-node communication.

![ROS 2 Client Libraries Architecture](images/rcl.png "ROS 2 Client Libraries Architecture")

| Library                 | Language       | Notes                                                                     |
| ----------------------- | -------------- | ------------------------------------------------------------------------- |
| `rcl`                   | C              | Low-level base client library; not used directly in application nodes     |
| `rclcpp`                | C++            | Official C++ wrapper over `rcl`; highest performance                      |
| `rclpy`                 | Python         | Official Python wrapper over `rcl`; fast prototyping and high-level logic |
| `rclnodejs`, `rcljava`… | JS, Java, etc. | Community-maintained bindings on top of `rcl` (less feature-complete)     |

Because both `rclcpp` and `rclpy` share the same `rcl` foundation, nodes written in C++ and Python follow identical concepts and interoperate seamlessly.

---

## OOP Node Templates (Python & C++)

Use these reusable OOP templates whenever creating a new node—just update the class name and node name marked with `MODIFY NAME`.

### Python OOP Node Template (`template_python_node.py`)

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node


class MyCustomNode(Node): # MODIFY NAME
    def __init__(self):
        super().__init__("node_name") # MODIFY NAME


def main(args=None):
    rclpy.init(args=args)
    node = MyCustomNode() # MODIFY NAME
    rclpy.spin(node)
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

### C++ OOP Node Template (`template_cpp_node.cpp`)

```cpp
#include "rclcpp/rclcpp.hpp"

class MyCustomNode : public rclcpp::Node // MODIFY NAME
{
public:
    MyCustomNode() : Node("node_name") // MODIFY NAME
    {
    }

private:
};

int main(int argc, char **argv)
{
    rclcpp::init(argc, argv);
    auto node = std::make_shared<MyCustomNode>(); // MODIFY NAME
    rclcpp::spin(node);
    rclcpp::shutdown();
    return 0;
}
```

---

## Introspecting Nodes with ROS 2 CLI

Once your nodes are built and installed in `~/ros2_ws/install`, the `ros2` CLI lets you launch executables and inspect active nodes at runtime.

### 1. Verify Environment Sourcing & Autocompletion

Confirm `~/.bashrc` sources both the global ROS 2 installation and your workspace (in that order):

```bash
cat ~/.bashrc
```

**Expected output (last two lines):**

```bash
source /opt/ros/jazzy/setup.bash
source ~/ros2_ws/install/setup.bash
```

Type `ros2 ` and press `Tab` twice to list available subcommands (`run`, `node`, `pkg`, `topic`, etc.). You can also append `-h` to any command for usage details (e.g., `ros2 run -h` or `ros2 node -h`).

Run a built-in node or your custom Python/C++ nodes using `ros2 run <package_name> <executable_name>` (use `Tab` twice to autocomplete executable names):

```bash
ros2 run demo_nodes_cpp talker
ros2 run my_py_pkg py_node
ros2 run my_cpp_pkg cpp_node
```

> If `ros2 run my_py_pkg py_node` fails with `Package 'my_py_pkg' not found`, your terminal has not sourced `~/ros2_ws/install/setup.bash`. Either add it to `~/.bashrc` (and open a new terminal) or run `source ~/ros2_ws/install/setup.bash` after building new packages.

### 2. List Running Nodes (`ros2 node list`)

Open a split-pane terminal (e.g., Terminator) to run nodes alongside inspection commands. First check `ros2 node list` with nothing running:

```bash
ros2 node list
```

**Expected output (no active nodes):**

```text

```

In **Terminal 1**, start the Python node:

```bash
ros2 run my_py_pkg py_node
```

In **Terminal 2**, list active nodes again:

```bash
ros2 node list
```

**Expected output:**

```text
/py_test
```

In **Terminal 3**, start the C++ node, then run `ros2 node list` in **Terminal 2**:

```bash
# Terminal 3
ros2 run my_cpp_pkg cpp_node
```

```bash
# Terminal 2
ros2 node list
```

**Expected output:**

```text
/cpp_test
/py_test
```

### 3. Inspect a Node (`ros2 node info`)

Pass a node name (including its leading `/`) to `ros2 node info` to inspect its publishers, subscribers, services, and actions:

```bash
ros2 node info /cpp_test
```

**Expected output:**

```text
/cpp_test
  Subscribers:
    /parameter_events: rcl_interfaces/msg/ParameterEvent
  Publishers:
    /parameter_events: rcl_interfaces/msg/ParameterEvent
    /rosout: rcl_interfaces/msg/Log
  Service Servers:
    /cpp_test/describe_parameters: rcl_interfaces/srv/DescribeParameters
    /cpp_test/get_parameter_types: rcl_interfaces/srv/GetParameterTypes
    /cpp_test/get_parameters: rcl_interfaces/srv/GetParameters
    /cpp_test/get_type_description: type_description_interfaces/srv/GetTypeDescription
    /cpp_test/list_parameters: rcl_interfaces/srv/ListParameters
    /cpp_test/set_parameters: rcl_interfaces/srv/SetParameters
    /cpp_test/set_parameters_atomically: rcl_interfaces/srv/SetParametersAtomically
  Service Clients:

  Action Servers:

  Action Clients:
```

Every ROS 2 node automatically exposes default logging (`/rosout`) and parameter management services. Press `Ctrl + C` to stop both running nodes before moving on.

---

## Renaming Nodes at Runtime (Remapping)

If you need multiple instances of the same executable (for example, five instances of a `temperature_sensor` node), each running node must have a unique name.

### 1. Observe Duplicate Node Name Warnings

Launch `py_node` in two terminals at the same time:

```bash
# Terminal 1
ros2 run my_py_pkg py_node

# Terminal 2
ros2 run my_py_pkg py_node
```

Check the graph in **Terminal 3**:

```bash
ros2 node list
```

**Expected output:**

```text
WARNING: Be aware that there are nodes in the graph that share an exact name, which can have unintended side effects.
/py_test
/py_test
```

### 2. Remap the Node Name with `--ros-args -r`

Use `--ros-args` (only once per command) followed by `-r` (short for `--remap`) and `__node:=<new_name>` to override the node name at runtime without editing or recompiling code:

```bash
ros2 run my_py_pkg py_node --ros-args -r __node:=abc
```

**Expected output:**

```text
[INFO] [1700000000.123456789] [abc]: Hello world
[INFO] [1700000001.123456789] [abc]: Hello 0
```

Now run a second default instance in **Terminal 2** and inspect with `ros2 node list`:

```bash
# Terminal 2
ros2 run my_py_pkg py_node

# Terminal 3
ros2 node list
```

**Expected output:**

```text
/abc
/py_test
```

You can also launch multiple distinct instances from the same executable (e.g., multiple sensors):

```bash
# Terminal 1
ros2 run my_py_pkg py_node --ros-args -r __node:=temperature_sensor_1

# Terminal 2
ros2 run my_py_pkg py_node --ros-args --remap __node:=temperature_sensor_2

# Terminal 3
ros2 node list
```

**Expected output:**

```text
/temperature_sensor_1
/temperature_sensor_2
```

Stop the running nodes with `Ctrl + C`.

---

## Colcon Build Options & Symlink Install

Always run `colcon build` from the workspace root (`~/ros2_ws`), never inside `~/ros2_ws/src` or a package folder.

| Command                                                      | Behavior                                                                 |
| ------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `colcon build`                                               | Builds all packages in `~/ros2_ws/src`                                   |
| `colcon build --packages-select my_cpp_pkg`                  | Builds only the listed package(s) (space-separated)                      |
| `colcon build --packages-select my_py_pkg --symlink-install` | Links Python executables in `install/` back to `src/` for fast iteration |

### Faster Python Iteration with `--symlink-install`

Normally, every code change requires **Build → Source → Run**. With `--symlink-install`, `ros2 run` executes your Python file directly from `~/ros2_ws/src`, letting you edit and re-run without rebuilding.

1. Ensure the Python script is executable (`chmod +x`):

```bash
chmod +x ~/ros2_ws/src/my_py_pkg/my_py_pkg/my_first_node.py
```

2. Build and source once using `--symlink-install`:

```bash
cd ~/ros2_ws
colcon build --packages-select my_py_pkg --symlink-install
source install/setup.bash
ros2 run my_py_pkg py_node
```

**Expected output (before edit):**

```text
[INFO] [1700000000.123456789] [py_test]: Hello world
[INFO] [1700000001.123456789] [py_test]: Hello 0
```

3. Stop the node (`Ctrl + C`), make a small edit to `my_first_node.py` (e.g., change `"Hello "` to `"Hello there "` and save), then re-run without running `colcon build`:

#### **UPDATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/my_first_node.py`

```python
    def timer_callback(self):
        self.get_logger().info("Hello there " + str(self.counter_))
        self.counter_ += 1
```

```bash
ros2 run my_py_pkg py_node
```

**Expected output (after edit, no rebuild):**

```text
[INFO] [1700000010.123456789] [py_test]: Hello world
[INFO] [1700000011.123456789] [py_test]: Hello there 0
```

> - `--symlink-install` only works for Python code (C++ always requires recompilation) and only after a node has been registered and built at least once.
> - Use `--symlink-install` only during active development—build normally without it for production deployments, or if you encounter unexpected import/caching issues.

_(Revert `my_first_node.py` back to `"Hello "` when done testing.)_

---

## Visualizing the Node Graph with `rqt_graph`

**`rqt`** is ROS 2's GUI introspection suite (launch `rqt` and open Plugins → Introspection → Node Graph), or launch the node graph directly with `rqt_graph`.

### 1. Launch `rqt_graph` & Add Nodes Incrementally

In **Terminal 1**, start `rqt_graph` (with no nodes running, the canvas is empty):

```bash
rqt_graph
```

In **Terminal 2**, start the Python node and click the **Refresh** button (top-left circular arrow in `rqt_graph`):

```bash
ros2 run my_py_pkg py_node
```

- `/py_test` appears as an oval in the graph.

In **Terminal 3**, start the C++ node and click **Refresh** again:

```bash
ros2 run my_cpp_pkg cpp_node
```

- Both `/py_test` and `/cpp_test` now appear side by side.

### 2. Inspect Hidden Debug Nodes

Uncheck **Debug** in the `rqt_graph` filter bar and refresh:

- You will see hidden internal nodes (`rqt` GUI node and `/_ros2cli_daemon_*`) plus arrows pointing to the `/rosout` logging topic.
- Re-check **Debug** to return to a clean application view, then stop all running nodes (`Ctrl + C`).

---

## Experimenting with `turtlesim`

`turtlesim` is a lightweight 2D robot simulator included with `ros-jazzy-desktop`.

> If `turtlesim` is not found, install it with `sudo apt install -y ros-jazzy-turtlesim`.

### 1. Start the Simulator & Keyboard Teleop

In **Terminal 1**, launch the `turtlesim_node` GUI:

```bash
ros2 run turtlesim turtlesim_node
```

**Expected output (Terminal 1):**

```text
[INFO] [1700000000.123456789] [turtlesim]: Starting turtlesim with node name /turtlesim
[INFO] [1700000000.150000000] [turtlesim]: Spawning turtle [turtle1] at x=[5.544445], y=[5.544445], theta=[0.000000]
```

In **Terminal 2**, start the keyboard controller (`turtle_teleop_key`). Keep **Terminal 2** focused and press the arrow keys to drive the turtle:

```bash
ros2 run turtlesim turtle_teleop_key
```

**Expected output (Terminal 2):**

```text
Reading from keyboard
---------------------------
Use arrow keys to move the turtle.
Use G|B|V|C|D|E|R|T keys to rotate to absolute orientations. 'F' to cancel a rotation.
'Q' to quit.
```

### 2. Inspect Communication in `rqt_graph`

In **Terminal 3**, open `rqt_graph`:

```bash
rqt_graph
```

Switch between **Nodes only** and **Nodes/Topics** in the top dropdown and click **Refresh**:

- `/teleop_turtle` sends velocity messages to `/turtlesim` over the `/turtle1/cmd_vel` topic whenever you press arrow keys.

### 3. Rename `turtlesim` at Runtime

Stop `turtlesim_node` (`Ctrl + C` in Terminal 1) and relaunch it with a remapped node name:

```bash
ros2 run turtlesim turtlesim_node --ros-args -r __node:=my_turtle
```

Click **Refresh** in `rqt_graph`—the simulator node now appears as `/my_turtle` while still receiving commands from `/teleop_turtle`. Stop all terminals with `Ctrl + C`.

---

## Activity: Multi-Node Graph with Remapping

Recreate the 4-node graph shown below using `my_py_pkg`, `my_cpp_pkg`, `turtlesim`, and `rqt_graph`:

![ROS 2 Multi-Node rqt_graph Activity](images/nodes-graph.png "ROS 2 Multi-Node rqt_graph Activity")

### Target Nodes

| Terminal   | Package      | Executable          | Target Node Name                                          |
| ---------- | ------------ | ------------------- | --------------------------------------------------------- |
| Terminal 1 | `my_py_pkg`  | `py_node`           | `/custom_py`                                              |
| Terminal 2 | `my_cpp_pkg` | `cpp_node`          | `/this_is_a_really_long_name_for_a_cpp_node_but_it_works` |
| Terminal 3 | `turtlesim`  | `turtlesim_node`    | `/donatello`                                              |
| Terminal 4 | `turtlesim`  | `turtle_teleop_key` | `/teleop_turtle` (default)                                |

### Step-by-Step Solution

Run each node in its own terminal, verifying incrementally in `rqt_graph` (**Terminal 5**) as you go:

```bash
# Terminal 1: Python node remapped to custom_py
ros2 run my_py_pkg py_node --ros-args -r __node:=custom_py

# Terminal 2: C++ node remapped to a long snake_case name
ros2 run my_cpp_pkg cpp_node --ros-args -r __node:=this_is_a_really_long_name_for_a_cpp_node_but_it_works

# Terminal 3: Turtlesim node remapped to donatello
ros2 run turtlesim turtlesim_node --ros-args -r __node:=donatello

# Terminal 4: Keyboard teleop (keeps default /teleop_turtle name)
ros2 run turtlesim turtle_teleop_key

# Terminal 5: Visualize and refresh the graph
rqt_graph
```

Press arrow keys in Terminal 4 to verify the turtle moves in the `/donatello` window, then click Refresh in `rqt_graph` (with Nodes only selected). Your layout order may vary slightly, but all four nodes and the `/teleop_turtle` → `/donatello` connections (`/turtle1/cmd_vel` and rotation action feedback/status) will match the target graph.

---

## What is a ROS 2 Topic?

According to the ROS 2 documentation, a **topic** is a named bus over which nodes exchange messages. Think of it like a radio frequency:

- A **publisher** broadcasts a data stream onto a named topic (like a radio transmitter broadcasting an FM signal on `98.7`).
- A **subscriber** listens to that topic to receive the stream (like a phone or car stereo tuned to `98.7` and decoding FM).
- Both sides must agree on the **topic name** and the **message type** (an FM receiver cannot decode an AM broadcast).

### Core Characteristics

| Property              | Description                                                                                                      |
| --------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Unidirectional Stream | Data flows one way from publishers to subscribers with no response back (ideal for continuous sensor streams).   |
| Anonymous Pub/Sub     | Publishers do not know who is subscribed, and subscribers do not know who is publishing—only the topic name.     |
| Many-to-Many          | Any combination works: 1-to-many, many-to-1, many-to-many, publishers with no subscribers, or vice versa.        |
| Multi-Topic Nodes     | A single node can host multiple publishers and subscribers on different topics simultaneously.                   |
| Naming Rules          | Must start with a letter; may contain letters, numbers, underscores (`_`), tildes (`~`), and slashes (`/`).      |
| Language Agnostic     | Handled over DDS middleware via `rclcpp` (C++) and `rclpy` (Python)—C++ and Python nodes communicate seamlessly. |

---

## Write a Python Publisher

We will build a `robot_news_station` node in `my_py_pkg` incrementally: inspect the built-in message interface, add the package dependency, publish `"Hello"` twice per second, verify it from the CLI, and then update it with a configurable robot name.

### 1. Create the File & Start from the OOP Template

Create `robot_news_station.py` inside `~/ros2_ws/src/my_py_pkg/my_py_pkg/` and make it executable so `--symlink-install` works:

```bash
cd ~/ros2_ws/src/my_py_pkg/my_py_pkg
touch robot_news_station.py
chmod +x robot_news_station.py
```

Copy the Python OOP node template into `robot_news_station.py` and rename the class to `RobotNewsStationNode` and the node name to `"robot_news_station"`.

#### **CREATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/robot_news_station.py`

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node


class RobotNewsStationNode(Node):
    def __init__(self):
        super().__init__("robot_news_station")


def main(args=None):
    rclpy.init(args=args)
    node = RobotNewsStationNode()
    rclpy.spin(node)
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

### 2. Inspect the `String` Interface & Add Dependency

Every topic needs a name and a message type. Inspect the pre-installed `String` message from `example_interfaces`:

```bash
ros2 interface show example_interfaces/msg/String
```

**Expected output:**

```text
# This is an example message of using a primitive datatype, string.
# If you want to test with this that's fine, but if you are deploying
# it into a real system you should probably use a more semantically
# meaningful message type.

string data
```

The message has a single field named `data` of type `string`. Because `robot_news_station.py` will import from `example_interfaces`, add `<depend>example_interfaces</depend>` to `package.xml`.

#### **UPDATED** `~/ros2_ws/src/my_py_pkg/package.xml`

```xml
  <depend>rclpy</depend>
  <depend>example_interfaces</depend>
```

### 3. Add the Publisher, Timer & Startup Log

Import `String` from `example_interfaces.msg`, create a publisher on `"robot_news"` with a queue size (buffer) of `10`, add a `publish_news` method, trigger it every `0.5` seconds (2 Hz) with `create_timer`, and log a startup message at the end of `__init__`.

#### **UPDATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/robot_news_station.py`

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from example_interfaces.msg import String


class RobotNewsStationNode(Node):
    def __init__(self):
        super().__init__("robot_news_station")
        self.publisher_ = self.create_publisher(String, "robot_news", 10)
        self.timer_ = self.create_timer(0.5, self.publish_news)
        self.get_logger().info("Robot News Station has been started.")

    def publish_news(self):
        msg = String()
        msg.data = "Hello"
        self.publisher_.publish(msg)


def main(args=None):
    rclpy.init(args=args)
    node = RobotNewsStationNode()
    rclpy.spin(node)
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

Register the `robot_news_station` executable in `setup.py`:

#### **UPDATED** `~/ros2_ws/src/my_py_pkg/setup.py`

```python
    entry_points={
        'console_scripts': [
            "py_node = my_py_pkg.my_first_node:main",
            "robot_news_station = my_py_pkg.robot_news_station:main"
        ],
    },
```

### 4. Build, Run & Verify Output with ROS 2 CLI

Build `my_py_pkg` with `--symlink-install` and source the workspace:

```bash
cd ~/ros2_ws
colcon build --packages-select my_py_pkg --symlink-install
source install/setup.bash
```

In **Terminal 1**, start the publisher node:

```bash
ros2 run my_py_pkg robot_news_station
```

**Expected output (Terminal 1):**

```text
[INFO] [1700000000.123456789] [robot_news_station]: Robot News Station has been started.
```

In **Terminal 2**, inspect the active node, topic list, and live messages using `ros2 topic echo`:

```bash
ros2 node list
ros2 node info /robot_news_station
ros2 topic list
ros2 topic echo /robot_news
```

**Expected output (Terminal 2 — `ros2 topic echo /robot_news`):**

```text
data: Hello
---
data: Hello
---
```

> Notice that ROS 2 automatically prepends `/` to `"robot_news"` at runtime (`/robot_news`). If you stop Terminal 1 (`Ctrl + C`), `ros2 topic echo` stops printing immediately.

### 5. Add a `robot_name_` Attribute (Final Code)

Replace the hardcoded `"Hello"` string with an instance attribute `self.robot_name_ = "C3PO"` and construct the news broadcast message.

#### **UPDATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/robot_news_station.py`

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from example_interfaces.msg import String

class RobotNewsStationNode(Node):
    def __init__(self):
        super().__init__("robot_news_station")
        self.robot_name_ = "C3PO"
        self.publisher_ = self.create_publisher(String, "robot_news", 10)
        self.timer_ = self.create_timer(0.5, self.publish_news)
        self.get_logger().info("Robot News Station has been started.")

    def publish_news(self):
        msg = String()
        msg.data = "Hi, this is " + self.robot_name_ + " from the robot news station."
        self.publisher_.publish(msg)


def main(args=None):
    rclpy.init(args=args)
    node = RobotNewsStationNode()
    rclpy.spin(node)
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

Because `my_py_pkg` was built with `--symlink-install`, re-run directly without rebuilding and verify with `ros2 topic echo`:

```bash
# Terminal 1
ros2 run my_py_pkg robot_news_station

# Terminal 2
ros2 topic echo /robot_news
```

**Expected output (Terminal 2):**

```text
data: Hi, this is C3PO from the robot news station.
---
data: Hi, this is C3PO from the robot news station.
---
```

Stop both terminals with `Ctrl + C`.

---

## Write a Python Subscriber

Now create a `smartphone` node in `my_py_pkg` that subscribes to `/robot_news` and prints incoming messages.

### 1. Create the File & Write the Subscriber Node

Create `smartphone.py` and make it executable:

```bash
cd ~/ros2_ws/src/my_py_pkg/my_py_pkg
touch smartphone.py
chmod +x smartphone.py
```

A subscriber does not control when messages arrive, so we register a callback (`self.callback_robot_news`) inside `self.create_subscription(...)` using the exact same message type (`String`) and topic name (`"robot_news"`). Prefixing subscriber callbacks with `callback_` helps distinguish them from regular methods.

#### **CREATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/smartphone.py`

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from example_interfaces.msg import String

class SmartphoneNode(Node):
    def __init__(self):
        super().__init__("smartphone")
        self.subscriber_ = self.create_subscription(
            String, "robot_news", self.callback_robot_news, 10)
        self.get_logger().info("Smartphone has been started.")

    def callback_robot_news(self, msg: String):
        self.get_logger().info(msg.data)


def main(args=None):
    rclpy.init(args=args)
    node = SmartphoneNode()
    rclpy.spin(node)
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

> `example_interfaces` is already listed in `~/ros2_ws/src/my_py_pkg/package.xml`, so no dependency edit is needed.

### 2. Register in `setup.py`, Build & Test Communication

Add the `smartphone` entry point to `setup.py`:

#### **UPDATED** `~/ros2_ws/src/my_py_pkg/setup.py`

```python
    entry_points={
        'console_scripts': [
            "py_node = my_py_pkg.my_first_node:main",
            "robot_news_station = my_py_pkg.robot_news_station:main",
            "smartphone = my_py_pkg.smartphone:main"
        ],
    },
```

Build with `--symlink-install` (required once whenever a new executable is added) and source the workspace:

```bash
cd ~/ros2_ws
colcon build --packages-select my_py_pkg --symlink-install
source install/setup.bash
```

In **Terminal 1**, start the subscriber first—it starts and waits quietly because no publisher is active yet:

```bash
ros2 run my_py_pkg smartphone
```

**Expected output (Terminal 1, before publisher starts):**

```text
[INFO] [1700000000.123456789] [smartphone]: Smartphone has been started.
```

In **Terminal 2**, start the publisher:

```bash
ros2 run my_py_pkg robot_news_station
```

**Expected output (Terminal 1, once publisher starts):**

```text
[INFO] [1700000005.123456789] [smartphone]: Hi, this is C3PO from the robot news station.
[INFO] [1700000005.623456789] [smartphone]: Hi, this is C3PO from the robot news station.
```

Stopping Terminal 2 (`Ctrl + C`) pauses messages in Terminal 1; restarting Terminal 2 resumes them immediately. Stop both terminals with `Ctrl + C`.

---

## Write a C++ Publisher

Implement the same `robot_news_station` publisher in `my_cpp_pkg` to see the `rclcpp` equivalent and test cross-language communication with the Python subscriber.

### 1. Create `robot_news_station.cpp`

Create the file inside `~/ros2_ws/src/my_cpp_pkg/src/`:

```bash
cd ~/ros2_ws/src/my_cpp_pkg/src
touch robot_news_station.cpp
```

Start from `template_cpp_node.cpp`, include `"example_interfaces/msg/string.hpp"` (lowercase filename), declare a `rclcpp::Publisher<example_interfaces::msg::String>::SharedPtr`, and use `using namespace std::chrono_literals;` so `0.5s` can be passed directly to `create_wall_timer`.

#### **CREATED** `~/ros2_ws/src/my_cpp_pkg/src/robot_news_station.cpp`

```cpp
#include "rclcpp/rclcpp.hpp"
#include "example_interfaces/msg/string.hpp"

using namespace std::chrono_literals;

class RobotNewsStationNode : public rclcpp::Node
{
public:
    RobotNewsStationNode() : Node("robot_news_station"), robot_name_("R2D2")
    {
        publisher_ = this->create_publisher<example_interfaces::msg::String>("robot_news", 10);
        timer_ = this->create_wall_timer(0.5s, std::bind(&RobotNewsStationNode::publishNews, this));
        RCLCPP_INFO(this->get_logger(), "Robot News Station has been started");
    }

private:
    void publishNews()
    {
        auto msg = example_interfaces::msg::String();
        msg.data = std::string("Hi, this is ") + robot_name_ + std::string(" from the robot news station.");
        publisher_->publish(msg);
    }

    std::string robot_name_;
    rclcpp::Publisher<example_interfaces::msg::String>::SharedPtr publisher_;
    rclcpp::TimerBase::SharedPtr timer_;
};

int main(int argc, char **argv)
{
    rclcpp::init(argc, argv);
    auto node = std::make_shared<RobotNewsStationNode>();
    rclcpp::spin(node);
    rclcpp::shutdown();
    return 0;
}
```

### 2. Update `package.xml` & `CMakeLists.txt`

Add `example_interfaces` to `my_cpp_pkg/package.xml`:

#### **UPDATED** `~/ros2_ws/src/my_cpp_pkg/package.xml`

```xml
  <depend>rclcpp</depend>
  <depend>example_interfaces</depend>
```

Find `example_interfaces`, register the `robot_news_station` executable, link its dependencies, and add it to `install(TARGETS ...)` in `CMakeLists.txt`:

#### **UPDATED** `~/ros2_ws/src/my_cpp_pkg/CMakeLists.txt`

```cmake
cmake_minimum_required(VERSION 3.8)
project(my_cpp_pkg)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

# find dependencies
find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(example_interfaces REQUIRED)

add_executable(cpp_node src/my_first_node.cpp)
ament_target_dependencies(cpp_node rclcpp)

add_executable(robot_news_station src/robot_news_station.cpp)
ament_target_dependencies(robot_news_station rclcpp example_interfaces)

install(TARGETS
  cpp_node
  robot_news_station
  DESTINATION lib/${PROJECT_NAME}
)

ament_package()
```

### 3. Build & Test Cross-Language Communication

Compile `my_cpp_pkg` and source the workspace:

```bash
cd ~/ros2_ws
colcon build --packages-select my_cpp_pkg
source install/setup.bash
```

In **Terminal 1**, start the C++ publisher:

```bash
ros2 run my_cpp_pkg robot_news_station
```

**Expected output (Terminal 1):**

```text
[INFO] [1700000000.123456789] [robot_news_station]: Robot News Station has been started
```

In **Terminal 2**, inspect the topic or launch the **Python** subscriber (`my_py_pkg smartphone`) to confirm cross-language interoperability:

```bash
# Option A: CLI echo
ros2 topic echo /robot_news

# Option B: Python subscriber receiving from the C++ publisher
ros2 run my_py_pkg smartphone
```

**Expected output (Terminal 2 — Python `smartphone`):**

```text
[INFO] [1700000000.125000000] [smartphone]: Smartphone has been started.
[INFO] [1700000000.625000000] [smartphone]: Hi, this is R2D2 from the robot news station.
[INFO] [1700000001.125000000] [smartphone]: Hi, this is R2D2 from the robot news station.
```

Stop both terminals with `Ctrl + C`.

---

## Write a C++ Subscriber

Now write the C++ `smartphone` subscriber in `my_cpp_pkg` to complete the C++ pair.

### 1. Create `smartphone.cpp`

```bash
cd ~/ros2_ws/src/my_cpp_pkg/src
touch smartphone.cpp
```

Notice two key `rclcpp` details for subscriptions:

- The callback takes `const example_interfaces::msg::String::SharedPtr msg` and uses `->` (`msg->data.c_str()`) to pass a C-style string to `RCLCPP_INFO`.
- `std::bind` requires placeholder `_1` (via `using namespace std::placeholders;`) because the callback accepts one argument.

#### **CREATED** `~/ros2_ws/src/my_cpp_pkg/src/smartphone.cpp`

```cpp
#include "rclcpp/rclcpp.hpp"
#include "example_interfaces/msg/string.hpp"

using namespace std::placeholders;

class SmartphoneNode : public rclcpp::Node
{
public:
    SmartphoneNode() : Node("smartphone")
    {
        subscriber_ = this->create_subscription<example_interfaces::msg::String>(
            "robot_news", 10,
            std::bind(&SmartphoneNode::callbackRobotNews, this, _1));
        RCLCPP_INFO(this->get_logger(), "Smartphone has been started.");
    }

private:
    void callbackRobotNews(const example_interfaces::msg::String::SharedPtr msg)
    {
        RCLCPP_INFO(this->get_logger(), "%s", msg->data.c_str());
    }

    rclcpp::Subscription<example_interfaces::msg::String>::SharedPtr subscriber_;
};

int main(int argc, char **argv)
{
    rclcpp::init(argc, argv);
    auto node = std::make_shared<SmartphoneNode>();
    rclcpp::spin(node);
    rclcpp::shutdown();
    return 0;
}
```

### 2. Update `CMakeLists.txt`, Build & Test

`example_interfaces` is already in `package.xml` and `find_package(...)`, so add the `smartphone` executable and install target to `CMakeLists.txt`:

#### **UPDATED** `~/ros2_ws/src/my_cpp_pkg/CMakeLists.txt`

```cmake
add_executable(smartphone src/smartphone.cpp)
ament_target_dependencies(smartphone rclcpp example_interfaces)

install(TARGETS
  cpp_node
  robot_news_station
  smartphone
  DESTINATION lib/${PROJECT_NAME}
)
```

Build and source:

```bash
cd ~/ros2_ws
colcon build --packages-select my_cpp_pkg
source install/setup.bash
```

In **Terminal 1**, start the C++ subscriber and check `ros2 node info` in **Terminal 2**:

```bash
# Terminal 1
ros2 run my_cpp_pkg smartphone

# Terminal 2
ros2 node info /smartphone
```

**Expected output (Terminal 2):**

```text
/smartphone
  Subscribers:
    /parameter_events: rcl_interfaces/msg/ParameterEvent
    /robot_news: example_interfaces/msg/String
  Publishers:
    /parameter_events: rcl_interfaces/msg/ParameterEvent
    /rosout: rcl_interfaces/msg/Log
```

Now run either the C++ publisher (`ros2 run my_cpp_pkg robot_news_station`) or the Python publisher (`ros2 run my_py_pkg robot_news_station`) in **Terminal 2**—the C++ subscriber receives messages identically from either one (`R2D2` or `C3PO`). Stop all nodes with `Ctrl + C`.

---

## Introspecting Topics with ROS 2 CLI

Start the publisher in **Terminal 1** so we have an active topic to inspect:

```bash
ros2 run my_py_pkg robot_news_station
```

Run the following `ros2 topic` commands in **Terminal 2** (keep Terminal 1 running throughout).

| Command                                             | Purpose                                                        |
| --------------------------------------------------- | -------------------------------------------------------------- |
| `ros2 topic list`                                   | List all currently active topics (with ≥ 1 pub or sub)         |
| `ros2 topic info /robot_news`                       | Show topic message type, publisher count, and subscriber count |
| `ros2 topic echo /robot_news`                       | Print live messages received on the topic                      |
| `ros2 interface show example_interfaces/msg/String` | Inspect the fields inside a message interface                  |
| `ros2 topic hz /robot_news`                         | Measure average publishing rate (Hz)                           |
| `ros2 topic bw /robot_news`                         | Measure average bandwidth usage (B/s)                          |
| `ros2 topic pub -r <rate> <topic> <type> <yaml>`    | Publish messages directly from the terminal                    |

### 1. List & Inspect Topic Metadata

```bash
ros2 topic list
```

**Expected output:**

```text
/parameter_events
/robot_news
/rosout
```

> `/parameter_events` and `/rosout` (used for node parameters and `get_logger()` logs) appear whenever at least one node is running. `/robot_news` disappears as soon as all publishers and subscribers using it shut down.

Inspect the topic type and endpoint counts:

```bash
ros2 topic info /robot_news
```

**Expected output:**

```text
Type: example_interfaces/msg/String
Publisher count: 1
Subscription count: 0
```

Running `ros2 topic echo /robot_news` in another terminal acts as a temporary subscriber (`Subscription count` increases to `1` while `echo` is active).

### 2. Measure Publishing Rate (`hz`) & Bandwidth (`bw`)

```bash
ros2 topic hz /robot_news
```

**Expected output:**

```text
average rate: 2.000
	min: 0.499s max: 0.501s std dev: 0.00045s window: 4
```

`2.000` Hz matches our `0.5` s timer (`1 / 0.5 = 2` messages/s). Press `Ctrl + C`, then check bandwidth:

```bash
ros2 topic bw /robot_news
```

**Expected output:**

```text
Subscribed to [/robot_news]
average: 118B/s
	mean: 59.00B min: 59.00B max: 59.00B window: 4
```

### 3. Publish from the Terminal (`ros2 topic pub`)

You can publish simple messages directly from the terminal in **Terminal 2** at 5 Hz (`-r 5`) using YAML syntax inside double quotes:

```bash
ros2 topic pub -r 5 /robot_news example_interfaces/msg/String "{data: 'Hello from the terminal'}"
```

If you run `ros2 topic echo /robot_news` in **Terminal 3**, you will see interleaved messages from both `robot_news_station` and `ros2 topic pub`. Stop all terminals with `Ctrl + C`.

---

## Remapping Topics at Runtime

Just as `__node:=<new_name>` overrides a node name without recompiling, `-r <old_topic>:=<new_topic>` overrides any topic name passed to `create_publisher` or `create_subscription`.

> Pass `--ros-args` **only once** per `ros2 run` command, followed by one `-r` flag per remapping.

### 1. Remap Both the Node Name and Topic Name

Start `robot_news_station` with node name `my_station` and topic `abc`:

```bash
# Terminal 1
ros2 run my_py_pkg robot_news_station --ros-args -r __node:=my_station -r robot_news:=abc
```

Verify in **Terminal 2**:

```bash
ros2 node list
ros2 topic list
```

**Expected output:**

```text
/my_station

/abc
/parameter_events
/rosout
```

### 2. Match a Subscriber by Remapping Its Topic

Running `ros2 run my_py_pkg smartphone` without remapping receives nothing because it listens on `/robot_news`, while `/my_station` publishes on `/abc`. Remap the subscriber's topic to match:

```bash
# Terminal 2
ros2 run my_py_pkg smartphone --ros-args -r robot_news:=abc
```

**Expected output (Terminal 2):**

```text
[INFO] [1700000000.123456789] [smartphone]: Smartphone has been started.
[INFO] [1700000000.500000000] [smartphone]: Hi, this is C3PO from the robot news station.
```

Stop both nodes with `Ctrl + C`.

---

## Monitoring Topics with `rqt_graph`

Use `rqt_graph` to visualize multi-publisher, multi-subscriber, and multi-topic pipelines in real time.

### 1. Start `rqt_graph` & Build a Many-to-Many Graph

Launch `rqt_graph` in **Terminal 1**, select **Nodes/Topics (all)** from the top-left dropdown, and uncheck **Dead sinks** and **Leaf topics** so every active topic box remains visible:

```bash
# Terminal 1
rqt_graph
```

Start three publishers on `/robot_news` (remapping node names so each is unique) and two subscribers:

```bash
# Terminal 2: C++ publisher (/robot_news_station)
ros2 run my_cpp_pkg robot_news_station

# Terminal 3: Python subscriber (/smartphone)
ros2 run my_py_pkg smartphone

# Terminal 4: Second publisher (/station_2)
ros2 run my_py_pkg robot_news_station --ros-args -r __node:=station_2

# Terminal 5: Third publisher (/station_3)
ros2 run my_py_pkg robot_news_station --ros-args -r __node:=station_3

# Terminal 6: Second subscriber (/smartphone_2)
ros2 run my_cpp_pkg smartphone --ros-args -r __node:=smartphone_2
```

Click **Refresh** in `rqt_graph`—`/robot_news_station`, `/station_2`, and `/station_3` all feed into `/robot_news`, and both `/smartphone` and `/smartphone_2` receive messages from all three publishers.

### 2. Add an Isolated Second Topic (`/my_news`)

Start a fourth publisher and a third subscriber remapped to `/my_news`:

```bash
# Terminal 7: Publisher on /my_news
ros2 run my_py_pkg robot_news_station --ros-args -r __node:=station_4 -r robot_news:=my_news

# Terminal 8: Subscriber on /my_news
ros2 run my_py_pkg smartphone --ros-args -r __node:=smartphone_3 -r robot_news:=my_news
```

Refresh `rqt_graph`: `/station_4` → `/my_news` → `/smartphone_3` appears as a completely separate communication channel from `/robot_news`. Stop all nodes with `Ctrl + C`.

---

## Experimenting with Topics in `turtlesim`

Combine `rqt_graph`, `ros2 node`, `ros2 topic`, and `ros2 interface` to reverse-engineer and control `turtlesim`.

### 1. Discover the Control Topic & Message Structure

Launch the simulator and keyboard teleop in separate terminals:

```bash
# Terminal 1
ros2 run turtlesim turtlesim_node

# Terminal 2
ros2 run turtlesim turtle_teleop_key
```

In **Terminal 3**, inspect `rqt_graph` (with **Nodes/Topics (all)**) or query the CLI:

```bash
ros2 node list
ros2 node info /turtlesim
ros2 topic info /turtle1/cmd_vel
```

**Expected output (`ros2 topic info /turtle1/cmd_vel`):**

```text
Type: geometry_msgs/msg/Twist
Publisher count: 1
Subscription count: 1
```

Inspect the `geometry_msgs/msg/Twist` message definition:

```bash
ros2 interface show geometry_msgs/msg/Twist
```

**Expected output:**

```text
# This expresses velocity in free space broken into its linear and angular parts.

Vector3  linear
	float64 x
	float64 y
	float64 z
Vector3  angular
	float64 x
	float64 y
	float64 z
```

### 2. Drive the Turtle in a Circle via `ros2 topic pub`

In a 2D plane (`turtlesim`), `linear.x` controls forward/backward speed and `angular.z` controls rotation around the vertical axis (omitted fields default to `0.0`). Stop `turtle_teleop_key` (`Ctrl + C` in Terminal 2) and publish a constant `Twist` command at 2 Hz from **Terminal 2**:

```bash
ros2 topic pub -r 2 /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 1.0}, angular: {z: 1.0}}"
```

The turtle immediately begins driving in a continuous circle. Press `Ctrl + C` in both terminals to stop.

---

## Activity: Number Publisher & Counter Pipeline

Build the two-node, two-topic data pipeline shown below—first in Python (incrementally), and then review the equivalent C++ implementation.

![Number Publisher and Counter Pipeline](images/subs-pubs-activity.png "Number Publisher and Counter Pipeline")

- `/number_publisher` publishes a constant integer (`2`) every `1.0` second on `/number` (`example_interfaces/msg/Int64`).
- `/number_counter` subscribes to `/number`, adds each received value to a running `counter_`, and publishes the updated total on `/number_count` (`example_interfaces/msg/Int64`).

### 1. Inspect `Int64` & Build `number_publisher.py` (Step 1)

Check the `Int64` message definition:

```bash
ros2 interface show example_interfaces/msg/Int64
```

**Expected output:**

```text
int64 data
```

Create `number_publisher.py` and make it executable:

```bash
cd ~/ros2_ws/src/my_py_pkg/my_py_pkg
touch number_publisher.py
chmod +x number_publisher.py
```

#### **CREATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/number_publisher.py`

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from example_interfaces.msg import Int64

class NumberPublisherNode(Node):
    def __init__(self):
        super().__init__("number_publisher")
        self.number_ = 2
        self.number_publisher_ = self.create_publisher(Int64, "number", 10)
        self.number_timer_ = self.create_timer(1.0, self.publish_number)
        self.get_logger().info("Number publisher has been started.")

    def publish_number(self):
        msg = Int64()
        msg.data = self.number_
        self.number_publisher_.publish(msg)


def main(args=None):
    rclpy.init(args=args)
    node = NumberPublisherNode()
    rclpy.spin(node)
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

Add `number_publisher` to `setup.py`, build with `--symlink-install`, and validate `/number` before writing the subscriber:

#### **UPDATED** `~/ros2_ws/src/my_py_pkg/setup.py`

```python
    entry_points={
        'console_scripts': [
            "py_node = my_py_pkg.my_first_node:main",
            "robot_news_station = my_py_pkg.robot_news_station:main",
            "smartphone = my_py_pkg.smartphone:main",
            "number_publisher = my_py_pkg.number_publisher:main"
        ],
    },
```

```bash
cd ~/ros2_ws
colcon build --packages-select my_py_pkg --symlink-install
source install/setup.bash
```

```bash
# Terminal 1
ros2 run my_py_pkg number_publisher

# Terminal 2
ros2 topic list
ros2 topic echo /number
```

**Expected output (Terminal 2):**

```text
data: 2
---
data: 2
---
```

### 2. Build & Verify `number_counter.py` Incrementally (Step 2)

Create `number_counter.py` and make it executable:

```bash
cd ~/ros2_ws/src/my_py_pkg/my_py_pkg
touch number_counter.py
chmod +x number_counter.py
```

First verify the subscriber alone by logging incoming values (converting `msg.data` with `str(msg.data)`—passing a raw `int` to `get_logger().info(...)` raises a `TypeError`):

#### **CREATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/number_counter.py`

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from example_interfaces.msg import Int64

class NumberCounterNode(Node):
    def __init__(self):
        super().__init__("number_counter")
        self.number_subscriber_ = self.create_subscription(
            Int64, "number", self.callback_number, 10)
        self.get_logger().info("Number Counter has been started.")

    def callback_number(self, msg: Int64):
        self.get_logger().info(str(msg.data))


def main(args=None):
    rclpy.init(args=args)
    node = NumberCounterNode()
    rclpy.spin(node)
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

Register `number_counter` in `setup.py`, build once with `--symlink-install`, source, and verify `2` is printed every second while `number_publisher` runs:

#### **UPDATED** `~/ros2_ws/src/my_py_pkg/setup.py`

```python
    entry_points={
        'console_scripts': [
            "py_node = my_py_pkg.my_first_node:main",
            "robot_news_station = my_py_pkg.robot_news_station:main",
            "smartphone = my_py_pkg.smartphone:main",
            "number_publisher = my_py_pkg.number_publisher:main",
            "number_counter = my_py_pkg.number_counter:main"
        ],
    },
```

```bash
cd ~/ros2_ws
colcon build --packages-select my_py_pkg --symlink-install
source install/setup.bash
ros2 run my_py_pkg number_counter
```

**Expected output (with `number_publisher` running in Terminal 1):**

```text
[INFO] [1700000000.123456789] [number_counter]: Number Counter has been started.
[INFO] [1700000001.123456789] [number_counter]: 2
[INFO] [1700000002.123456789] [number_counter]: 2
```

Now update `number_counter.py` to accumulate `self.counter_` and publish it onto `"number_count"` directly from `callback_number` (no timer needed—publishing is driven by incoming `/number` messages):

#### **UPDATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/number_counter.py`

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from example_interfaces.msg import Int64

class NumberCounterNode(Node):
    def __init__(self):
        super().__init__("number_counter")
        self.counter_ = 0
        self.number_count_publisher_ = self.create_publisher(
            Int64, "number_count", 10)
        self.number_subscriber_ = self.create_subscription(
            Int64, "number", self.callback_number, 10)
        self.get_logger().info("Number Counter has been started.")

    def callback_number(self, msg: Int64):
        self.counter_ += msg.data
        new_msg = Int64()
        new_msg.data = self.counter_
        self.number_count_publisher_.publish(new_msg)


def main(args=None):
    rclpy.init(args=args)
    node = NumberCounterNode()
    rclpy.spin(node)
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

Re-run `number_counter` (no rebuild required with `--symlink-install`), inspect `/number_count` in **Terminal 3**, and verify the graph in `rqt_graph`:

```bash
# Terminal 1
ros2 run my_py_pkg number_publisher

# Terminal 2
ros2 run my_py_pkg number_counter

# Terminal 3
ros2 topic echo /number_count
```

**Expected output (Terminal 3):**

```text
data: 2
---
data: 4
---
data: 6
---
```

Launch `rqt_graph` (**Nodes/Topics (all)**, uncheck **Dead sinks** and **Leaf topics**) to confirm the pipeline matches `/number_publisher` → `/number` → `/number_counter` → `/number_count`.

### 3. Complete C++ Solution (`my_cpp_pkg`)

Below are the equivalent C++ nodes (`number_publisher.cpp`, `number_counter.cpp`) and `CMakeLists.txt` entries.

#### **CREATED** `~/ros2_ws/src/my_cpp_pkg/src/number_publisher.cpp`

```cpp
#include "rclcpp/rclcpp.hpp"
#include "example_interfaces/msg/int64.hpp"

using namespace std::chrono_literals;

class NumberPublisherNode : public rclcpp::Node
{
public:
    NumberPublisherNode() : Node("number_publisher"), number_(2)
    {
        number_publisher_ = this->create_publisher<example_interfaces::msg::Int64>("number", 10);
        number_timer_ = this->create_wall_timer(1s,
                                                std::bind(&NumberPublisherNode::publishNumber, this));
        RCLCPP_INFO(this->get_logger(), "Number publisher has been started.");
    }

private:
    void publishNumber()
    {
        auto msg = example_interfaces::msg::Int64();
        msg.data = number_;
        number_publisher_->publish(msg);
    }

    int number_;
    rclcpp::Publisher<example_interfaces::msg::Int64>::SharedPtr number_publisher_;
    rclcpp::TimerBase::SharedPtr number_timer_;
};

int main(int argc, char **argv)
{
    rclcpp::init(argc, argv);
    auto node = std::make_shared<NumberPublisherNode>();
    rclcpp::spin(node);
    rclcpp::shutdown();
    return 0;
}
```

#### **CREATED** `~/ros2_ws/src/my_cpp_pkg/src/number_counter.cpp`

```cpp
#include "rclcpp/rclcpp.hpp"
#include "example_interfaces/msg/int64.hpp"

using namespace std::placeholders;

class NumberCounterNode : public rclcpp::Node
{
public:
    NumberCounterNode() : Node("number_counter"), counter_(0)
    {
        counter_publisher_ = this->create_publisher<example_interfaces::msg::Int64>("number_count", 10);
        number_subscriber_ = this->create_subscription<example_interfaces::msg::Int64>(
            "number", 10, std::bind(&NumberCounterNode::callbackNumber, this, _1));
    }

private:
    void callbackNumber(const example_interfaces::msg::Int64::SharedPtr msg)
    {
        counter_ += msg->data;
        auto newMsg = example_interfaces::msg::Int64();
        newMsg.data = counter_;
        counter_publisher_->publish(newMsg);
    }

    int counter_;
    rclcpp::Publisher<example_interfaces::msg::Int64>::SharedPtr counter_publisher_;
    rclcpp::Subscription<example_interfaces::msg::Int64>::SharedPtr number_subscriber_;
};

int main(int argc, char **argv)
{
    rclcpp::init(argc, argv);
    auto node = std::make_shared<NumberCounterNode>();
    rclcpp::spin(node);
    rclcpp::shutdown();
    return 0;
}
```

#### **UPDATED** `~/ros2_ws/src/my_cpp_pkg/CMakeLists.txt`

```cmake
add_executable(number_publisher src/number_publisher.cpp)
ament_target_dependencies(number_publisher rclcpp example_interfaces)

add_executable(number_counter src/number_counter.cpp)
ament_target_dependencies(number_counter rclcpp example_interfaces)

install(TARGETS
  cpp_node
  robot_news_station
  smartphone
  number_publisher
  number_counter
  DESTINATION lib/${PROJECT_NAME}
)
```

Build and test the C++ pipeline (or mix C++ and Python nodes):

```bash
cd ~/ros2_ws
colcon build --packages-select my_cpp_pkg
source install/setup.bash
```

```bash
# Terminal 1
ros2 run my_cpp_pkg number_publisher

# Terminal 2
ros2 run my_cpp_pkg number_counter

# Terminal 3
ros2 topic echo /number_count
```

Stop all nodes with `Ctrl + C`.

---

## Recording & Replaying Topic Data with `ros2 bag`

`ros2 bag` records live topic streams to disk and replays them later with exact timing—ideal for debugging field tests (e.g., rainy outdoor sensor data) offline without needing the robot running.

### 1. Record a Topic

Start `number_publisher` (**Terminal 1**) and `number_counter` (**Terminal 2**), then create a dedicated `~/bags` directory in **Terminal 3** and record `/number_count`:

```bash
mkdir -p ~/bags && cd ~/bags
ros2 bag record /number_count
```

Let it record for several seconds, then stop with `Ctrl + C`. Inspect the generated folder:

```bash
ls
ls rosbag2_*
```

Each bag directory contains a `metadata.yaml` file (duration, start time, topic names/types, message count) and a database file holding the recorded messages.

Use `-o <name>` to give the bag a custom folder name, list multiple topics to record them together, or pass `-a` to record all active topics:

```bash
# Record /number_count into ~/bags/test
ros2 bag record -o test /number_count

# Record multiple specific topics into ~/bags/test2
ros2 bag record -o test2 /number_count /number

# Record all active topics into ~/bags/test3
ros2 bag record -a -o test3
```

> `ros2 bag record -o <name>` fails if a folder with that name already exists—use a new name (e.g., `test1`, `test2`) for each recording.

### 2. Inspect Bag Metadata (`ros2 bag info`)

View bag details cleanly without opening `metadata.yaml` manually:

```bash
ros2 bag info test2
```

**Expected output:**

```text
Files:             test2_0.mcap
Bag size:          ...
Storage id:        mcap
Duration:          8.00s
...
Messages:          18
Topic information: Topic: /number_count | Type: example_interfaces/msg/Int64 | Count: 9 | ...
                   Topic: /number | Type: example_interfaces/msg/Int64 | Count: 9 | ...
```

### 3. Replay Recorded Data (`ros2 bag play`)

Stop `number_publisher` and `number_counter` (`Ctrl + C` in Terminals 1 and 2) so no live nodes are publishing. Then echo `/number_count` in **Terminal 1** and replay your bag in **Terminal 2**:

```bash
# Terminal 1
ros2 topic echo /number_count

# Terminal 2
cd ~/bags
ros2 bag play test
```

**Expected output (Terminal 1):**

```text
data: 180
---
data: 182
---
data: 184
---
```

`ros2 bag play` reproduces the exact values and timing captured during the original recording session and exits automatically once playback completes.
