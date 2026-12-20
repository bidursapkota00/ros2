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

Open a split-pane terminal (e.g., **Terminator**) to run nodes alongside inspection commands. First check `ros2 node list` with nothing running:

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

3. Stop the node (`Ctrl + C`), make a small edit to `my_first_node.py` (e.g., change `"Hello "` to `"Hello there "` and save), then re-run **without** running `colcon build`:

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

> - `--symlink-install` only works for **Python** code (C++ always requires recompilation) and only after a node has been registered and built at least once.
> - Use `--symlink-install` only during active development—build normally without it for production deployments, or if you encounter unexpected import/caching issues.

_(Revert `my_first_node.py` back to `"Hello "` when done testing.)_

---

## Visualizing the Node Graph with `rqt_graph`

**`rqt`** is ROS 2's GUI introspection suite (launch `rqt` and open **Plugins → Introspection → Node Graph**), or launch the node graph directly with `rqt_graph`.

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

Press arrow keys in **Terminal 4** to verify the turtle moves in the `/donatello` window, then click **Refresh** in `rqt_graph` (with **Nodes only** selected). Your layout order may vary slightly, but all four nodes and the `/teleop_turtle` → `/donatello` connections (`/turtle1/cmd_vel` and rotation action feedback/status) will match the target graph.
