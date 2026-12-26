# ROS 2 Guide

![Bidur Sapkota](https://www.bidursapkota.com.np/images/gravatar.webp "Bidur Sapkota - Developer")&nbsp;[Bidur Sapkota](https://www.bidursapkota.com.np/)

![ROS 2 Guide by Bidur Sapkota](images/ros-1200.webp "ROS 2 Guide - Blog by Bidur Sapkota")

## Table of Contents

1. [ROS 2 Setup & Installation](#ros-2-setup--installation)
2. [Workspaces, Packages & ROS 2 Nodes](#workspaces-packages--ros-2-nodes)
3. [ROS 2 Node CLI, Remapping & Visualization](#ros-2-node-cli-remapping--visualization)
4. [ROS 2 Topics, Pub/Sub & Bags](#ros-2-topics-pubsub--bags)
5. [ROS 2 Services](#ros-2-services)
6. [Custom ROS 2 Interfaces](#custom-ros-2-interfaces)
7. [ROS 2 Parameters](#ros-2-parameters)
8. [ROS 2 Launch Files](#ros-2-launch-files)
9. [Turtlesim "Catch Them All" Project](#turtlesim-catch-them-all-project)

---

## ROS 2 Setup & Installation

ROS 2 (Robot Operating System 2) is an open-source robotics middleware and framework—the successor to ROS 1—designed to build modular, scalable, and reusable robot software.

#### Capabilities

| Concept                  | Description                                                                                                           |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------- |
| Modularity (Nodes)       | Split robot software into independent subprograms called nodes (e.g., camera, hardware driver, joystick, navigation). |
| Communication Tools      | Standard pub/sub topics, request/response services, actions, and parameters connect nodes seamlessly.                 |
| Don't Reinvent the Wheel | Plug-and-play libraries for kinematics, path planning, SLAM, and visualization save months of development time.       |
| Language Agnostic        | Write performance-critical nodes in C++ and high-level logic in Python within the same application.                   |
| Open-Source Ecosystem    | Active community, standardized tooling, and hardware drivers reusable across different robot platforms.               |

#### When to Use ROS 2

- **Simple tasks** (e.g., opening a door with a servo on a motion trigger): A single script or microcontroller firmware is enough.
- **Multi-component robots** (e.g., mobile robot with GPS, camera, lidar, motor drivers, and navigation): Use ROS 2 to separate subsystems into independent nodes and standardize communication between them.

---

### Choosing a ROS 2 Distribution & OS

ROS 2 releases follow an alphabetical naming scheme with a new distribution released every year around May 23. Releases alternate between LTS (Long-Term Support, 5 years) and Non-LTS (1.5 years).

#### Recent ROS 2 Distributions

| Distribution                | Release Date | EOL Date | Support Type        | Target Ubuntu |
| --------------------------- | ------------ | -------- | ------------------- | ------------- |
| Humble Hawksbill (`humble`) | May 23, 2022 | May 2027 | LTS (5 years)       | Ubuntu 22.04  |
| Iron Irwini (`iron`)        | May 23, 2023 | Dec 2024 | Non-LTS (1.5 years) | Ubuntu 22.04  |
| Jazzy Jalisco (`jazzy`)     | May 23, 2024 | May 2029 | LTS (5 years)       | Ubuntu 24.04  |
| Kilted Kaiju (`kilted`)     | May 23, 2025 | Nov 2026 | Non-LTS (1.5 years) | Ubuntu 24.04  |
| Lyrical Luth (`lyrical`)    | May 22, 2026 | May 2031 | LTS (5 years)       | Ubuntu 26.04  |

> Stick to an LTS distribution (such as ROS 2 Jazzy) that has been out for at least a few months so core packages, community drivers, and tutorials are stable and widely available.

#### Supported Operating Systems

| OS               | Tier / Recommendation                                                                        |
| ---------------- | -------------------------------------------------------------------------------------------- |
| Ubuntu 24.04 LTS | Tier 1 (Recommended) — Native `.deb` packages, full tool compatibility, fewest setup issues. |
| Windows          | Tier 1/2 depending on release — More setup friction with build tools and paths.              |
| macOS            | Tier 3 — Not recommended for production or beginner workflows.                               |

---

### Ubuntu 24.04 Setup (Native or VirtualBox VM)

You have two options for running Ubuntu 24.04 LTS:

1. Dual Boot (Recommended): Best performance, direct hardware/USB/GPU access for real robots.
2. VirtualBox VM: Ideal for learning ROS 2 basics if you cannot modify your host partitions (e.g., a work machine).

> If you already have Ubuntu 24.04 LTS installed natively or via dual boot, skip ahead to [Development Tools & IDE Setup](#development-tools--ide-setup).

#### 1. Download Ubuntu 24.04 ISO & VirtualBox

- Ubuntu 24.04 Desktop ISO (~6 GB): Download from [releases.ubuntu.com](https://releases.ubuntu.com/24.04/) (Desktop image).
- VirtualBox: Download the installer for your host OS from [virtualbox.org](https://www.virtualbox.org/).

#### 2. Create & Configure the Virtual Machine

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

#### 3. Install Ubuntu Inside the VM

1. Start the VM and select Try or Install Ubuntu from the boot menu.
2. Choose your language (English), keyboard layout, and Wired connection (shares your host internet).
3. If prompted to update the installer, update it and relaunch Install Ubuntu from the desktop.
4. Select Interactive installation → Default selection (essentials + web browser).
5. Check Install third-party software for graphics and Wi-Fi hardware (recommended for display/GPU compatibility).
6. Choose Erase disk and install Ubuntu (this only formats the virtual disk, not your host drive).
7. Create a simple username (e.g., `ed`), hostname (e.g., `ed-vm`), and password, then click Install.
8. When installation finishes, click Restart Now, press `Enter` at the _"Please remove the installation medium"_ prompt, and log in.

#### 4. Update Ubuntu & Install VirtualBox Guest Additions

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

### Development Tools & IDE Setup

#### 1. Terminator (Split-Pane Terminal)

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

#### 2. Visual Studio Code & Extensions

Install VS Code via Snap:

```bash
sudo snap install code --classic
```

Launch VS Code (`code` from terminal or via Applications) and install these extensions from the Extensions panel (`Ctrl + Shift + X`):

| Extension | Publisher | Purpose                                                      |
| --------- | --------- | ------------------------------------------------------------ |
| ROS       | Microsoft | ROS 1 / ROS 2 support (also pulls in Python & C/C++ support) |
| CMake     | `twxs`    | Syntax highlighting for `CMakeLists.txt` files               |

#### 3. Lightweight Text Editor

For quick config edits (such as `~/.bashrc`), use gedit, nano, or vim:

```bash
sudo apt install -y gedit
```

---

### Install ROS 2 Jazzy on Ubuntu 24.04

Follow the official [ROS 2 Jazzy Ubuntu (deb packages)](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html) installation steps.

#### 1. Set Locale (UTF-8)

Verify that your system locale supports `UTF-8`:

```bash
locale  # check for UTF-8

sudo apt update && sudo apt install -y locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8

locale  # verify settings
```

#### 2. Enable Required Repositories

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

#### 3. Update & Upgrade Packages

Refresh your apt index and upgrade existing packages before installing ROS 2:

```bash
sudo apt update
sudo apt upgrade -y
```

Verify that `packages.ros.org/ros2` appears in the `apt update` output, confirming the ROS 2 source is active.

#### 4. Install ROS 2 Packages & Dev Tools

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

### Environment Setup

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

##### **UPDATED** `~/.bashrc`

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

### Demo Verification

Verify the installation by running the built-in `talker` (publisher) and `listener` (subscriber) demo nodes across two terminals.

#### Run & Verify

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

## Workspaces, Packages & ROS 2 Nodes

### Create & Setup a ROS 2 Workspace

A ROS 2 workspace is the directory where you write, build, and install all packages for your application. While you can name it after your project (e.g., `my_robot_ws`), `ros2_ws` is the standard convention for learning and general development.

#### 1. Create the Workspace Directory

Navigate to your home directory and create `ros2_ws` with a `src` subdirectory inside it:

```bash
cd ~
mkdir -p ros2_ws/src
cd ~/ros2_ws
```

All source code and packages you create will live inside `~/ros2_ws/src`.

#### 2. Build the Workspace with `colcon`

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

#### 3. Source the Workspace in `~/.bashrc`

Inside `~/ros2_ws/install/`, `colcon` generates `setup.bash` (sources both the global ROS 2 installation and this workspace) and `local_setup.bash` (sources only this workspace). To avoid sourcing `~/ros2_ws/install/setup.bash` manually in every terminal, add it to `~/.bashrc` after `/opt/ros/jazzy/setup.bash`.

##### **UPDATED** `~/.bashrc`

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

#### 4. Version Control (`.gitignore` for ROS 2)

If you initialize Git in your workspace (`~/ros2_ws`) or track ROS 2 packages in a repository, ignore auto-generated `colcon` build outputs, Python/pytest caches, and editor folders.

##### **CREATED** `~/ros2_ws/.gitignore`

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

### Create a ROS 2 Python Package

Packages organize your ROS 2 application into independent, reusable units (e.g., one package for camera processing, another for wheel control, and another for motion planning).

#### 1. Generate the Python Package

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

#### 2. Inspect the Python Package Structure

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

##### **CREATED** `~/ros2_ws/src/my_py_pkg/package.xml`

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

#### 3. Build the Package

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

### Create a ROS 2 C++ Package

C++ packages use `ament_cmake` and have a completely different directory layout from Python packages.

#### 1. Generate the C++ Package

From `~/ros2_ws/src`, create `my_cpp_pkg` with `rclcpp` (the ROS 2 C++ client library):

```bash
cd ~/ros2_ws/src
ros2 pkg create my_cpp_pkg --build-type ament_cmake --dependencies rclcpp
```

#### 2. Inspect the C++ Package Structure

```text
my_cpp_pkg/
├── include/
│   └── my_cpp_pkg/       # Header files (.hpp / .h)
├── src/                  # C++ implementation files (.cpp)
├── CMakeLists.txt        # CMake build & install rules
└── package.xml           # Package metadata and dependencies
```

##### **CREATED** `~/ros2_ws/src/my_cpp_pkg/package.xml`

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

#### 3. Build the C++ Package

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

#### 4. Add License Information (Optional, Before Publishing)

If you plan to publish your Python or C++ package (e.g., on GitHub), replace the placeholder `TODO: License declaration` with a valid SPDX license such as `MIT`, `Apache-2.0`, or `BSD-3-Clause`.

**Option A — Set the license when creating a new package:**

```bash
ros2 pkg create my_pkg --build-type ament_python --license Apache-2.0 --dependencies rclpy
```

Passing `--license` removes the warning, writes `<license>Apache-2.0</license>` in `package.xml` (and `license='Apache-2.0'` in `setup.py` for Python), and generates a `LICENSE` file automatically.

**Option B — Add a license to an existing package:**

1. Add a `LICENSE` file in the package root (`~/ros2_ws/src/<pkg_name>/LICENSE`).
2. Update `<license>` (along with `<description>` and `<maintainer>`) in `package.xml`:

##### **UPDATED** `~/ros2_ws/src/<pkg_name>/package.xml`

```xml
  <description>My ROS 2 package description</description>
  <maintainer email="you@example.com">Your Name</maintainer>
  <license>Apache-2.0</license>
```

3. For **Python (`ament_python`)** packages, also match the fields in `setup.py` so `setuptools` and `colcon test` (`ament_copyright`) stay in sync:

##### **UPDATED** `~/ros2_ws/src/my_py_pkg/setup.py`

```python
    maintainer='Your Name',
    maintainer_email='you@example.com',
    description='My ROS 2 package description',
    license='Apache-2.0',
```

---

### What is a ROS 2 Node?

A node is a single-purpose executable subprogram inside a package (similar to a class in object-oriented programming). Nodes run as separate processes and communicate across packages via topics, services, actions, and parameters.

![ROS 2 Packages and Nodes Architecture](images/nodes.webp "ROS 2 Packages and Nodes Architecture")

In a modular robot architecture:

- **Camera package:** A camera driver node captures frames and sends them to an image processing node.
- **Motion planning package:** A path correction node receives processed environment data and notifies the motion planning node.
- **Hardware control package:** A main control loop node drives motor hardware, while a state publisher node feeds position/status updates back to motion planning and path correction.

#### Key Benefits of Nodes

| Benefit            | Description                                                                                          |
| ------------------ | ---------------------------------------------------------------------------------------------------- |
| Reduced Complexity | Separating concerns into small nodes keeps codebases maintainable as applications scale.             |
| Fault Tolerance    | Each node runs in its own process—crashing an experimental node won't crash critical hardware nodes. |
| Language Agnostic  | Write high-speed control nodes in C++ and high-level logic in Python in the same graph.              |

> Unique Node Names: Two running nodes cannot share the same name in the same ROS 2 graph. To run multiple instances of the same node, assign distinct names or place them in separate namespaces.

---

### Create & Run a Python Node

We will build our first Python node incrementally—starting with a minimal script, keeping it alive with `spin`, installing it for `ros2 run`, refactoring to OOP, and finally adding a periodic timer.

#### 1. Minimal Hello World Node

Create `my_first_node.py` inside `~/ros2_ws/src/my_py_pkg/my_py_pkg/`:

```bash
cd ~/ros2_ws/src/my_py_pkg/my_py_pkg
touch my_first_node.py
```

##### **CREATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/my_first_node.py`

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

#### 2. Keep the Node Alive with `rclpy.spin()`

Add `rclpy.spin(node)` before `rclpy.shutdown()` so the node stays alive and waits to process callbacks until interrupted.

##### **UPDATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/my_first_node.py`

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

#### 3. Install & Run with `ros2 run`

Register an executable entry point in `setup.py` so ROS 2 can install and launch the node from anywhere via `ros2 run`.

##### **UPDATED** `~/ros2_ws/src/my_py_pkg/setup.py`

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

#### 4. Refactor to Object-Oriented Programming (OOP)

Writing nodes as classes inheriting from `rclpy.node.Node` is the official ROS 2 best practice and keeps growing nodes scalable.

##### **UPDATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/my_first_node.py`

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

#### 5. Add a Periodic Timer & Counter (Final Code)

Add a `counter_` attribute and a `1.0` second timer using `self.create_timer(1.0, self.timer_callback)` (passing the method reference without parentheses). When `rclpy.spin(node)` runs, it executes `timer_callback` every second.

##### **UPDATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/my_first_node.py`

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

### Create & Run a C++ Node

Follow the same incremental workflow in `my_cpp_pkg`. Unlike Python, C++ must be compiled via `CMakeLists.txt` before running.

#### 1. Minimal Hello World Node & `CMakeLists.txt`

Create `my_first_node.cpp` inside `~/ros2_ws/src/my_cpp_pkg/src/`:

```bash
cd ~/ros2_ws/src/my_cpp_pkg/src
touch my_first_node.cpp
```

##### **CREATED** `~/ros2_ws/src/my_cpp_pkg/src/my_first_node.cpp`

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

##### **UPDATED** `~/ros2_ws/src/my_cpp_pkg/CMakeLists.txt`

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

#### 2. Keep the Node Alive with `rclcpp::spin()`

Add `rclcpp::spin(node);` before `rclcpp::shutdown();`.

##### **UPDATED** `~/ros2_ws/src/my_cpp_pkg/src/my_first_node.cpp`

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

#### 3. Refactor to Object-Oriented Programming (OOP)

Define `class MyNode : public rclcpp::Node`, call the parent constructor `Node("cpp_test")`, and instantiate it with `std::make_shared<MyNode>()`.

##### **UPDATED** `~/ros2_ws/src/my_cpp_pkg/src/my_first_node.cpp`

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

#### 4. Add a Wall Timer & Counter (Final Code)

Add private members `rclcpp::TimerBase::SharedPtr timer_;` and `int counter_;`, initialize `counter_(0)`, and bind `timerCallback` to `this->create_wall_timer(...)`. No edits to `CMakeLists.txt` are needed since the source path and executable name did not change.

##### **UPDATED** `~/ros2_ws/src/my_cpp_pkg/src/my_first_node.cpp`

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

### ROS 2 Client Libraries (rcl, rclcpp, rclpy)

Both `rclcpp` and `rclpy` are built on top of `rcl` (ROS Client Library), a pure C library that exposes core ROS 2 functionality and bridges to the underlying DDS (Data Distribution Service) middleware handling inter-node communication.

![ROS 2 Client Libraries Architecture](images/rcl.webp "ROS 2 Client Libraries Architecture")

| Library                 | Language       | Notes                                                                     |
| ----------------------- | -------------- | ------------------------------------------------------------------------- |
| `rcl`                   | C              | Low-level base client library; not used directly in application nodes     |
| `rclcpp`                | C++            | Official C++ wrapper over `rcl`; highest performance                      |
| `rclpy`                 | Python         | Official Python wrapper over `rcl`; fast prototyping and high-level logic |
| `rclnodejs`, `rcljava`… | JS, Java, etc. | Community-maintained bindings on top of `rcl` (less feature-complete)     |

Because both `rclcpp` and `rclpy` share the same `rcl` foundation, nodes written in C++ and Python follow identical concepts and interoperate seamlessly.

---

### OOP Node Templates (Python & C++)

Use these reusable OOP templates whenever creating a new node—just update the class name and node name marked with `MODIFY NAME`.

#### Python OOP Node Template (`template_python_node.py`)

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

#### C++ OOP Node Template (`template_cpp_node.cpp`)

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

## ROS 2 Node CLI, Remapping & Visualization

### Introspecting Nodes with ROS 2 CLI

Once your nodes are built and installed in `~/ros2_ws/install`, the `ros2` CLI lets you launch executables and inspect active nodes at runtime.

#### 1. Verify Environment Sourcing & Autocompletion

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

#### 2. List Running Nodes (`ros2 node list`)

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

#### 3. Inspect a Node (`ros2 node info`)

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

### Renaming Nodes at Runtime (Remapping)

If you need multiple instances of the same executable (for example, five instances of a `temperature_sensor` node), each running node must have a unique name.

#### 1. Observe Duplicate Node Name Warnings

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

#### 2. Remap the Node Name with `--ros-args -r`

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

### Colcon Build Options & Symlink Install

Always run `colcon build` from the workspace root (`~/ros2_ws`), never inside `~/ros2_ws/src` or a package folder.

| Command                                                      | Behavior                                                                 |
| ------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `colcon build`                                               | Builds all packages in `~/ros2_ws/src`                                   |
| `colcon build --packages-select my_cpp_pkg`                  | Builds only the listed package(s) (space-separated)                      |
| `colcon build --packages-select my_py_pkg --symlink-install` | Links Python executables in `install/` back to `src/` for fast iteration |

#### Faster Python Iteration with `--symlink-install`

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

##### **UPDATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/my_first_node.py`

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

### Visualizing the Node Graph with `rqt_graph`

**`rqt`** is ROS 2's GUI introspection suite (launch `rqt` and open Plugins → Introspection → Node Graph), or launch the node graph directly with `rqt_graph`.

#### 1. Launch `rqt_graph` & Add Nodes Incrementally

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

#### 2. Inspect Hidden Debug Nodes

Uncheck **Debug** in the `rqt_graph` filter bar and refresh:

- You will see hidden internal nodes (`rqt` GUI node and `/_ros2cli_daemon_*`) plus arrows pointing to the `/rosout` logging topic.
- Re-check **Debug** to return to a clean application view, then stop all running nodes (`Ctrl + C`).

---

### Experimenting with `turtlesim`

`turtlesim` is a lightweight 2D robot simulator included with `ros-jazzy-desktop`.

> If `turtlesim` is not found, install it with `sudo apt install -y ros-jazzy-turtlesim`.

#### 1. Start the Simulator & Keyboard Teleop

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

#### 2. Inspect Communication in `rqt_graph`

In **Terminal 3**, open `rqt_graph`:

```bash
rqt_graph
```

Switch between **Nodes only** and **Nodes/Topics** in the top dropdown and click **Refresh**:

- `/teleop_turtle` sends velocity messages to `/turtlesim` over the `/turtle1/cmd_vel` topic whenever you press arrow keys.

#### 3. Rename `turtlesim` at Runtime

Stop `turtlesim_node` (`Ctrl + C` in Terminal 1) and relaunch it with a remapped node name:

```bash
ros2 run turtlesim turtlesim_node --ros-args -r __node:=my_turtle
```

Click **Refresh** in `rqt_graph`—the simulator node now appears as `/my_turtle` while still receiving commands from `/teleop_turtle`. Stop all terminals with `Ctrl + C`.

---

### Activity: Multi-Node Graph with Remapping

Recreate the 4-node graph shown below using `my_py_pkg`, `my_cpp_pkg`, `turtlesim`, and `rqt_graph`:

![ROS 2 Multi-Node rqt_graph Activity](images/nodes-graph.webp "ROS 2 Multi-Node rqt_graph Activity")

#### Target Nodes

| Terminal   | Package      | Executable          | Target Node Name                                          |
| ---------- | ------------ | ------------------- | --------------------------------------------------------- |
| Terminal 1 | `my_py_pkg`  | `py_node`           | `/custom_py`                                              |
| Terminal 2 | `my_cpp_pkg` | `cpp_node`          | `/this_is_a_really_long_name_for_a_cpp_node_but_it_works` |
| Terminal 3 | `turtlesim`  | `turtlesim_node`    | `/donatello`                                              |
| Terminal 4 | `turtlesim`  | `turtle_teleop_key` | `/teleop_turtle` (default)                                |

#### Step-by-Step Solution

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

## ROS 2 Topics, Pub/Sub & Bags

### What is a ROS 2 Topic?

According to the ROS 2 documentation, a **topic** is a named bus over which nodes exchange messages. Think of it like a radio frequency:

- A **publisher** broadcasts a data stream onto a named topic (like a radio transmitter broadcasting an FM signal on `98.7`).
- A **subscriber** listens to that topic to receive the stream (like a phone or car stereo tuned to `98.7` and decoding FM).
- Both sides must agree on the **topic name** and the **message type** (an FM receiver cannot decode an AM broadcast).

#### Characteristics

| Property              | Description                                                                                                      |
| --------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Unidirectional Stream | Data flows one way from publishers to subscribers with no response back (ideal for continuous sensor streams).   |
| Anonymous Pub/Sub     | Publishers do not know who is subscribed, and subscribers do not know who is publishing—only the topic name.     |
| Many-to-Many          | Any combination works: 1-to-many, many-to-1, many-to-many, publishers with no subscribers, or vice versa.        |
| Multi-Topic Nodes     | A single node can host multiple publishers and subscribers on different topics simultaneously.                   |
| Naming Rules          | Must start with a letter; may contain letters, numbers, underscores (`_`), tildes (`~`), and slashes (`/`).      |
| Language Agnostic     | Handled over DDS middleware via `rclcpp` (C++) and `rclpy` (Python)—C++ and Python nodes communicate seamlessly. |

---

### Write a Python Publisher

We will build a `robot_news_station` node in `my_py_pkg` incrementally: inspect the built-in message interface, add the package dependency, publish `"Hello"` twice per second, verify it from the CLI, and then update it with a configurable robot name.

#### 1. Create the File & Start from the OOP Template

Create `robot_news_station.py` inside `~/ros2_ws/src/my_py_pkg/my_py_pkg/` and make it executable so `--symlink-install` works:

```bash
cd ~/ros2_ws/src/my_py_pkg/my_py_pkg
touch robot_news_station.py
chmod +x robot_news_station.py
```

Copy the Python OOP node template into `robot_news_station.py` and rename the class to `RobotNewsStationNode` and the node name to `"robot_news_station"`.

##### **CREATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/robot_news_station.py`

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

#### 2. Inspect the `String` Interface & Add Dependency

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

##### **UPDATED** `~/ros2_ws/src/my_py_pkg/package.xml`

```xml
  <depend>rclpy</depend>
  <depend>example_interfaces</depend>
```

#### 3. Add the Publisher, Timer & Startup Log

Import `String` from `example_interfaces.msg`, create a publisher on `"robot_news"` with a queue size (buffer) of `10`, add a `publish_news` method, trigger it every `0.5` seconds (2 Hz) with `create_timer`, and log a startup message at the end of `__init__`.

##### **UPDATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/robot_news_station.py`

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

##### **UPDATED** `~/ros2_ws/src/my_py_pkg/setup.py`

```python
    entry_points={
        'console_scripts': [
            "py_node = my_py_pkg.my_first_node:main",
            "robot_news_station = my_py_pkg.robot_news_station:main"
        ],
    },
```

#### 4. Build, Run & Verify Output with ROS 2 CLI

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

#### 5. Add a `robot_name_` Attribute (Final Code)

Replace the hardcoded `"Hello"` string with an instance attribute `self.robot_name_ = "C3PO"` and construct the news broadcast message.

##### **UPDATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/robot_news_station.py`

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

### Write a Python Subscriber

Now create a `smartphone` node in `my_py_pkg` that subscribes to `/robot_news` and prints incoming messages.

#### 1. Create the File & Write the Subscriber Node

Create `smartphone.py` and make it executable:

```bash
cd ~/ros2_ws/src/my_py_pkg/my_py_pkg
touch smartphone.py
chmod +x smartphone.py
```

A subscriber does not control when messages arrive, so we register a callback (`self.callback_robot_news`) inside `self.create_subscription(...)` using the exact same message type (`String`) and topic name (`"robot_news"`). Prefixing subscriber callbacks with `callback_` helps distinguish them from regular methods.

##### **CREATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/smartphone.py`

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

#### 2. Register in `setup.py`, Build & Test Communication

Add the `smartphone` entry point to `setup.py`:

##### **UPDATED** `~/ros2_ws/src/my_py_pkg/setup.py`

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

### Write a C++ Publisher

Implement the same `robot_news_station` publisher in `my_cpp_pkg` to see the `rclcpp` equivalent and test cross-language communication with the Python subscriber.

#### 1. Create `robot_news_station.cpp`

Create the file inside `~/ros2_ws/src/my_cpp_pkg/src/`:

```bash
cd ~/ros2_ws/src/my_cpp_pkg/src
touch robot_news_station.cpp
```

Start from `template_cpp_node.cpp`, include `"example_interfaces/msg/string.hpp"` (lowercase filename), declare a `rclcpp::Publisher<example_interfaces::msg::String>::SharedPtr`, and use `using namespace std::chrono_literals;` so `0.5s` can be passed directly to `create_wall_timer`.

##### **CREATED** `~/ros2_ws/src/my_cpp_pkg/src/robot_news_station.cpp`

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

#### 2. Update `package.xml` & `CMakeLists.txt`

Add `example_interfaces` to `my_cpp_pkg/package.xml`:

##### **UPDATED** `~/ros2_ws/src/my_cpp_pkg/package.xml`

```xml
  <depend>rclcpp</depend>
  <depend>example_interfaces</depend>
```

Find `example_interfaces`, register the `robot_news_station` executable, link its dependencies, and add it to `install(TARGETS ...)` in `CMakeLists.txt`:

##### **UPDATED** `~/ros2_ws/src/my_cpp_pkg/CMakeLists.txt`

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

#### 3. Build & Test Cross-Language Communication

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

### Write a C++ Subscriber

Now write the C++ `smartphone` subscriber in `my_cpp_pkg` to complete the C++ pair.

#### 1. Create `smartphone.cpp`

```bash
cd ~/ros2_ws/src/my_cpp_pkg/src
touch smartphone.cpp
```

Notice two key `rclcpp` details for subscriptions:

- The callback takes `const example_interfaces::msg::String::SharedPtr msg` and uses `->` (`msg->data.c_str()`) to pass a C-style string to `RCLCPP_INFO`.
- `std::bind` requires placeholder `_1` (via `using namespace std::placeholders;`) because the callback accepts one argument.

##### **CREATED** `~/ros2_ws/src/my_cpp_pkg/src/smartphone.cpp`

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

#### 2. Update `CMakeLists.txt`, Build & Test

`example_interfaces` is already in `package.xml` and `find_package(...)`, so add the `smartphone` executable and install target to `CMakeLists.txt`:

##### **UPDATED** `~/ros2_ws/src/my_cpp_pkg/CMakeLists.txt`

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

### Introspecting Topics with ROS 2 CLI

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

#### 1. List & Inspect Topic Metadata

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

#### 2. Measure Publishing Rate (`hz`) & Bandwidth (`bw`)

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

#### 3. Publish from the Terminal (`ros2 topic pub`)

You can publish simple messages directly from the terminal in **Terminal 2** at 5 Hz (`-r 5`) using YAML syntax inside double quotes:

```bash
ros2 topic pub -r 5 /robot_news example_interfaces/msg/String "{data: 'Hello from the terminal'}"
```

If you run `ros2 topic echo /robot_news` in **Terminal 3**, you will see interleaved messages from both `robot_news_station` and `ros2 topic pub`. Stop all terminals with `Ctrl + C`.

---

### Remapping Topics at Runtime

Just as `__node:=<new_name>` overrides a node name without recompiling, `-r <old_topic>:=<new_topic>` overrides any topic name passed to `create_publisher` or `create_subscription`.

> Pass `--ros-args` **only once** per `ros2 run` command, followed by one `-r` flag per remapping.

#### 1. Remap Both the Node Name and Topic Name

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

#### 2. Match a Subscriber by Remapping Its Topic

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

### Monitoring Topics with `rqt_graph`

Use `rqt_graph` to visualize multi-publisher, multi-subscriber, and multi-topic pipelines in real time.

#### 1. Start `rqt_graph` & Build a Many-to-Many Graph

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

#### 2. Add an Isolated Second Topic (`/my_news`)

Start a fourth publisher and a third subscriber remapped to `/my_news`:

```bash
# Terminal 7: Publisher on /my_news
ros2 run my_py_pkg robot_news_station --ros-args -r __node:=station_4 -r robot_news:=my_news

# Terminal 8: Subscriber on /my_news
ros2 run my_py_pkg smartphone --ros-args -r __node:=smartphone_3 -r robot_news:=my_news
```

Refresh `rqt_graph`: `/station_4` → `/my_news` → `/smartphone_3` appears as a completely separate communication channel from `/robot_news`. Stop all nodes with `Ctrl + C`.

---

### Experimenting with Topics in `turtlesim`

Combine `rqt_graph`, `ros2 node`, `ros2 topic`, and `ros2 interface` to reverse-engineer and control `turtlesim`.

#### 1. Discover the Control Topic & Message Structure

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

#### 2. Drive the Turtle in a Circle via `ros2 topic pub`

In a 2D plane (`turtlesim`), `linear.x` controls forward/backward speed and `angular.z` controls rotation around the vertical axis (omitted fields default to `0.0`). Stop `turtle_teleop_key` (`Ctrl + C` in Terminal 2) and publish a constant `Twist` command at 2 Hz from **Terminal 2**:

```bash
ros2 topic pub -r 2 /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 1.0}, angular: {z: 1.0}}"
```

The turtle immediately begins driving in a continuous circle. Press `Ctrl + C` in both terminals to stop.

---

### Activity: Number Publisher & Counter Pipeline

Build the two-node, two-topic data pipeline shown below—first in Python (incrementally), and then review the equivalent C++ implementation.

![Number Publisher and Counter Pipeline](images/subs-pubs-activity.webp "Number Publisher and Counter Pipeline")

- `/number_publisher` publishes a constant integer (`2`) every `1.0` second on `/number` (`example_interfaces/msg/Int64`).
- `/number_counter` subscribes to `/number`, adds each received value to a running `counter_`, and publishes the updated total on `/number_count` (`example_interfaces/msg/Int64`).

#### 1. Inspect `Int64` & Build `number_publisher.py` (Step 1)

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

##### **CREATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/number_publisher.py`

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

##### **UPDATED** `~/ros2_ws/src/my_py_pkg/setup.py`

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

#### 2. Build & Verify `number_counter.py` Incrementally (Step 2)

Create `number_counter.py` and make it executable:

```bash
cd ~/ros2_ws/src/my_py_pkg/my_py_pkg
touch number_counter.py
chmod +x number_counter.py
```

First verify the subscriber alone by logging incoming values (converting `msg.data` with `str(msg.data)`—passing a raw `int` to `get_logger().info(...)` raises a `TypeError`):

##### **CREATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/number_counter.py`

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

##### **UPDATED** `~/ros2_ws/src/my_py_pkg/setup.py`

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

##### **UPDATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/number_counter.py`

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

#### 3. Complete C++ Solution (`my_cpp_pkg`)

Below are the equivalent C++ nodes (`number_publisher.cpp`, `number_counter.cpp`) and `CMakeLists.txt` entries.

##### **CREATED** `~/ros2_ws/src/my_cpp_pkg/src/number_publisher.cpp`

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

##### **CREATED** `~/ros2_ws/src/my_cpp_pkg/src/number_counter.cpp`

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

##### **UPDATED** `~/ros2_ws/src/my_cpp_pkg/CMakeLists.txt`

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

### Recording & Replaying Topic Data with `ros2 bag`

`ros2 bag` records live topic streams to disk and replays them later with exact timing—ideal for debugging field tests (e.g., rainy outdoor sensor data) offline without needing the robot running.

#### 1. Record a Topic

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

#### 2. Inspect Bag Metadata (`ros2 bag info`)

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

#### 3. Replay Recorded Data (`ros2 bag play`)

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

---

## ROS 2 Services

### What is a ROS 2 Service?

While topics provide continuous, unidirectional data streams, a **ROS 2 service** implements a **client-server** request/response communication pattern—ideal for discrete actions or computations (such as toggling an LED, enabling a motor, or computing inverse kinematics).

Think of a service like an online HTTP weather endpoint: a client sends a request (e.g., a location) to a URL (the service name), and the server processes it and sends back a structured response (e.g., the weather forecast).

![ROS 2 Services Battery and LED Panel Architecture](images/services.webp "ROS 2 Services Battery and LED Panel Architecture")

In the robotics example above:

- The **LED panel node** hosts a **service server** named `set_led` that waits for incoming requests to power LEDs on or off.
- The **Battery node** hosts a **service client** for `set_led`. When the battery drops low, it sends a request (`LED number: 3, state: on`); the LED panel node turns on LED 3 and replies with a response (`Success: true`). Later, once recharged, the battery node sends another request to turn LED 3 off.
- Both nodes remain decoupled—neither knows about the other's internal implementation, only the shared service name and interface.

#### Characteristics

| Property            | Description                                                                                                                 |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Client / Server     | One-to-one interaction per call: a client sends a **request** message and receives a **response** message back.             |
| Pair of Messages    | Defined by a service name and a `.srv` interface containing two message sections (request and response) separated by `---`. |
| Synchronous / Async | Clients can block synchronously or (recommended in ROS 2) send asynchronously and handle the reply via a future/callback.   |
| Single Server Rule  | A service can have **many clients**, but should have **only one server** advertising a given service name.                  |
| Naming Convention   | Use action **verbs** for service names (e.g., `set_led`, `add_two_ints`, `reset_counter`, `enable_motor`).                  |
| Language Agnostic   | Implemented via `rclpy` (Python) and `rclcpp` (C++)—Python clients work seamlessly with C++ servers and vice versa.         |

---

### Write a Python Service Server

We will build an `add_two_ints_server` node in `my_py_pkg` using the built-in `example_interfaces/srv/AddTwoInts` interface, and verify it directly from the terminal with `ros2 service call`.

#### 1. Inspect the `AddTwoInts` Service Interface

Before writing code, inspect the service definition (`srv` instead of `msg`):

```bash
ros2 interface show example_interfaces/srv/AddTwoInts
```

**Expected output:**

```text
int64 a
int64 b
---
int64 sum
```

The three dashes (`---`) separate the **request** (`int64 a`, `int64 b`) sent by the client from the **response** (`int64 sum`) returned by the server.

> `example_interfaces` is already listed in `~/ros2_ws/src/my_py_pkg/package.xml`, so no `package.xml` edit is required.

#### 2. Create `add_two_ints_server.py`

Create the file inside `~/ros2_ws/src/my_py_pkg/my_py_pkg/` and make it executable:

```bash
cd ~/ros2_ws/src/my_py_pkg/my_py_pkg
touch add_two_ints_server.py
chmod +x add_two_ints_server.py
```

Start from the Python OOP node template, import `AddTwoInts` from `example_interfaces.srv`, create the server with `self.create_service(...)`, and implement `callback_add_two_ints(self, request, response)`.

##### **CREATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/add_two_ints_server.py`

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from example_interfaces.srv import AddTwoInts

class AddTwoIntsServerNode(Node):
    def __init__(self):
        super().__init__("add_two_ints_server")
        self.server_ = self.create_service(
            AddTwoInts, "add_two_ints", self.callback_add_two_ints)
        self.get_logger().info("Add Two Ints server has been started.")

    def callback_add_two_ints(self, request: AddTwoInts.Request, response: AddTwoInts.Response):
        response.sum = request.a + request.b
        self.get_logger().info(str(request.a) + " + " +
                               str(request.b) + " = " + str(response.sum))
        return response

def main(args=None):
    rclpy.init(args=args)
    node = AddTwoIntsServerNode()
    rclpy.spin(node)
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

> Always end a Python service callback with `return response`. Forgetting to return the `response` object raises an exception as soon as a client sends a request.

#### 3. Register in `setup.py`, Build & Test from CLI

Register `add_two_ints_server` in `setup.py`:

##### **UPDATED** `~/ros2_ws/src/my_py_pkg/setup.py`

```python
    entry_points={
        'console_scripts': [
            "py_node = my_py_pkg.my_first_node:main",
            "robot_news_station = my_py_pkg.robot_news_station:main",
            "smartphone = my_py_pkg.smartphone:main",
            "number_publisher = my_py_pkg.number_publisher:main",
            "number_counter = my_py_pkg.number_counter:main",
            "add_two_ints_server = my_py_pkg.add_two_ints_server:main"
        ],
    },
```

Build with `--symlink-install` and source the workspace:

```bash
cd ~/ros2_ws
colcon build --packages-select my_py_pkg --symlink-install
source install/setup.bash
```

In **Terminal 1**, start the service server:

```bash
ros2 run my_py_pkg add_two_ints_server
```

**Expected output (Terminal 1):**

```text
[INFO] [1700000000.123456789] [add_two_ints_server]: Add Two Ints server has been started.
```

In **Terminal 2**, verify the node exposes `/add_two_ints` under `Service Servers` and call it directly from the CLI:

```bash
ros2 node list
ros2 node info /add_two_ints_server
ros2 service call /add_two_ints example_interfaces/srv/AddTwoInts "{a: 3, b: 7}"
```

**Expected output (Terminal 2 — `ros2 service call`):**

```text
waiting for service to become available...
requester: making request: example_interfaces.srv.AddTwoInts_Request(a=3, b=7)

response:
example_interfaces.srv.AddTwoInts_Response(sum=10)
```

**Expected output (Terminal 1 — server log):**

```text
[INFO] [1700000005.123456789] [add_two_ints_server]: 3 + 7 = 10
```

Keep **Terminal 1** running (or stop with `Ctrl + C` when done).

---

### Write a Python Service Client (No OOP)

A minimal non-OOP script is ideal for understanding the client lifecycle and serves as a reusable template for testing complex services (including C++ servers) when building the request in YAML from the terminal becomes cumbersome.

#### 1. Wait for the Service First (Incremental Step 1)

Create `add_two_ints_client_no_oop.py` and make it executable:

```bash
cd ~/ros2_ws/src/my_py_pkg/my_py_pkg
touch add_two_ints_client_no_oop.py
chmod +x add_two_ints_client_no_oop.py
```

First implement only client creation and `client.wait_for_service(1.0)` so we can verify startup ordering behavior before sending requests.

##### **CREATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/add_two_ints_client_no_oop.py`

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from example_interfaces.srv import AddTwoInts

def main(args=None):
    rclpy.init(args=args)
    node = Node("add_two_ints_client_no_oop")

    client = node.create_client(AddTwoInts, "add_two_ints")
    while not client.wait_for_service(1.0):
        node.get_logger().warn("Waiting for Add Two Ints server...")

    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

Add `add_two_ints_client_no_oop` to `setup.py`, build with `--symlink-install`, and source:

##### **UPDATED** `~/ros2_ws/src/my_py_pkg/setup.py`

```python
    entry_points={
        'console_scripts': [
            "py_node = my_py_pkg.my_first_node:main",
            "robot_news_station = my_py_pkg.robot_news_station:main",
            "smartphone = my_py_pkg.smartphone:main",
            "number_publisher = my_py_pkg.number_publisher:main",
            "number_counter = my_py_pkg.number_counter:main",
            "add_two_ints_server = my_py_pkg.add_two_ints_server:main",
            "add_two_ints_client_no_oop = my_py_pkg.add_two_ints_client_no_oop:main"
        ],
    },
```

```bash
cd ~/ros2_ws
colcon build --packages-select my_py_pkg --symlink-install
source install/setup.bash
```

Stop `add_two_ints_server` if running, start the client first in **Terminal 1** to observe the 1-second warning loop, and then start the server in **Terminal 2**:

```bash
# Terminal 1
ros2 run my_py_pkg add_two_ints_client_no_oop

# Terminal 2 (start a few seconds later)
ros2 run my_py_pkg add_two_ints_server
```

**Expected output (Terminal 1):**

```text
[WARN] [1700000000.123456789] [add_two_ints_client_no_oop]: Waiting for Add Two Ints server...
[WARN] [1700000001.123456789] [add_two_ints_client_no_oop]: Waiting for Add Two Ints server...
```

As soon as Terminal 2 starts the server, `wait_for_service(1.0)` returns `True`, the loop exits, and Terminal 1 terminates cleanly. Re-running Terminal 1 while the server is already up exits immediately with no warnings.

#### 2. Send the Async Request & Spin Until Complete (Final Code)

Update `add_two_ints_client_no_oop.py` to build an `AddTwoInts.Request()`, send it via `client.call_async(request)`, spin with `rclpy.spin_until_future_complete(node, future)`, and log `future.result()`.

> Use `call_async()` instead of synchronous `call()`. Calling `call()` directly can block the node from spinning and cause a deadlock where the response is never processed.

##### **UPDATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/add_two_ints_client_no_oop.py`

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from example_interfaces.srv import AddTwoInts

def main(args=None):
    rclpy.init(args=args)
    node = Node("add_two_ints_client_no_oop")

    client = node.create_client(AddTwoInts, "add_two_ints")
    while not client.wait_for_service(1.0):
        node.get_logger().warn("Waiting for Add Two Ints server...")

    request = AddTwoInts.Request()
    request.a = 3
    request.b = 8

    future = client.call_async(request)
    rclpy.spin_until_future_complete(node, future)

    response = future.result()
    node.get_logger().info(str(request.a) + " + " +
                            str(request.b) + " = " + str(response.sum))

    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

Re-run directly (no rebuild needed with `--symlink-install`) while `add_two_ints_server` runs in **Terminal 2**:

```bash
# Terminal 1
ros2 run my_py_pkg add_two_ints_client_no_oop
```

**Expected output (Terminal 1):**

```text
[INFO] [1700000000.125000000] [add_two_ints_client_no_oop]: 3 + 8 = 11
```

**Expected output (Terminal 2 — server):**

```text
[INFO] [1700000000.124000000] [add_two_ints_server]: 3 + 8 = 11
```

---

### Write a Python Service Client (OOP)

Inside a long-lived OOP node that calls `rclpy.spin(node)` (and may also run timers, publishers, or subscribers), you cannot call `rclpy.spin_until_future_complete(...)` because the node is already spinning. Instead, attach a completion callback to the `future` object using `future.add_done_callback(...)`.

#### 1. Create the OOP Client & Register a Done Callback (Incremental Step 1)

Create `add_two_ints_client.py` and make it executable:

```bash
cd ~/ros2_ws/src/my_py_pkg/my_py_pkg
touch add_two_ints_client.py
chmod +x add_two_ints_client.py
```

##### **CREATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/add_two_ints_client.py`

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from example_interfaces.srv import AddTwoInts

class AddTwoIntsClient(Node):
    def __init__(self):
        super().__init__("add_two_ints_client")
        self.client_ = self.create_client(AddTwoInts, "add_two_ints")

    def call_add_two_ints(self, a, b):
        while not self.client_.wait_for_service(1.0):
            self.get_logger().warn("Waiting for Add Two Ints server...")

        request = AddTwoInts.Request()
        request.a = a
        request.b = b

        future = self.client_.call_async(request)
        future.add_done_callback(self.callback_call_add_two_ints)

    def callback_call_add_two_ints(self, future):
        response = future.result()
        self.get_logger().info("Got response: " + str(response.sum))

def main(args=None):
    rclpy.init(args=args)
    node = AddTwoIntsClient()
    node.call_add_two_ints(2, 7)
    rclpy.spin(node)
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

Add `add_two_ints_client` to `setup.py`, build with `--symlink-install`, and source:

##### **UPDATED** `~/ros2_ws/src/my_py_pkg/setup.py`

```python
    entry_points={
        'console_scripts': [
            "py_node = my_py_pkg.my_first_node:main",
            "robot_news_station = my_py_pkg.robot_news_station:main",
            "smartphone = my_py_pkg.smartphone:main",
            "number_publisher = my_py_pkg.number_publisher:main",
            "number_counter = my_py_pkg.number_counter:main",
            "add_two_ints_server = my_py_pkg.add_two_ints_server:main",
            "add_two_ints_client_no_oop = my_py_pkg.add_two_ints_client_no_oop:main",
            "add_two_ints_client = my_py_pkg.add_two_ints_client:main"
        ],
    },
```

```bash
cd ~/ros2_ws
colcon build --packages-select my_py_pkg --symlink-install
source install/setup.bash
```

Run `add_two_ints_server` in **Terminal 1** and `add_two_ints_client` in **Terminal 2**:

```bash
# Terminal 1
ros2 run my_py_pkg add_two_ints_server

# Terminal 2
ros2 run my_py_pkg add_two_ints_client
```

**Expected output (Terminal 2):**

```text
[INFO] [1700000000.125000000] [add_two_ints_client]: Got response: 9
```

Notice that `add_two_ints_client` stays alive (`rclpy.spin(node)`) after receiving the response. Stop Terminal 2 with `Ctrl + C`.

#### 2. Pass Extra Context with `functools.partial` & Send Multiple Calls (Final Code)

`future.add_done_callback(...)` only passes `future` to the callback by default. To also access the original `request` inside `callback_call_add_two_ints` without raising an unexpected keyword argument error, wrap the callback with `functools.partial`. Update `add_two_ints_client.py` and call `call_add_two_ints` three times:

##### **UPDATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/add_two_ints_client.py`

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from example_interfaces.srv import AddTwoInts
from functools import partial

class AddTwoIntsClient(Node):
    def __init__(self):
        super().__init__("add_two_ints_client")
        self.client_ = self.create_client(AddTwoInts, "add_two_ints")

    def call_add_two_ints(self, a, b):
        while not self.client_.wait_for_service(1.0):
            self.get_logger().warn("Waiting for Add Two Ints server...")

        request = AddTwoInts.Request()
        request.a = a
        request.b = b

        future = self.client_.call_async(request)
        future.add_done_callback(
            partial(self.callback_call_add_two_ints, request=request))

    def callback_call_add_two_ints(self, future, request):
        response = future.result()
        self.get_logger().info(str(request.a) + " + " +
                               str(request.b) + " = " + str(response.sum))

def main(args=None):
    rclpy.init(args=args)
    node = AddTwoIntsClient()
    node.call_add_two_ints(2, 7)
    node.call_add_two_ints(1, 4)
    node.call_add_two_ints(10, 20)
    rclpy.spin(node)
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

Re-run **Terminal 2** directly (keep `add_two_ints_server` running in **Terminal 1**):

```bash
ros2 run my_py_pkg add_two_ints_client
```

**Expected output (Terminal 2):**

```text
[INFO] [1700000000.125000000] [add_two_ints_client]: 2 + 7 = 9
[INFO] [1700000000.126000000] [add_two_ints_client]: 1 + 4 = 5
[INFO] [1700000000.127000000] [add_two_ints_client]: 10 + 20 = 30
```

Stop both terminals with `Ctrl + C`.

---

### Write a C++ Service Server

Implement the same `add_two_ints_server` in `my_cpp_pkg` and verify cross-language communication with the Python client.

#### 1. Create `add_two_ints_server.cpp`

```bash
cd ~/ros2_ws/src/my_cpp_pkg/src
touch add_two_ints_server.cpp
```

Notice the key `rclcpp` differences compared to Python:

- Include the lowercase header `"example_interfaces/srv/add_two_ints.hpp"`.
- The callback returns `void` (not the response)—fill `response->sum` in place and ROS 2 sends it automatically when the function returns.
- Bind two placeholders (`_1, _2`) in `std::bind` for `request` and `response`.

##### **CREATED** `~/ros2_ws/src/my_cpp_pkg/src/add_two_ints_server.cpp`

```cpp
#include "rclcpp/rclcpp.hpp"
#include "example_interfaces/srv/add_two_ints.hpp"

using namespace std::placeholders;

class AddTwoIntsServerNode : public rclcpp::Node
{
public:
    AddTwoIntsServerNode() : Node("add_two_ints_server")
    {
        server_ = this->create_service<example_interfaces::srv::AddTwoInts>(
            "add_two_ints",
            std::bind(&AddTwoIntsServerNode::callbackAddTwoInts, this, _1, _2));
        RCLCPP_INFO(this->get_logger(), "Add Two Ints Service has been started.");
    }

private:
    void callbackAddTwoInts(const example_interfaces::srv::AddTwoInts::Request::SharedPtr request,
                            const example_interfaces::srv::AddTwoInts::Response::SharedPtr response)
    {
        response->sum = request->a + request->b;
        RCLCPP_INFO(this->get_logger(), "%d + %d = %d",
                    (int)request->a, (int)request->b, (int)response->sum);
    }

    rclcpp::Service<example_interfaces::srv::AddTwoInts>::SharedPtr server_;
};

int main(int argc, char **argv)
{
    rclcpp::init(argc, argv);
    auto node = std::make_shared<AddTwoIntsServerNode>();
    rclcpp::spin(node);
    rclcpp::shutdown();
    return 0;
}
```

#### 2. Update `CMakeLists.txt`, Build & Test Cross-Language

`example_interfaces` is already in `my_cpp_pkg/package.xml` and `find_package(...)`, so add the `add_two_ints_server` executable and install target to `CMakeLists.txt`:

##### **UPDATED** `~/ros2_ws/src/my_cpp_pkg/CMakeLists.txt`

```cmake
add_executable(add_two_ints_server src/add_two_ints_server.cpp)
ament_target_dependencies(add_two_ints_server rclcpp example_interfaces)

install(TARGETS
  cpp_node
  robot_news_station
  smartphone
  number_publisher
  number_counter
  add_two_ints_server
  DESTINATION lib/${PROJECT_NAME}
)
```

> Build only `my_cpp_pkg` with `--packages-select my_cpp_pkg` so you do not overwrite `my_py_pkg`'s `--symlink-install` setup.

```bash
cd ~/ros2_ws
colcon build --packages-select my_cpp_pkg
source install/setup.bash
```

Start the **C++ server** in **Terminal 1** and run the **Python client** in **Terminal 2**:

```bash
# Terminal 1
ros2 run my_cpp_pkg add_two_ints_server

# Terminal 2
ros2 run my_py_pkg add_two_ints_client
```

**Expected output (Terminal 1 — C++ server):**

```text
[INFO] [1700000000.123456789] [add_two_ints_server]: Add Two Ints Service has been started.
[INFO] [1700000003.124000000] [add_two_ints_server]: 2 + 7 = 9
[INFO] [1700000003.124500000] [add_two_ints_server]: 1 + 4 = 5
[INFO] [1700000003.125000000] [add_two_ints_server]: 10 + 20 = 30
```

Stop both terminals with `Ctrl + C`.

---

### Write a C++ Service Client (No OOP)

Write the standalone non-OOP C++ client script in `my_cpp_pkg`.

#### 1. Create `add_two_ints_client_no_oop.cpp`

```bash
cd ~/ros2_ws/src/my_cpp_pkg/src
touch add_two_ints_client_no_oop.cpp
```

Notice an important C++ API difference: while topic messages are created on the stack (`auto msg = example_interfaces::msg::Int64();`), service client requests must be created as a `std::shared_ptr` via `std::make_shared<...::Request>()` and passed to `client->async_send_request(request)`.

##### **CREATED** `~/ros2_ws/src/my_cpp_pkg/src/add_two_ints_client_no_oop.cpp`

```cpp
#include "rclcpp/rclcpp.hpp"
#include "example_interfaces/srv/add_two_ints.hpp"

using namespace std::chrono_literals;

int main(int argc, char **argv)
{
    rclcpp::init(argc, argv);
    auto node = std::make_shared<rclcpp::Node>("add_two_ints_client_no_oop");

    auto client = node->create_client<example_interfaces::srv::AddTwoInts>("add_two_ints");
    while (!client->wait_for_service(1s))
    {
        RCLCPP_WARN(node->get_logger(), "Waiting for the server...");
    }

    auto request = std::make_shared<example_interfaces::srv::AddTwoInts::Request>();
    request->a = 6;
    request->b = 2;

    auto future = client->async_send_request(request);
    rclcpp::spin_until_future_complete(node, future);

    auto response = future.get();
    RCLCPP_INFO(node->get_logger(), "%d + %d = %d",
                (int)request->a, (int)request->b, (int)response->sum);

    rclcpp::shutdown();
    return 0;
}
```

#### 2. Update `CMakeLists.txt`, Build & Verify Startup Waiting

##### **UPDATED** `~/ros2_ws/src/my_cpp_pkg/CMakeLists.txt`

```cmake
add_executable(add_two_ints_client_no_oop src/add_two_ints_client_no_oop.cpp)
ament_target_dependencies(add_two_ints_client_no_oop rclcpp example_interfaces)

install(TARGETS
  cpp_node
  robot_news_station
  smartphone
  number_publisher
  number_counter
  add_two_ints_server
  add_two_ints_client_no_oop
  DESTINATION lib/${PROJECT_NAME}
)
```

```bash
cd ~/ros2_ws
colcon build --packages-select my_cpp_pkg
source install/setup.bash
```

Start the client **before** the server in **Terminal 1**, then launch `add_two_ints_server` in **Terminal 2**:

```bash
# Terminal 1
ros2 run my_cpp_pkg add_two_ints_client_no_oop

# Terminal 2 (start a few seconds later)
ros2 run my_cpp_pkg add_two_ints_server
```

**Expected output (Terminal 1):**

```text
[WARN] [1700000000.123456789] [add_two_ints_client_no_oop]: Waiting for the server...
[WARN] [1700000001.123456789] [add_two_ints_client_no_oop]: Waiting for the server...
[INFO] [1700000002.125000000] [add_two_ints_client_no_oop]: 6 + 2 = 8
```

> For quick one-off testing of a new server, the Python `add_two_ints_client_no_oop.py` script (with `--symlink-install`) is usually faster to iterate on because you can edit the request without recompiling.

---

### Write a C++ Service Client (OOP)

Now embed the C++ service client inside an OOP node (`AddTwoIntsClientNode`) so it can coexist with timers, publishers, and subscribers while `rclcpp::spin(node)` runs.

#### 1. Create `add_two_ints_client.cpp` with a Single Request (Incremental Step 1)

```bash
cd ~/ros2_ws/src/my_cpp_pkg/src
touch add_two_ints_client.cpp
```

Pass a callback directly as the second argument to `client_->async_send_request(request, std::bind(...))`. The callback takes `rclcpp::Client<example_interfaces::srv::AddTwoInts>::SharedFuture future` and reads the reply with `future.get()`.

##### **CREATED** `~/ros2_ws/src/my_cpp_pkg/src/add_two_ints_client.cpp`

```cpp
#include "rclcpp/rclcpp.hpp"
#include "example_interfaces/srv/add_two_ints.hpp"

using namespace std::chrono_literals;
using namespace std::placeholders;

class AddTwoIntsClientNode : public rclcpp::Node
{
public:
    AddTwoIntsClientNode() : Node("add_two_ints_client")
    {
        client_ = this->create_client<example_interfaces::srv::AddTwoInts>("add_two_ints");
    }

    void callAddTwoInts(int a, int b)
    {
        while (!client_->wait_for_service(1s))
        {
            RCLCPP_WARN(this->get_logger(), "Waiting for the server...");
        }

        auto request = std::make_shared<example_interfaces::srv::AddTwoInts::Request>();
        request->a = a;
        request->b = b;

        client_->async_send_request(
            request, std::bind(&AddTwoIntsClientNode::callbackCallAddTwoInts, this, _1));
    }

private:
    void callbackCallAddTwoInts(rclcpp::Client<example_interfaces::srv::AddTwoInts>::SharedFuture future)
    {
        auto response = future.get();
        RCLCPP_INFO(this->get_logger(), "Sum: %d", (int)response->sum);
    }

    rclcpp::Client<example_interfaces::srv::AddTwoInts>::SharedPtr client_;
};

int main(int argc, char **argv)
{
    rclcpp::init(argc, argv);
    auto node = std::make_shared<AddTwoIntsClientNode>();
    node->callAddTwoInts(10, 5);
    rclcpp::spin(node);
    rclcpp::shutdown();
    return 0;
}
```

Update `CMakeLists.txt`, build `my_cpp_pkg`, and source:

##### **UPDATED** `~/ros2_ws/src/my_cpp_pkg/CMakeLists.txt`

```cmake
add_executable(add_two_ints_client src/add_two_ints_client.cpp)
ament_target_dependencies(add_two_ints_client rclcpp example_interfaces)

install(TARGETS
  cpp_node
  robot_news_station
  smartphone
  number_publisher
  number_counter
  add_two_ints_server
  add_two_ints_client_no_oop
  add_two_ints_client
  DESTINATION lib/${PROJECT_NAME}
)
```

```bash
cd ~/ros2_ws
colcon build --packages-select my_cpp_pkg
source install/setup.bash
```

Run `add_two_ints_server` in **Terminal 1** and `add_two_ints_client` in **Terminal 2**:

```bash
# Terminal 1
ros2 run my_cpp_pkg add_two_ints_server

# Terminal 2
ros2 run my_cpp_pkg add_two_ints_client
```

**Expected output (Terminal 2):**

```text
[INFO] [1700000000.125000000] [add_two_ints_client]: Sum: 15
```

#### 2. Send Multiple Requests from the OOP Client (Final Code)

Update `main()` in `add_two_ints_client.cpp` to send three requests while keeping `add_two_ints_server` running in **Terminal 1**:

##### **UPDATED** `~/ros2_ws/src/my_cpp_pkg/src/add_two_ints_client.cpp`

```cpp
int main(int argc, char **argv)
{
    rclcpp::init(argc, argv);
    auto node = std::make_shared<AddTwoIntsClientNode>();
    node->callAddTwoInts(10, 5);
    node->callAddTwoInts(12, 7);
    node->callAddTwoInts(1, 2);
    rclcpp::spin(node);
    rclcpp::shutdown();
    return 0;
}
```

Rebuild `my_cpp_pkg`, source, and re-run **Terminal 2**:

```bash
cd ~/ros2_ws
colcon build --packages-select my_cpp_pkg
source install/setup.bash
ros2 run my_cpp_pkg add_two_ints_client
```

**Expected output (Terminal 2):**

```text
[INFO] [1700000000.125000000] [add_two_ints_client]: Sum: 15
[INFO] [1700000000.126000000] [add_two_ints_client]: Sum: 19
[INFO] [1700000000.127000000] [add_two_ints_client]: Sum: 3
```

Stop both terminals with `Ctrl + C`.

---

### Introspecting Services with ROS 2 CLI & `rqt`

Start the service server in **Terminal 1** so we have an active service to inspect:

```bash
ros2 run my_cpp_pkg add_two_ints_server
```

Run the following `ros2 service` commands in **Terminal 2** (keep Terminal 1 running).

| Command                                                 | Purpose                                                    |
| ------------------------------------------------------- | ---------------------------------------------------------- |
| `ros2 service list`                                     | List all currently active services                         |
| `ros2 service type /add_two_ints`                       | Show the service interface type (note: `type`, not `info`) |
| `ros2 interface show example_interfaces/srv/AddTwoInts` | Show the request and response fields separated by `---`    |
| `ros2 service call <service> <type> <yaml_request>`     | Call a service directly from the terminal                  |

#### 1. List Services & Inspect Types

```bash
ros2 service list
```

**Expected output:**

```text
/add_two_ints
/add_two_ints_server/describe_parameters
/add_two_ints_server/get_parameter_types
/add_two_ints_server/get_parameters
/add_two_ints_server/get_type_description
/add_two_ints_server/list_parameters
/add_two_ints_server/set_parameters
/add_two_ints_server/set_parameters_atomically
```

> Every ROS 2 node automatically creates ~7 built-in services for parameters and type descriptions (`/<node_name>/*_parameters`, `get_type_description`). Filter those out to see the application services you created (`/add_two_ints`).

Check the service type (unlike topics which use `ros2 topic info`, services use `ros2 service type`):

```bash
ros2 service type /add_two_ints
```

**Expected output:**

```text
example_interfaces/srv/AddTwoInts
```

#### 2. Call a Service from the Terminal (`ros2 service call`)

Use Tab autocompletion for the service name and interface type, and pass the YAML request inside double quotes. Include a space after each colon (`a: 3`, not `a:3`):

```bash
ros2 service call /add_two_ints example_interfaces/srv/AddTwoInts "{a: 3, b: 7}"
```

Any omitted request fields automatically default to `0` (for numbers) or `""` (for strings):

```bash
ros2 service call /add_two_ints example_interfaces/srv/AddTwoInts "{a: 5}"
```

**Expected output:**

```text
requester: making request: example_interfaces.srv.AddTwoInts_Request(a=5, b=0)

response:
example_interfaces.srv.AddTwoInts_Response(sum=5)
```

#### 3. Call Services Graphically with `rqt`

Launch `rqt` in **Terminal 2**:

```bash
rqt
```

In the `rqt` menu, open **Plugins → Services → Service Caller**:

1. Select `/add_two_ints` from the **Service** dropdown.
2. Double-click the `a` and `b` expression values in the request table to enter numbers (e.g., `4` and `3`).
3. Click **Call** to send the request and view the response directly in the GUI.

Stop `rqt` and `add_two_ints_server` with `Ctrl + C`.

---

### Remapping Services at Runtime

Just like node names and topic names, service names can be remapped at launch time using `--ros-args -r <old_service>:=<new_service>` without modifying or recompiling code.

#### 1. Remap the Service Server

Start `add_two_ints_server` with `/add_two_ints` remapped to `/abc`:

```bash
# Terminal 1
ros2 run my_py_pkg add_two_ints_server --ros-args -r add_two_ints:=abc
```

Verify in **Terminal 2**:

```bash
ros2 service list
```

**Expected output:**

```text
/abc
/add_two_ints_server/describe_parameters
...
```

#### 2. Match the Client by Remapping Its Service Name

Running the client without remapping fails to find the server because it still looks for `/add_two_ints`:

```bash
# Terminal 2 (without remapping — stays waiting)
ros2 run my_py_pkg add_two_ints_client_no_oop
```

**Expected output (Terminal 2):**

```text
[WARN] [1700000000.123456789] [add_two_ints_client_no_oop]: Waiting for Add Two Ints server...
```

Press `Ctrl + C`, then remap the client's service name to `abc` so both sides match:

```bash
# Terminal 2 (with remapping)
ros2 run my_py_pkg add_two_ints_client_no_oop --ros-args -r add_two_ints:=abc
```

**Expected output (Terminal 2):**

```text
[INFO] [1700000000.125000000] [add_two_ints_client_no_oop]: 3 + 8 = 11
```

Stop Terminal 1 with `Ctrl + C`.

---

### Experimenting with Services in `turtlesim`

Use `ros2 service` and `ros2 interface` to discover and control `turtlesim` services directly from the CLI.

#### 1. Start `turtlesim` & Discover Application Services

```bash
# Terminal 1
ros2 run turtlesim turtlesim_node

# Terminal 2
ros2 run turtlesim turtle_teleop_key
```

Move the turtle around in **Terminal 2** to draw a trace on the canvas, then list active services in **Terminal 3**:

```bash
ros2 service list
```

Ignoring the auto-generated parameter/type services for `/turtlesim` and `/teleop_turtle`, `turtlesim` exposes seven application services (all named with verbs):

```text
/clear
/kill
/reset
/spawn
/turtle1/set_pen
/turtle1/teleport_absolute
/turtle1/teleport_relative
```

#### 2. Clear the Canvas (`/clear`)

Inspect `/clear`'s type and interface:

```bash
ros2 service type /clear
ros2 interface show std_srvs/srv/Empty
```

**Expected output:**

```text
std_srvs/srv/Empty

---
```

`std_srvs/srv/Empty` has an empty request and an empty response (`---` alone). Call `/clear` to erase the turtle's trail:

```bash
ros2 service call /clear std_srvs/srv/Empty "{}"
```

The trail disappears immediately and `turtlesim_node` logs `Clearing turtlesim.`.

#### 3. Spawn a Second Turtle (`/spawn`)

Inspect `/spawn`'s type and interface:

```bash
ros2 service type /spawn
ros2 interface show turtlesim/srv/Spawn
```

**Expected output:**

```text
float32 x
float32 y
float32 theta
string name # Optional. A unique name will be created and returned if this is empty
---
string name
```

Spawn a second turtle named `my_turtle` near the center (`x: 5.0, y: 5.0`) facing right (`theta` omitted, defaults to `0.0`):

```bash
ros2 service call /spawn turtlesim/srv/Spawn "{x: 5.0, y: 5.0, name: 'my_turtle'}"
```

**Expected output:**

```text
response:
turtlesim.srv.Spawn_Response(name='my_turtle')
```

A second turtle appears at `(5.0, 5.0)` in the `turtlesim` window.

#### 4. Remove Turtles (`/kill`)

Inspect `/kill`'s interface and remove both `my_turtle` and the original `turtle1`:

```bash
ros2 service type /kill
ros2 interface show turtlesim/srv/Kill
```

**Expected output:**

```text
string name
---
```

```bash
ros2 service call /kill turtlesim/srv/Kill "{name: 'my_turtle'}"
ros2 service call /kill turtlesim/srv/Kill "{name: 'turtle1'}"
```

Both turtles vanish from the window. Stop all terminals with `Ctrl + C`.

---

### Activity: Add Reset Counter Service to `number_counter`

Extend the `number_counter` node from the previous section—which subscribes to `/number` and publishes the running total to `/number_count`—by adding a `/reset_counter` service server inside the same node.

![Number Publisher and Counter Pipeline for Reset Service Activity](images/services-activity.webp "Number Publisher and Counter Pipeline for Reset Service Activity")

- Interface: `example_interfaces/srv/SetBool`
- Service name: `reset_counter`
- Behavior: When a client sends `data: true`, reset `counter_` to `0` and reply with `success: true`; when `data: false`, leave `counter_` untouched and reply with `success: false`.

#### 1. Inspect `SetBool`

```bash
ros2 interface show example_interfaces/srv/SetBool
```

**Expected output:**

```text
bool data # e.g. for hardware enabling / disabling
---
bool success   # indicate successful run of triggered service
string message # informational, e.g. for error messages
```

#### 2. Python Solution (`my_py_pkg/number_counter.py`)

Update `number_counter.py` to import `SetBool`, create `self.reset_counter_service_` in `__init__`, and handle requests in `callback_reset_counter`. No `setup.py` or `package.xml` changes are needed because `number_counter` and `example_interfaces` are already registered.

##### **UPDATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/number_counter.py`

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from example_interfaces.msg import Int64
from example_interfaces.srv import SetBool

class NumberCounterNode(Node):
    def __init__(self):
        super().__init__("number_counter")
        self.counter_ = 0
        self.number_count_publisher_ = self.create_publisher(
            Int64, "number_count", 10)
        self.number_subscriber_ = self.create_subscription(
            Int64, "number", self.callback_number, 10)
        self.reset_counter_service_ = self.create_service(
            SetBool, "reset_counter", self.callback_reset_counter)
        self.get_logger().info("Number Counter has been started.")

    def callback_number(self, msg: Int64):
        self.counter_ += msg.data
        new_msg = Int64()
        new_msg.data = self.counter_
        self.number_count_publisher_.publish(new_msg)

    def callback_reset_counter(self, request: SetBool.Request, response: SetBool.Response):
        if request.data:
            self.counter_ = 0
            response.success = True
            response.message = "Counter has been reset"
        else:
            response.success = False
            response.message = "Counter has not been reset"
        return response


def main(args=None):
    rclpy.init(args=args)
    node = NumberCounterNode()
    rclpy.spin(node)
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

#### 3. Build, Run & Verify `/reset_counter`

Build `my_py_pkg` (with `--symlink-install`), source, and launch the pipeline across three terminals:

```bash
cd ~/ros2_ws
colcon build --packages-select my_py_pkg --symlink-install
source install/setup.bash
```

```bash
# Terminal 1
ros2 run my_py_pkg number_publisher

# Terminal 2
ros2 run my_py_pkg number_counter

# Terminal 3
ros2 topic echo /number_count
```

In **Terminal 4**, verify `/reset_counter` is active, inspect its type, and test both `true` and `false` requests while watching `/number_count` in **Terminal 3**:

```bash
ros2 service list
ros2 service type /reset_counter
ros2 service call /reset_counter example_interfaces/srv/SetBool "{data: true}"
```

**Expected output (Terminal 4 — `data: true`):**

```text
response:
example_interfaces.srv.SetBool_Response(success=True, message='Counter has been reset')
```

In **Terminal 3**, `/number_count` drops back to `2`, `4`, `6`, ... immediately. Now test `data: false`:

```bash
ros2 service call /reset_counter example_interfaces/srv/SetBool "{data: false}"
```

**Expected output (Terminal 4 — `data: false`):**

```text
response:
example_interfaces.srv.SetBool_Response(success=False, message='Counter has not been reset')
```

In **Terminal 3**, the running count continues uninterrupted. Stop all terminals with `Ctrl + C`.

#### 4. Complete C++ Solution (`my_cpp_pkg/src/number_counter.cpp`)

Below is the equivalent C++ implementation combining a publisher, subscriber, and service server inside `NumberCounterNode`. (`number_counter` and `example_interfaces` are already configured in `CMakeLists.txt` and `package.xml`.)

##### **UPDATED** `~/ros2_ws/src/my_cpp_pkg/src/number_counter.cpp`

```cpp
#include "rclcpp/rclcpp.hpp"
#include "example_interfaces/msg/int64.hpp"
#include "example_interfaces/srv/set_bool.hpp"

using namespace std::placeholders;

class NumberCounterNode : public rclcpp::Node
{
public:
    NumberCounterNode() : Node("number_counter"), counter_(0)
    {
        counter_publisher_ = this->create_publisher<example_interfaces::msg::Int64>("number_count", 10);
        number_subscriber_ = this->create_subscription<example_interfaces::msg::Int64>(
            "number", 10, std::bind(&NumberCounterNode::callbackNumber, this, _1));
        reset_number_service_ = this->create_service<example_interfaces::srv::SetBool>(
            "reset_counter",
            std::bind(&NumberCounterNode::callbackResetCounter, this, _1, _2));
        RCLCPP_INFO(this->get_logger(), "Number Counter has been started.");
    }

private:
    void callbackNumber(const example_interfaces::msg::Int64::SharedPtr msg)
    {
        counter_ += msg->data;
        auto newMsg = example_interfaces::msg::Int64();
        newMsg.data = counter_;
        counter_publisher_->publish(newMsg);
    }

    void callbackResetCounter(const example_interfaces::srv::SetBool::Request::SharedPtr request,
                              const example_interfaces::srv::SetBool::Response::SharedPtr response)
    {
        if (request->data)
        {
            counter_ = 0;
            response->success = true;
            response->message = "Counter has been reset";
        }
        else
        {
            response->success = false;
            response->message = "Counter has not been reset";
        }
    }

    int counter_;
    rclcpp::Publisher<example_interfaces::msg::Int64>::SharedPtr counter_publisher_;
    rclcpp::Subscription<example_interfaces::msg::Int64>::SharedPtr number_subscriber_;
    rclcpp::Service<example_interfaces::srv::SetBool>::SharedPtr reset_number_service_;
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

Build `my_cpp_pkg`, source, and verify with the same `ros2 service call` checks (you can even run the Python `number_publisher` alongside the C++ `number_counter`):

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

# Terminal 4
ros2 service call /reset_counter example_interfaces/srv/SetBool "{data: true}"
```

Stop all terminals with `Ctrl + C`.

---

## Custom ROS 2 Interfaces

### What are ROS 2 Interfaces?

In previous sections, you used built-in interfaces such as `example_interfaces/msg/String`, `example_interfaces/msg/Int64`, and `example_interfaces/srv/AddTwoInts` to communicate between nodes.

- A **topic** is defined by a **name** and a **message definition** (`.msg`), which describes the data structure sent over the topic.
- A **service** is defined by a **name** and a **service definition** (`.srv`), which pairs one message definition for the **request** and one for the **response**, separated by `---`.

Think of topics and services as the **transport layer** (like a postal carrier), while interfaces (`.msg` and `.srv`) are the **content** inside the letters.

#### How Interfaces Become Code

When you run `colcon build`, ROS 2's `rosidl` code-generation pipeline parses your plain-text `.msg` and `.srv` files and automatically generates language-specific source files (Python modules and C++ `.hpp` headers). That is why you can directly `import` a message in Python or `#include` its header in C++.

#### Primitive Data Types & Language Mapping

Message and service definitions support primitive types, fixed/unbounded arrays (`type[]`), and nested messages from the same or other packages:

| `.msg` / `.srv` Type | C++ Equivalent        | Python Equivalent | Notes                                  |
| -------------------- | --------------------- | ----------------- | -------------------------------------- |
| `bool`               | `bool`                | `bool`            | `true` / `false` (`True` / `False`)    |
| `int64`              | `int64_t`             | `int`             | Also `int8`, `int16`, `int32`, `uint*` |
| `float64`            | `double`              | `float`           | Also `float32` (`float` in C++)        |
| `string`             | `std::string`         | `str`             | UTF-8 text                             |
| `<type>[]`           | `std::vector<<type>>` | `list`            | Dynamic array (e.g., `int64[]`)        |

> **Nesting rule:** You can embed a `.msg` inside another `.msg` or inside a `.srv`, but you **cannot** embed a `.srv` inside another `.srv`.

#### Standard & Common Interface Packages

Before creating a custom interface, check whether a standard ROS 2 package already fits your hardware or sensor data (for example, in `ros2/example_interfaces` or `ros2/common_interfaces` on GitHub):

| Package              | Example Interfaces                                                     | Typical Use Case                                        |
| -------------------- | ---------------------------------------------------------------------- | ------------------------------------------------------- |
| `example_interfaces` | `Int64`, `String`, `AddTwoInts`, `SetBool`                             | Simple primitives, learning, and basic service triggers |
| `std_srvs`           | `Empty`, `SetBool`, `Trigger`                                          | Generic empty or boolean service triggers               |
| `geometry_msgs`      | `Twist` (`Vector3 linear`, `Vector3 angular`), `Pose`                  | Mobile robot velocity commands and poses                |
| `sensor_msgs`        | `JointState` (`std_msgs/Header` + arrays), `Image`, `Imu`, `LaserScan` | Robotic arm encoders, cameras, IMUs, and lidars         |

If a common interface package (such as `shape_msgs`) is not yet installed, install it via `apt` by replacing underscores with dashes:

```bash
sudo apt install ros-jazzy-shape-msgs
```

Inspect a few standard composite interfaces from the terminal to see how existing `.msg` files reuse other messages and arrays:

```bash
ros2 interface show geometry_msgs/msg/Twist
ros2 interface show sensor_msgs/msg/JointState
```

**Expected output (`geometry_msgs/msg/Twist`):**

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

---

### Create and Build Your First Custom `.msg`

Instead of scattering `.msg` and `.srv` files across your Python or C++ packages, place **all** custom interfaces in one dedicated CMake interface package (conventionally `<app_name>_interfaces`). You only need to configure this package once—any Python or C++ node in your workspace can then depend on it cleanly without circular dependencies.

#### 1. Create the Dedicated `my_robot_interfaces` Package

Create `my_robot_interfaces` inside `~/ros2_ws/src` (omitting `--build-type` defaults to `ament_cmake`) and remove the unused `include/` and `src/` folders:

```bash
cd ~/ros2_ws/src
ros2 pkg create my_robot_interfaces
cd my_robot_interfaces
rm -rf include src
```

#### 2. Configure `package.xml` & `CMakeLists.txt`

Add the three `rosidl` tags required for interface generation to `package.xml`:

- `<buildtool_depend>rosidl_default_generators</buildtool_depend>`
- `<exec_depend>rosidl_default_runtime</exec_depend>`
- `<member_of_group>rosidl_interface_packages</member_of_group>`

##### **UPDATED** `~/ros2_ws/src/my_robot_interfaces/package.xml`

```xml
<?xml version="1.0"?>
<?xml-model href="http://download.ros.org/schema/package_format3.xsd" schematypens="http://www.w3.org/2001/XMLSchema"?>
<package format="3">
  <name>my_robot_interfaces</name>
  <version>0.0.0</version>
  <description>TODO: Package description</description>
  <maintainer email="ed@todo.todo">ed</maintainer>
  <license>TODO: License declaration</license>

  <buildtool_depend>ament_cmake</buildtool_depend>

  <buildtool_depend>rosidl_default_generators</buildtool_depend>
  <exec_depend>rosidl_default_runtime</exec_depend>
  <member_of_group>rosidl_interface_packages</member_of_group>

  <test_depend>ament_lint_auto</test_depend>
  <test_depend>ament_lint_common</test_depend>

  <export>
    <build_type>ament_cmake</build_type>
  </export>
</package>
```

Clean up `CMakeLists.txt` (remove the unused testing boilerplate) and configure `find_package(rosidl_default_generators REQUIRED)`, `rosidl_generate_interfaces(...)`, and `ament_export_dependencies(rosidl_default_runtime)`:

##### **UPDATED** `~/ros2_ws/src/my_robot_interfaces/CMakeLists.txt`

```cmake
cmake_minimum_required(VERSION 3.8)
project(my_robot_interfaces)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

# find dependencies
find_package(ament_cmake REQUIRED)
find_package(rosidl_default_generators REQUIRED)

rosidl_generate_interfaces(${PROJECT_NAME}
)

ament_export_dependencies(rosidl_default_runtime)

ament_package()
```

#### 3. Create `HardwareStatus.msg` & Register It

Create a `msg/` directory inside `my_robot_interfaces/` and add `HardwareStatus.msg`:

```bash
cd ~/ros2_ws/src/my_robot_interfaces
mkdir msg
touch msg/HardwareStatus.msg
```

Follow the ROS 2 naming rules for interface files and fields:

- **Filename:** Use `UpperCamelCase` with no underscores, dashes, or redundant `Msg`/`Message` suffixes (e.g., `HardwareStatus.msg`, not `hardware_status.msg` or `HardwareStatusMsg.msg`).
- **Field names:** Write one `<type> <snake_case_name>` per line with no commas or semicolons.

##### **CREATED** `~/ros2_ws/src/my_robot_interfaces/msg/HardwareStatus.msg`

```text
float64 temperature
bool are_motors_ready
string debug_message
```

Register `"msg/HardwareStatus.msg"` inside `rosidl_generate_interfaces` in `CMakeLists.txt`:

##### **UPDATED** `~/ros2_ws/src/my_robot_interfaces/CMakeLists.txt`

```cmake
rosidl_generate_interfaces(${PROJECT_NAME}
  "msg/HardwareStatus.msg"
)
```

#### 4. Build, Source & Verify with `ros2 interface show`

Build `my_robot_interfaces` from the workspace root, source the workspace, and confirm ROS 2 recognizes the new message before writing any node code:

```bash
cd ~/ros2_ws
colcon build --packages-select my_robot_interfaces
source install/setup.bash
ros2 interface show my_robot_interfaces/msg/HardwareStatus
```

**Expected output:**

```text
float64 temperature
bool are_motors_ready
string debug_message
```

> **Important:** Make sure `ros2 interface show my_robot_interfaces/msg/HardwareStatus` prints your fields before moving on. If it fails, re-check `package.xml`, `CMakeLists.txt`, and run `source install/setup.bash`.

---

### Use Your Custom `.msg` in a Python Node

Create a publisher node `hardware_status_publisher.py` in `my_py_pkg` that publishes `HardwareStatus` messages on `/hardware_status` every second.

#### 1. Create the File & Refresh VS Code Environment

```bash
cd ~/ros2_ws/src/my_py_pkg/my_py_pkg
touch hardware_status_publisher.py
chmod +x hardware_status_publisher.py
```

> **VS Code IntelliSense tip:** If VS Code was already open before you built `my_robot_interfaces`, `from my_robot_interfaces.msg import HardwareStatus` may show an unresolved import warning. Close VS Code completely, open a fresh terminal (or run `source ~/ros2_ws/install/setup.bash`), and relaunch VS Code from `~/ros2_ws/src` (`code .`) so the Python/ROS extensions pick up the newly built interface.

#### 2. Add Dependency, Write Node & Register Executable

Add `<depend>my_robot_interfaces</depend>` to `my_py_pkg/package.xml`:

##### **UPDATED** `~/ros2_ws/src/my_py_pkg/package.xml`

```xml
  <depend>rclpy</depend>
  <depend>example_interfaces</depend>
  <depend>my_robot_interfaces</depend>
```

Write `hardware_status_publisher.py` using the OOP node template:

##### **CREATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/hardware_status_publisher.py`

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from my_robot_interfaces.msg import HardwareStatus


class HardwareStatusPublisherNode(Node):
    def __init__(self):
        super().__init__("hardware_status_publisher")
        self.hw_status_pub_ = self.create_publisher(HardwareStatus, "hardware_status", 10)
        self.timer_ = self.create_timer(1.0, self.publish_hw_status)
        self.get_logger().info("Hw status publisher has been started.")

    def publish_hw_status(self):
        msg = HardwareStatus()
        msg.temperature = 43.7
        msg.are_motors_ready = True
        msg.debug_message = "Nothing special"
        self.hw_status_pub_.publish(msg)


def main(args=None):
    rclpy.init(args=args)
    node = HardwareStatusPublisherNode()
    rclpy.spin(node)
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

Register the `hw_status_publisher` entry point in `my_py_pkg/setup.py`:

##### **UPDATED** `~/ros2_ws/src/my_py_pkg/setup.py`

```python
    entry_points={
        'console_scripts': [
            "py_node = my_py_pkg.my_first_node:main",
            "robot_news_station = my_py_pkg.robot_news_station:main",
            "smartphone = my_py_pkg.smartphone:main",
            "number_publisher = my_py_pkg.number_publisher:main",
            "number_counter = my_py_pkg.number_counter:main",
            "add_two_ints_server = my_py_pkg.add_two_ints_server:main",
            "add_two_ints_client_no_oop = my_py_pkg.add_two_ints_client_no_oop:main",
            "add_two_ints_client = my_py_pkg.add_two_ints_client:main",
            "hw_status_publisher = my_py_pkg.hardware_status_publisher:main"
        ],
    },
```

#### 3. Build, Source All Terminals & Verify Output

```bash
cd ~/ros2_ws
colcon build --packages-select my_py_pkg --symlink-install
source install/setup.bash
```

In **Terminal 1**, start the publisher:

```bash
ros2 run my_py_pkg hw_status_publisher
```

**Expected output (Terminal 1):**

```text
[INFO] [1700000000.123456789] [hardware_status_publisher]: Hw status publisher has been started.
```

In **Terminal 2**, make sure the workspace is sourced (or open a fresh terminal so `~/.bashrc` sources the newly built interface), then echo `/hardware_status`:

```bash
source ~/ros2_ws/install/setup.bash
ros2 topic list
ros2 topic echo /hardware_status
```

**Expected output (Terminal 2):**

```text
temperature: 43.7
are_motors_ready: true
debug_message: Nothing special
---
temperature: 43.7
are_motors_ready: true
debug_message: Nothing special
---
```

> If `ros2 topic echo /hardware_status` reports an invalid/unknown message type, that terminal was opened **before** you built `my_robot_interfaces`. Run `source ~/ros2_ws/install/setup.bash` (or close and reopen your terminals) and retry.

Stop both terminals with `Ctrl + C`.

---

### Use Your Custom `.msg` in a C++ Node

Implement the equivalent publisher in `my_cpp_pkg` to see how `UpperCamelCase` message filenames map to `snake_case` C++ headers.

#### 1. Create `hardware_status_publisher.cpp` & Configure VS Code C++ Include Path

```bash
cd ~/ros2_ws/src/my_cpp_pkg/src
touch hardware_status_publisher.cpp
```

When ROS 2 generates C++ headers for `HardwareStatus.msg`, every uppercase boundary becomes an underscore in the header filename:

```cpp
#include "my_robot_interfaces/msg/hardware_status.hpp"
```

> **VS Code C++ IntelliSense tip:** By default, `.vscode/c_cpp_properties.json` (in `~/ros2_ws/src/.vscode/`) only includes `/opt/ros/jazzy/include/**`, not packages installed in your workspace. To enable autocompletion for all interfaces in `my_robot_interfaces`, find the install include directory (`realpath ~/ros2_ws/install/my_robot_interfaces/include`) and add it to `includePath` (replace `ed` with your Linux username):
>
> ```json
> "includePath": [
>     "/opt/ros/jazzy/include/**",
>     "/home/ed/ros2_ws/install/my_robot_interfaces/include/**"
> ]
> ```
>
> You only need to add this path once per custom interface package (as long as you always launch `code .` from `~/ros2_ws/src`).

##### **CREATED** `~/ros2_ws/src/my_cpp_pkg/src/hardware_status_publisher.cpp`

```cpp
#include "rclcpp/rclcpp.hpp"
#include "my_robot_interfaces/msg/hardware_status.hpp"

using namespace std::chrono_literals;

class HardwareStatusPublisherNode : public rclcpp::Node
{
public:
    HardwareStatusPublisherNode() : Node("hardware_status_publisher")
    {
        pub_ = this->create_publisher<my_robot_interfaces::msg::HardwareStatus>(
            "hardware_status", 10);
        timer_ = this->create_wall_timer(
            1s,
            std::bind(&HardwareStatusPublisherNode::publishHardwareStatus, this));
        RCLCPP_INFO(this->get_logger(), "Hardware status publisher has been started");
    }

private:
    void publishHardwareStatus()
    {
        auto msg = my_robot_interfaces::msg::HardwareStatus();
        msg.temperature = 57.2;
        msg.are_motors_ready = false;
        msg.debug_message = "Motors are too hot!";
        pub_->publish(msg);
    }

    rclcpp::Publisher<my_robot_interfaces::msg::HardwareStatus>::SharedPtr pub_;
    rclcpp::TimerBase::SharedPtr timer_;
};

int main(int argc, char **argv)
{
    rclcpp::init(argc, argv);
    auto node = std::make_shared<HardwareStatusPublisherNode>();
    rclcpp::spin(node);
    rclcpp::shutdown();
    return 0;
}
```

#### 2. Update `package.xml` & `CMakeLists.txt`

Add `<depend>my_robot_interfaces</depend>` to `my_cpp_pkg/package.xml`:

##### **UPDATED** `~/ros2_ws/src/my_cpp_pkg/package.xml`

```xml
  <depend>rclcpp</depend>
  <depend>example_interfaces</depend>
  <depend>my_robot_interfaces</depend>
```

Find `my_robot_interfaces`, declare `hw_status_publisher`, link its dependencies, and add it to `install(TARGETS ...)` in `my_cpp_pkg/CMakeLists.txt`:

##### **UPDATED** `~/ros2_ws/src/my_cpp_pkg/CMakeLists.txt`

```cmake
find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(example_interfaces REQUIRED)
find_package(my_robot_interfaces REQUIRED)
...
add_executable(hw_status_publisher src/hardware_status_publisher.cpp)
ament_target_dependencies(hw_status_publisher rclcpp my_robot_interfaces)

install(TARGETS
  cpp_node
  robot_news_station
  smartphone
  number_publisher
  number_counter
  add_two_ints_server
  add_two_ints_client_no_oop
  add_two_ints_client
  hw_status_publisher
  DESTINATION lib/${PROJECT_NAME}
)
```

#### 3. Build, Run & Verify Output

```bash
cd ~/ros2_ws
colcon build --packages-select my_cpp_pkg
source install/setup.bash
```

In **Terminal 1**, start the C++ publisher:

```bash
ros2 run my_cpp_pkg hw_status_publisher
```

**Expected output (Terminal 1):**

```text
[INFO] [1700000000.123456789] [hardware_status_publisher]: Hardware status publisher has been started
```

In **Terminal 2**, inspect the topic type and live values:

```bash
ros2 topic info /hardware_status
ros2 topic echo /hardware_status
```

**Expected output (Terminal 2):**

```text
Type: my_robot_interfaces/msg/HardwareStatus
Publisher count: 1
Subscription count: 0
```

```text
temperature: 57.2
are_motors_ready: false
debug_message: Motors are too hot!
---
```

Stop both terminals with `Ctrl + C`.

---

### Create and Build Your First Custom `.srv`

Because `my_robot_interfaces` is already configured with `rosidl_default_generators` and `rosidl_default_runtime`, adding a custom service only requires creating a `.srv` file and adding one line to `CMakeLists.txt`.

#### 1. Create `ComputeRectangleArea.srv`

Create a `srv/` directory inside `my_robot_interfaces/` and add `ComputeRectangleArea.srv`:

```bash
cd ~/ros2_ws/src/my_robot_interfaces
mkdir srv
touch srv/ComputeRectangleArea.srv
```

- **Naming convention:** Start `.srv` filenames with a **verb** in `UpperCamelCase` (since services perform an action or computation, e.g., `ComputeRectangleArea.srv`, `SetLed.srv`) and omit redundant `Srv`/`Service` suffixes.
- **Separator:** Always include `---` between the request fields (top) and response fields (bottom)—even if one or both sides are empty.

##### **CREATED** `~/ros2_ws/src/my_robot_interfaces/srv/ComputeRectangleArea.srv`

```text
float64 length
float64 width
---
float64 area
```

#### 2. Register in `CMakeLists.txt`, Build & Verify

Add `"srv/ComputeRectangleArea.srv"` on its own line (no commas) inside `rosidl_generate_interfaces`:

##### **UPDATED** `~/ros2_ws/src/my_robot_interfaces/CMakeLists.txt`

```cmake
rosidl_generate_interfaces(${PROJECT_NAME}
  "msg/HardwareStatus.msg"
  "srv/ComputeRectangleArea.srv"
)
```

Build `my_robot_interfaces`, source the workspace, and inspect the generated service interface:

```bash
cd ~/ros2_ws
colcon build --packages-select my_robot_interfaces
source install/setup.bash
ros2 interface show my_robot_interfaces/srv/ComputeRectangleArea
```

**Expected output:**

```text
float64 length
float64 width
---
float64 area
```

> If `colcon build` prints a warning about messages/services already existing in an underlying overlay when rebuilding the same workspace, you can safely ignore it as long as you always build in `~/ros2_ws`.

You can now use `ComputeRectangleArea` in either language just like built-in services:

- **Python:** `from my_robot_interfaces.srv import ComputeRectangleArea`
- **C++:** `#include "my_robot_interfaces/srv/compute_rectangle_area.hpp"`

---

### Introspect Interfaces with the `ros2` Command Line

All `ros2 interface` commands work identically for pre-installed packages (`example_interfaces`, `sensor_msgs`, `geometry_msgs`) and your custom workspace packages (`my_robot_interfaces`)—provided the terminal is sourced after your latest build.

| Command                                | Purpose                                                    |
| -------------------------------------- | ---------------------------------------------------------- |
| `ros2 interface list`                  | List every installed/sourced `.msg`, `.srv`, and `.action` |
| `ros2 interface package <pkg_name>`    | List all interfaces belonging to a specific package        |
| `ros2 interface show <interface_type>` | Print the full field definition of a `.msg` or `.srv`      |

#### 1. Discover Available Interfaces (`list`, `package`, `show`)

```bash
ros2 interface list
ros2 interface package my_robot_interfaces
ros2 interface package sensor_msgs
ros2 interface show sensor_msgs/msg/MagneticField
```

**Expected output (`ros2 interface package my_robot_interfaces`):**

```text
my_robot_interfaces/msg/HardwareStatus
my_robot_interfaces/srv/ComputeRectangleArea
```

#### 2. Discover Interfaces Used by Active Nodes

When a node is running, you can inspect which interface its topics or services use from either `ros2 node info` or the dedicated topic/service commands:

```bash
# Terminal 1 (test with a topic publisher)
ros2 run my_cpp_pkg hw_status_publisher

# Terminal 2
ros2 node list
ros2 node info /hardware_status_publisher
ros2 topic info /hardware_status
```

Stop Terminal 1 (`Ctrl + C`), then repeat with a service server (`add_two_ints_server`):

```bash
# Terminal 1
ros2 run my_cpp_pkg add_two_ints_server

# Terminal 2
ros2 node info /add_two_ints_server
ros2 service list
ros2 service type /add_two_ints
```

Stop Terminal 1 with `Ctrl + C`.

---

### Activity: Battery & LED Panel System

Build a complete two-node system combining a custom `.msg` topic, a custom `.srv` service, input validation, and a timed state machine.

![Battery and LED Panel Architecture](images/interfaces-activity.webp "Battery and LED Panel Architecture")

#### Specifications

- **Custom Interfaces (`my_robot_interfaces`):**
  - `LedStateArray.msg`: `int64[] led_states` (represents 3 LEDs initialized to `[0, 0, 0]`, where `0` = off and `1` = on).
  - `SetLed.srv`: Request `int64 led_number` (0-indexed: `0`, `1`, `2`) and `int64 state` (`0` or `1`); Response `bool success`.
- **`led_panel` node:**
  - Publishes the current LED array to `/led_panel_state` every `5.0` seconds **and** immediately whenever a valid `/set_led` request changes an LED.
  - Exposes the `/set_led` service server and validates both `led_number` and `state` before modifying `led_states`.
- **`battery` node:**
  - Simulates a 10-second battery cycle checked at `10 Hz` (`0.1s` timer): starts `"full"`, becomes `"empty"` after `4.0` seconds, returns to `"full"` after `6.0` seconds, and repeats.
  - Uses a `/set_led` service client to turn **on** the 3rd LED (`led_number = 2, state = 1`) when empty and turn it **off** (`led_number = 2, state = 0`) when full.

---

#### 1. Create `LedStateArray.msg` & Build `led_panel.py` (Publisher Step)

Create `LedStateArray.msg` in `~/ros2_ws/src/my_robot_interfaces/msg/` and register it in `CMakeLists.txt`:

```bash
cd ~/ros2_ws/src/my_robot_interfaces/msg
touch LedStateArray.msg
```

##### **CREATED** `~/ros2_ws/src/my_robot_interfaces/msg/LedStateArray.msg`

```text
int64[] led_states
```

##### **UPDATED** `~/ros2_ws/src/my_robot_interfaces/CMakeLists.txt`

```cmake
rosidl_generate_interfaces(${PROJECT_NAME}
  "msg/HardwareStatus.msg"
  "msg/LedStateArray.msg"
  "srv/ComputeRectangleArea.srv"
)
```

Build `my_robot_interfaces`, source all terminals (and restart VS Code from a sourced terminal so Pylance resolves `LedStateArray`), and verify:

```bash
cd ~/ros2_ws
colcon build --packages-select my_robot_interfaces
source install/setup.bash
ros2 interface show my_robot_interfaces/msg/LedStateArray
```

**Expected output:**

```text
int64[] led_states
```

Create `led_panel.py` first with only the `led_states_` array, publisher, and `5.0s` timer so you can verify `/led_panel_state` output before adding the service:

```bash
cd ~/ros2_ws/src/my_py_pkg/my_py_pkg
touch led_panel.py
chmod +x led_panel.py
```

##### **CREATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/led_panel.py`

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from my_robot_interfaces.msg import LedStateArray


class LEDPanelNode(Node):
    def __init__(self):
        super().__init__("led_panel")
        self.led_states_ = [0, 0, 0]
        self.led_states_pub_ = self.create_publisher(
            LedStateArray, "led_panel_state", 10)
        self.led_states_timer_ = self.create_timer(
            5.0, self.publish_led_states)
        self.get_logger().info("LED panel node has been started.")

    def publish_led_states(self):
        msg = LedStateArray()
        msg.led_states = self.led_states_
        self.led_states_pub_.publish(msg)


def main(args=None):
    rclpy.init(args=args)
    node = LEDPanelNode()
    rclpy.spin(node)
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

Register `led_panel` in `my_py_pkg/setup.py`:

##### **UPDATED** `~/ros2_ws/src/my_py_pkg/setup.py`

```python
            "hw_status_publisher = my_py_pkg.hardware_status_publisher:main",
            "led_panel = my_py_pkg.led_panel:main"
```

Build with `--symlink-install`, source, and verify the array topic:

```bash
cd ~/ros2_ws
colcon build --packages-select my_py_pkg --symlink-install
source install/setup.bash
```

```bash
# Terminal 1
ros2 run my_py_pkg led_panel

# Terminal 2
ros2 topic echo /led_panel_state
```

**Expected output (Terminal 2 — prints every 5 seconds):**

```text
led_states:
- 0
- 0
- 0
---
```

Stop both terminals with `Ctrl + C`.

---

#### 2. Create `SetLed.srv` & Add the Service Server to `led_panel.py` (Final Python Code)

Create `SetLed.srv` in `~/ros2_ws/src/my_robot_interfaces/srv/` and register it in `CMakeLists.txt`:

```bash
cd ~/ros2_ws/src/my_robot_interfaces/srv
touch SetLed.srv
```

##### **CREATED** `~/ros2_ws/src/my_robot_interfaces/srv/SetLed.srv`

```text
int64 led_number
int64 state
---
bool success
```

##### **UPDATED** `~/ros2_ws/src/my_robot_interfaces/CMakeLists.txt`

```cmake
rosidl_generate_interfaces(${PROJECT_NAME}
  "msg/HardwareStatus.msg"
  "msg/LedStateArray.msg"
  "srv/ComputeRectangleArea.srv"
  "srv/SetLed.srv"
)
```

Build `my_robot_interfaces`, restart/re-source terminals (and restart VS Code from a sourced terminal), and verify:

```bash
cd ~/ros2_ws
colcon build --packages-select my_robot_interfaces
source install/setup.bash
ros2 interface show my_robot_interfaces/srv/SetLed
```

**Expected output:**

```text
int64 led_number
int64 state
---
bool success
```

Update `led_panel.py` to add `self.set_led_service_` and `callback_set_led`. Validate that `0 <= led_number < len(self.led_states_)` and `state in [0, 1]`, and call `self.publish_led_states()` immediately after updating `self.led_states_[led_number]` so subscribers don't have to wait up to 5 seconds for the timer.

##### **UPDATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/led_panel.py`

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from my_robot_interfaces.msg import LedStateArray
from my_robot_interfaces.srv import SetLed


class LEDPanelNode(Node):
    def __init__(self):
        super().__init__("led_panel")
        self.led_states_ = [0, 0, 0]
        self.led_states_pub_ = self.create_publisher(
            LedStateArray, "led_panel_state", 10)
        self.led_states_timer_ = self.create_timer(
            5.0, self.publish_led_states)
        self.set_led_service_ = self.create_service(
            SetLed, "set_led", self.callback_set_led)
        self.get_logger().info("LED panel node has been started.")

    def publish_led_states(self):
        msg = LedStateArray()
        msg.led_states = self.led_states_
        self.led_states_pub_.publish(msg)

    def callback_set_led(self, request: SetLed.Request, response: SetLed.Response):
        led_number = request.led_number
        state = request.state

        if led_number >= len(self.led_states_) or led_number < 0:
            response.success = False
            return response

        if state not in [0, 1]:
            response.success = False
            return response

        self.led_states_[led_number] = state
        self.publish_led_states()
        response.success = True
        return response


def main(args=None):
    rclpy.init(args=args)
    node = LEDPanelNode()
    rclpy.spin(node)
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

Test `led_panel` directly from the CLI across three terminals (`--symlink-install` picks up the Python changes immediately):

```bash
# Terminal 1
ros2 run my_py_pkg led_panel

# Terminal 2
ros2 topic echo /led_panel_state

# Terminal 3 — test valid call, then invalid index and invalid state
ros2 service call /set_led my_robot_interfaces/srv/SetLed "{led_number: 0, state: 1}"
ros2 service call /set_led my_robot_interfaces/srv/SetLed "{led_number: 4, state: 1}"
ros2 service call /set_led my_robot_interfaces/srv/SetLed "{led_number: 0, state: 2}"
```

**Expected output (Terminal 3):**

```text
# Valid call ({led_number: 0, state: 1})
response:
my_robot_interfaces.srv.SetLed_Response(success=True)

# Invalid index ({led_number: 4, state: 1}) & invalid state ({led_number: 0, state: 2})
response:
my_robot_interfaces.srv.SetLed_Response(success=False)
```

In **Terminal 2**, `[1, 0, 0]` appears immediately after the first call without waiting 5 seconds. Stop all terminals with `Ctrl + C`.

---

#### 3. Create `battery.py` Incrementally (Timer Cycle First, Then Client)

Create `battery.py` inside `~/ros2_ws/src/my_py_pkg/my_py_pkg/`:

```bash
cd ~/ros2_ws/src/my_py_pkg/my_py_pkg
touch battery.py
chmod +x battery.py
```

##### Step 3a: Implement & Verify the 4s / 6s Battery State Machine

First build the `0.1s` timer, `get_current_time_seconds()` helper (`self.get_clock().now().seconds_nanoseconds()`), and `check_battery_state()` logic so you can verify the 10-second cycle before adding the service client:

##### **CREATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/battery.py`

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node


class BatteryNode(Node):
    def __init__(self):
        super().__init__("battery")
        self.battery_state_ = "full"
        self.last_time_battery_state_changed_ = self.get_current_time_seconds()
        self.battery_timer_ = self.create_timer(0.1, self.check_battery_state)
        self.get_logger().info("Battery node has been started.")

    def get_current_time_seconds(self):
        seconds, nanoseconds = self.get_clock().now().seconds_nanoseconds()
        return seconds + nanoseconds / 1000000000.0

    def check_battery_state(self):
        time_now = self.get_current_time_seconds()
        if self.battery_state_ == "full":
            if time_now - self.last_time_battery_state_changed_ > 4.0:
                self.battery_state_ = "empty"
                self.get_logger().info("Battery is empty! Charging...")
                self.last_time_battery_state_changed_ = time_now
        elif self.battery_state_ == "empty":
            if time_now - self.last_time_battery_state_changed_ > 6.0:
                self.battery_state_ = "full"
                self.get_logger().info("Battery is now full.")
                self.last_time_battery_state_changed_ = time_now


def main(args=None):
    rclpy.init(args=args)
    node = BatteryNode()
    rclpy.spin(node)
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

Register `battery` in `my_py_pkg/setup.py`:

##### **UPDATED** `~/ros2_ws/src/my_py_pkg/setup.py`

```python
    entry_points={
        'console_scripts': [
            "py_node = my_py_pkg.my_first_node:main",
            "robot_news_station = my_py_pkg.robot_news_station:main",
            "smartphone = my_py_pkg.smartphone:main",
            "number_publisher = my_py_pkg.number_publisher:main",
            "number_counter = my_py_pkg.number_counter:main",
            "add_two_ints_server = my_py_pkg.add_two_ints_server:main",
            "add_two_ints_client_no_oop = my_py_pkg.add_two_ints_client_no_oop:main",
            "add_two_ints_client = my_py_pkg.add_two_ints_client:main",
            "hw_status_publisher = my_py_pkg.hardware_status_publisher:main",
            "led_panel = my_py_pkg.led_panel:main",
            "battery = my_py_pkg.battery:main"
        ],
    },
```

Build with `--symlink-install`, source, and run `battery` alone to verify the 4s / 6s timestamps:

```bash
cd ~/ros2_ws
colcon build --packages-select my_py_pkg --symlink-install
source install/setup.bash
ros2 run my_py_pkg battery
```

**Expected output:**

```text
[INFO] [1700000000.000000000] [battery]: Battery node has been started.
[INFO] [1700000004.100000000] [battery]: Battery is empty! Charging...
[INFO] [1700000010.200000000] [battery]: Battery is now full.
[INFO] [1700000014.300000000] [battery]: Battery is empty! Charging...
```

Stop with `Ctrl + C`.

##### Step 3b: Add the `/set_led` Service Client (Final Python Code)

Import `SetLed`, create `self.set_led_client_`, and call `self.call_set_led(2, 1)` when empty and `self.call_set_led(2, 0)` when full:

##### **UPDATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/battery.py`

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from my_robot_interfaces.srv import SetLed


class BatteryNode(Node):
    def __init__(self):
        super().__init__("battery")
        self.battery_state_ = "full"
        self.last_time_battery_state_changed_ = self.get_current_time_seconds()
        self.battery_timer_ = self.create_timer(0.1, self.check_battery_state)
        self.set_led_client_ = self.create_client(SetLed, "set_led")
        self.get_logger().info("Battery node has been started.")

    def get_current_time_seconds(self):
        seconds, nanoseconds = self.get_clock().now().seconds_nanoseconds()
        return seconds + nanoseconds / 1000000000.0

    def check_battery_state(self):
        time_now = self.get_current_time_seconds()
        if self.battery_state_ == "full":
            if time_now - self.last_time_battery_state_changed_ > 4.0:
                self.battery_state_ = "empty"
                self.get_logger().info("Battery is empty! Charging...")
                self.call_set_led(2, 1)
                self.last_time_battery_state_changed_ = time_now
        elif self.battery_state_ == "empty":
            if time_now - self.last_time_battery_state_changed_ > 6.0:
                self.battery_state_ = "full"
                self.get_logger().info("Battery is now full.")
                self.call_set_led(2, 0)
                self.last_time_battery_state_changed_ = time_now

    def call_set_led(self, led_number, state):
        while not self.set_led_client_.wait_for_service(1.0):
            self.get_logger().warn("Waiting for Set Led service")

        request = SetLed.Request()
        request.led_number = led_number
        request.state = state

        future = self.set_led_client_.call_async(request)
        future.add_done_callback(self.callback_call_set_led)

    def callback_call_set_led(self, future):
        response: SetLed.Response = future.result()
        if response.success:
            self.get_logger().info("LED state was changed")
        else:
            self.get_logger().info("LED not changed")


def main(args=None):
    rclpy.init(args=args)
    node = BatteryNode()
    rclpy.spin(node)
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

Run the complete Python pipeline across three terminals:

```bash
# Terminal 1
ros2 run my_py_pkg led_panel

# Terminal 2
ros2 topic echo /led_panel_state

# Terminal 3
ros2 run my_py_pkg battery
```

**Expected output (Terminal 2 — `/led_panel_state`):**

```text
led_states:
- 0
- 0
- 0
---
led_states:
- 0
- 0
- 1
---
led_states:
- 0
- 0
- 0
---
```

**Expected output (Terminal 3 — `battery`):**

```text
[INFO] [1700000000.000000000] [battery]: Battery node has been started.
[INFO] [1700000004.100000000] [battery]: Battery is empty! Charging...
[INFO] [1700000004.105000000] [battery]: LED state was changed
[INFO] [1700000010.200000000] [battery]: Battery is now full.
[INFO] [1700000010.205000000] [battery]: LED state was changed
```

Stop all terminals with `Ctrl + C`.

---

#### 4. Complete C++ Solution (`my_cpp_pkg`)

Create `led_panel.cpp` and `battery.cpp` inside `~/ros2_ws/src/my_cpp_pkg/src/`:

```bash
cd ~/ros2_ws/src/my_cpp_pkg/src
touch led_panel.cpp battery.cpp
```

##### **CREATED** `~/ros2_ws/src/my_cpp_pkg/src/led_panel.cpp`

```cpp
#include "rclcpp/rclcpp.hpp"
#include "my_robot_interfaces/msg/led_state_array.hpp"
#include "my_robot_interfaces/srv/set_led.hpp"

using namespace std::chrono_literals;
using namespace std::placeholders;

class LedPanelNode : public rclcpp::Node
{
public:
    LedPanelNode() : Node("led_panel"), led_states_(3, 0)
    {
        led_states_publisher_ =
            this->create_publisher<my_robot_interfaces::msg::LedStateArray>("led_panel_state", 10);
        led_states_timer_ =
            this->create_wall_timer(5s, std::bind(&LedPanelNode::publishLedStates, this));
        set_led_service_ = this->create_service<my_robot_interfaces::srv::SetLed>(
            "set_led",
            std::bind(&LedPanelNode::callbackSetLed, this, _1, _2));
        RCLCPP_INFO(this->get_logger(), "Led panel node has been started");
    }

private:
    void publishLedStates()
    {
        auto msg = my_robot_interfaces::msg::LedStateArray();
        msg.led_states = led_states_;
        led_states_publisher_->publish(msg);
    }

    void callbackSetLed(const my_robot_interfaces::srv::SetLed::Request::SharedPtr request,
                        const my_robot_interfaces::srv::SetLed::Response::SharedPtr response)
    {
        int64_t led_number = request->led_number;
        int64_t state = request->state;

        if (led_number >= (int64_t)led_states_.size() || led_number < 0)
        {
            response->success = false;
            return;
        }

        if (state != 0 && state != 1)
        {
            response->success = false;
            return;
        }

        led_states_.at(led_number) = state;
        response->success = true;
        publishLedStates();
    }

    std::vector<int64_t> led_states_;

    rclcpp::Publisher<my_robot_interfaces::msg::LedStateArray>::SharedPtr led_states_publisher_;
    rclcpp::TimerBase::SharedPtr led_states_timer_;
    rclcpp::Service<my_robot_interfaces::srv::SetLed>::SharedPtr set_led_service_;
};

int main(int argc, char **argv)
{
    rclcpp::init(argc, argv);
    auto node = std::make_shared<LedPanelNode>();
    rclcpp::spin(node);
    rclcpp::shutdown();
    return 0;
}
```

In `battery.cpp`, `this->get_clock()->now().seconds()` returns the current time directly as a `double`, and `wait_for_service(1s)` runs in the constructor so the node waits for `/set_led` before starting the battery timer.

##### **CREATED** `~/ros2_ws/src/my_cpp_pkg/src/battery.cpp`

```cpp
#include "rclcpp/rclcpp.hpp"
#include "my_robot_interfaces/srv/set_led.hpp"

using namespace std::chrono_literals;
using namespace std::placeholders;

class BatteryNode : public rclcpp::Node
{
public:
    BatteryNode() : Node("battery"), battery_state_("full")
    {
        last_time_battery_state_changed_ = this->get_clock()->now().seconds();
        battery_timer_ = this->create_wall_timer(
            0.1s,
            std::bind(&BatteryNode::checkBatteryState, this));
        set_led_client_ = this->create_client<my_robot_interfaces::srv::SetLed>("set_led");
        while (!set_led_client_->wait_for_service(1s))
        {
            RCLCPP_WARN(this->get_logger(), "Waiting for Service Server to be up...");
        }
        RCLCPP_INFO(this->get_logger(), "Battery node has been started.");
    }

private:
    void checkBatteryState()
    {
        double time_now = this->get_clock()->now().seconds();
        if (battery_state_ == "full")
        {
            if (time_now - last_time_battery_state_changed_ > 4.0)
            {
                RCLCPP_INFO(this->get_logger(), "Battery is empty! Charging battery...");
                battery_state_ = "empty";
                last_time_battery_state_changed_ = time_now;
                callSetLed(2, 1);
            }
        }
        else
        {
            if (time_now - last_time_battery_state_changed_ > 6.0)
            {
                RCLCPP_INFO(this->get_logger(), "Battery is now full again.");
                battery_state_ = "full";
                last_time_battery_state_changed_ = time_now;
                callSetLed(2, 0);
            }
        }
    }

    void callSetLed(int led_number, int state)
    {
        auto request = std::make_shared<my_robot_interfaces::srv::SetLed::Request>();
        request->led_number = led_number;
        request->state = state;

        auto future = set_led_client_->async_send_request(
            request, std::bind(&BatteryNode::callbackCallSetLed, this, _1));
    }

    void callbackCallSetLed(rclcpp::Client<my_robot_interfaces::srv::SetLed>::SharedFuture future)
    {
        auto response = future.get();
        if (response->success) {
            RCLCPP_INFO(this->get_logger(), "LED state was changed");
        }
        else {
            RCLCPP_INFO(this->get_logger(), "LED not changed");
        }
    }

    std::string battery_state_;
    double last_time_battery_state_changed_;

    rclcpp::TimerBase::SharedPtr battery_timer_;
    rclcpp::Client<my_robot_interfaces::srv::SetLed>::SharedPtr set_led_client_;
};

int main(int argc, char **argv)
{
    rclcpp::init(argc, argv);
    auto node = std::make_shared<BatteryNode>();
    rclcpp::spin(node);
    rclcpp::shutdown();
    return 0;
}
```

Register `led_panel` and `battery` in `my_cpp_pkg/CMakeLists.txt`:

##### **UPDATED** `~/ros2_ws/src/my_cpp_pkg/CMakeLists.txt`

```cmake
add_executable(hw_status_publisher src/hardware_status_publisher.cpp)
ament_target_dependencies(hw_status_publisher rclcpp my_robot_interfaces)

add_executable(led_panel src/led_panel.cpp)
ament_target_dependencies(led_panel rclcpp my_robot_interfaces)

add_executable(battery src/battery.cpp)
ament_target_dependencies(battery rclcpp my_robot_interfaces)

install(TARGETS
  cpp_node
  robot_news_station
  smartphone
  number_publisher
  number_counter
  add_two_ints_server
  add_two_ints_client_no_oop
  add_two_ints_client
  hw_status_publisher
  led_panel
  battery
  DESTINATION lib/${PROJECT_NAME}
)
```

Build `my_cpp_pkg`, source, and test across three terminals (you can also mix languages, such as running the C++ `led_panel` with the Python `battery` node):

```bash
cd ~/ros2_ws
colcon build --packages-select my_cpp_pkg
source install/setup.bash
```

```bash
# Terminal 1
ros2 run my_cpp_pkg led_panel

# Terminal 2
ros2 topic echo /led_panel_state

# Terminal 3
ros2 run my_cpp_pkg battery
```

Stop all terminals with `Ctrl + C`.

---

## ROS 2 Parameters

### What is a ROS 2 Parameter?

Hardcoding configuration values—such as a camera USB device path (`/dev/ttyACM0`), frame rate (`30` vs. `60` FPS), or simulation flag (`true` vs. `false`)—forces you to edit source code and rebuild every time a setting changes, or duplicate code when launching multiple instances of the same node.

A **ROS 2 parameter** is a runtime configuration value declared inside a node so you can pass or override settings when starting the node (via CLI flags, YAML files, or launch files) without modifying or recompiling code.

#### Characteristics

| Property             | Description                                                                                                                          |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| Runtime Configurable | Declare parameters in code with a default value, then override them at startup without touching source code or rebuilding.           |
| Node-Scoped Lifetime | Each running node owns its own parameter set; parameters exist only while that node is alive (even across renamed copies).           |
| Type Inference       | Supplying a default value when declaring a parameter automatically sets its type—runtime overrides must match that type.             |
| Supported Data Types | `bool`, `int64` (integers), `float64` (doubles), `string`, and arrays of those types (`bool[]`, `int64[]`, `float64[]`, `string[]`). |

---

### Using Parameters in Python Nodes (`number_publisher.py`)

Adding parameters to any node follows a **two-step pattern** at the start of `__init__` (before creating publishers, subscribers, services, or timers):

1. **Declare** the parameter with a name and default value: `self.declare_parameter("<name>", <default_value>)`. The default value sets both the fallback value and the parameter's data type.
2. **Get** the parameter's value: `self.get_parameter("<name>").value`.

> `.value` is a **property** on the `Parameter` object, not a method—do **not** write `.value()`.

#### 1. Declare & Read Parameters in `number_publisher.py`

Update `number_publisher.py` (created in the Topics section) so both `number` (`int`, default `2`) and `timer_period` (`float`, default `1.0`) are configurable at runtime:

##### **UPDATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/number_publisher.py`

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from example_interfaces.msg import Int64


class NumberPublisherNode(Node):
    def __init__(self):
        super().__init__("number_publisher")
        self.declare_parameter("number", 2)
        self.declare_parameter("timer_period", 1.0)
        self.number_ = self.get_parameter("number").value
        self.timer_period_ = self.get_parameter("timer_period").value

        self.number_publisher_ = self.create_publisher(Int64, "number", 10)
        self.number_timer_ = self.create_timer(self.timer_period_, self.publish_number)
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

#### 2. Verify Defaults & Pass Parameters at Runtime

Build with `--symlink-install`, source, and first run the node with no arguments to confirm the defaults (`2` every `1.0s`):

```bash
cd ~/ros2_ws
colcon build --packages-select my_py_pkg --symlink-install
source install/setup.bash
```

```bash
# Terminal 1
ros2 run my_py_pkg number_publisher

# Terminal 2
ros2 param list
ros2 topic echo /number
```

**Expected output (Terminal 2 — `ros2 param list`):**

```text
/number_publisher:
  number
  start_type_description_service
  timer_period
  use_sim_time
```

`start_type_description_service` and `use_sim_time` are created automatically for every ROS 2 node; `number` and `timer_period` are the parameters you declared. `ros2 topic echo /number` prints `data: 2` every `1.0` second.

Stop **Terminal 1** (`Ctrl + C`) and restart it with `--ros-args` (written **once**) followed by one `-p <name>:=<value>` flag per parameter:

```bash
# Terminal 1 — override both parameters
ros2 run my_py_pkg number_publisher --ros-args -p number:=3 -p timer_period:=0.5
```

**Expected output (Terminal 2 — `ros2 topic echo /number`):**

```text
data: 3
---
data: 3
---
```

Messages now arrive every `0.5` seconds with `data: 3`.

#### 3. Partial Overrides & Type Validation

You can override a subset of parameters—any omitted parameter keeps its declared default (`timer_period` stays `1.0`):

```bash
# Terminal 1 — override only `number`
ros2 run my_py_pkg number_publisher --ros-args -p number:=3
```

Because `number` was declared with integer `2`, passing a float triggers a type error at startup:

```bash
ros2 run my_py_pkg number_publisher --ros-args -p number:=3.4
```

**Expected output:**

```text
[ERROR] [1700000000.123456789] [rclcpp]: Parameter 'number' of type 'double' expecting type 'integer'
```

Pass an integer such as `-p number:=7` instead, verify `data: 7` on `/number`, and stop both terminals with `Ctrl + C`.

---

### Using Parameters in C++ Nodes (`number_publisher.cpp`)

Parameters behave identically in `rclcpp`, except `.get_parameter("<name>")` uses typed accessor methods (`.as_int()`, `.as_double()`, `.as_string()`, `.as_bool()`, `.as_integer_array()`) with parentheses instead of Python's `.value` property.

#### 1. Declare & Read Parameters in `number_publisher.cpp`

Update `number_publisher.cpp` (removing `, number_(2)` from the initializer list so `number_` is initialized from the parameter):

##### **UPDATED** `~/ros2_ws/src/my_cpp_pkg/src/number_publisher.cpp`

```cpp
#include "rclcpp/rclcpp.hpp"
#include "example_interfaces/msg/int64.hpp"

using namespace std::chrono_literals;

class NumberPublisherNode : public rclcpp::Node
{
public:
    NumberPublisherNode() : Node("number_publisher")
    {
        this->declare_parameter("number", 2);
        this->declare_parameter("timer_period", 1.0);
        number_ = this->get_parameter("number").as_int();
        double timer_period = this->get_parameter("timer_period").as_double();

        number_publisher_ = this->create_publisher<example_interfaces::msg::Int64>("number", 10);
        number_timer_ = this->create_wall_timer(std::chrono::duration<double>(timer_period),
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

#### 2. Build, Run & Test Undeclared Parameters

Build `my_cpp_pkg`, source, and verify both default and custom parameter runs:

```bash
cd ~/ros2_ws
colcon build --packages-select my_cpp_pkg
source install/setup.bash
```

```bash
# Terminal 1 — default run (publishes 2 every 1.0s)
ros2 run my_cpp_pkg number_publisher

# Terminal 2
ros2 param list
ros2 topic echo /number
```

Stop **Terminal 1** (`Ctrl + C`) and test custom runtime values (make sure to include `:=`, not `=`):

```bash
# Terminal 1
ros2 run my_cpp_pkg number_publisher --ros-args -p number:=20 -p timer_period:=3.4
```

**Expected output (Terminal 2 — `ros2 topic echo /number`):**

```text
data: 20
---
```

If you pass an undeclared or misspelled parameter name at startup, the node still runs and silently ignores it (`ros2 param list` will not show it):

```bash
ros2 run my_cpp_pkg number_publisher --ros-args -p this_param_does_not_exist:="three"
```

Stop all terminals with `Ctrl + C`.

---

### Experimenting with Parameters in `turtlesim`

Use `ros2 param` to inspect and reconfigure a pre-built node (`turtlesim_node`) without viewing or recompiling its source code.

#### 1. List & Read Existing Parameters

Start `turtlesim_node` in **Terminal 1** and inspect its parameters in **Terminal 2**:

```bash
# Terminal 1
ros2 run turtlesim turtlesim_node

# Terminal 2
ros2 node list
ros2 param list
ros2 param get /turtlesim background_r
ros2 param get /turtlesim background_g
ros2 param get /turtlesim background_b
```

**Expected output (Terminal 2 — `ros2 param list` & `ros2 param get`):**

```text
/turtlesim:
  background_b
  background_g
  background_r
  holonomic
  qos_overrides./parameter_events.publisher.depth
  ...
  start_type_description_service
  use_sim_time
```

```text
Integer value is: 69   # background_r
Integer value is: 86   # background_g
Integer value is: 255  # background_b
```

#### 2. Override Background Color at Startup

Stop **Terminal 1** (`Ctrl + C`) and launch `turtlesim_node` with `background_b:=0`, leaving `background_r` and `background_g` at their defaults (`69`, `86`):

```bash
# Terminal 1
ros2 run turtlesim turtlesim_node --ros-args -p background_b:=0

# Terminal 2
ros2 param get /turtlesim background_b
```

**Expected output (Terminal 2):**

```text
Integer value is: 0
```

Stop **Terminal 1** and override multiple RGB channels at once:

```bash
ros2 run turtlesim turtlesim_node --ros-args -p background_b:=0 -p background_r:=200
```

#### 3. Inspect Underlying Parameter Services

Every ROS 2 node exposes built-in services for programmatic parameter access from other nodes:

```bash
# Terminal 2 (while /turtlesim is running)
ros2 service list
ros2 service type /turtlesim/list_parameters
ros2 interface show rcl_interfaces/srv/ListParameters
ros2 service call /turtlesim/list_parameters rcl_interfaces/srv/ListParameters "{}"
```

**Expected output (`ros2 service call`):**

```text
response:
rcl_interfaces.srv.ListParameters_Response(result=rcl_interfaces.msg.ListParametersResult(names=['background_b', 'background_g', 'background_r', 'holonomic', ...], prefixes=[]))
```

Stop both terminals with `Ctrl + C`.

---

### Loading Parameters from YAML Files

Passing many `-p` flags on the command line becomes tedious when a node has dozens of parameters or when launching multiple configured nodes. Store parameters in a `.yaml` file and load it with `--params-file`.

> In the Launch Files section, you will package YAML files inside your workspace; for now, storing them in `~/yaml_params/` keeps testing simple.

#### 1. Create a Single-Node YAML Parameter File

Create `~/yaml_params/number_params.yaml`:

```bash
mkdir -p ~/yaml_params && cd ~/yaml_params
touch number_params.yaml
```

Match the exact YAML structure and indentation (**2 spaces** before `ros__parameters:`, **4 spaces** before each parameter):

##### **CREATED** `~/yaml_params/number_params.yaml`

```yaml
/number_publisher:
  ros__parameters:
    number: 5
    timer_period: 0.7
```

Run `number_publisher` with `--params-file` and verify both the published value and rate (`1 / 0.7s ≈ 1.43 Hz`):

```bash
# Terminal 1
ros2 run my_py_pkg number_publisher --ros-args --params-file ~/yaml_params/number_params.yaml

# Terminal 2
ros2 topic echo /number
ros2 topic hz /number
```

**Expected output (Terminal 2):**

```text
data: 5
---
```

```text
average rate: 1.429
```

Stop **Terminal 1** (`Ctrl + C`).

#### 2. Configure Multiple Nodes in One YAML File

Update `~/yaml_params/number_params.yaml` to hold separate configurations for `/number_publisher1` and `/number_publisher2`:

##### **UPDATED** `~/yaml_params/number_params.yaml`

```yaml
/number_publisher1:
  ros__parameters:
    number: 5
    timer_period: 0.7

/number_publisher2:
  ros__parameters:
    number: 3
    timer_period: 1.0
```

First test running `number_publisher` **without** renaming it:

```bash
ros2 run my_py_pkg number_publisher --ros-args --params-file ~/yaml_params/number_params.yaml
```

Because `/number_publisher` does not match `/number_publisher1` or `/number_publisher2` in the YAML file, both blocks are ignored and the node falls back to its defaults (`2` every `1.0s`).

Now remap each node's name (`-r __node:=...`) to match its YAML block—even across Python and C++ executables—and echo `/number` in **Terminal 3**:

```bash
# Terminal 1 (Python node -> /number_publisher1)
ros2 run my_py_pkg number_publisher --ros-args -r __node:=number_publisher1 --params-file ~/yaml_params/number_params.yaml

# Terminal 2 (C++ node -> /number_publisher2)
ros2 run my_cpp_pkg number_publisher --ros-args -r __node:=number_publisher2 --params-file ~/yaml_params/number_params.yaml

# Terminal 3
ros2 topic echo /number
```

**Expected output (Terminal 3):**

```text
data: 5
---
data: 3
---
data: 5
---
```

Stop all terminals with `Ctrl + C`.

---

### Activity: Add Parameters to `robot_news_station` & `led_panel`

Apply parameters (CLI and YAML) to two existing nodes across Python and C++:

- **`robot_news_station`:** Declare `robot_name` (`string`, default `"C3PO"` in Python / `"R2D2"` in C++) so each station instance can broadcast under a custom name.
- **`led_panel`:** Declare `led_states` (`int64[]`, default `[0, 0, 0]`) so the panel size and initial LED states are configurable at runtime and via a YAML file (`led_config.yaml`).

#### 1. Add `robot_name` Parameter to `robot_news_station` (Python & C++)

##### **UPDATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/robot_news_station.py`

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from example_interfaces.msg import String


class RobotNewsStationNode(Node):
    def __init__(self):
        super().__init__("robot_news_station")
        self.declare_parameter("robot_name", "C3PO")
        self.robot_name_ = self.get_parameter("robot_name").value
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

Verify the default parameter value, CLI string overrides (quote strings containing spaces), and independent per-node parameters when running two renamed instances:

```bash
# Step 1: Test default parameter
# Terminal 1
ros2 run my_py_pkg robot_news_station

# Terminal 2
ros2 param list
ros2 param get /robot_news_station robot_name
ros2 topic echo /robot_news
```

**Expected output (Terminal 2):**

```text
String value is: C3PO
```

```text
data: Hi, this is C3PO from the robot news station.
---
```

Stop **Terminal 1** (`Ctrl + C`), test a quoted string with spaces, and then launch two stations simultaneously:

```bash
# Step 2: Test string with spaces
ros2 run my_py_pkg robot_news_station --ros-args -p robot_name:="The Robot"
```

```bash
# Step 3: Two independent instances (remapping + parameters)
# Terminal 1
ros2 run my_py_pkg robot_news_station --ros-args -r __node:=station_1 -p robot_name:="The Robot"

# Terminal 2
ros2 run my_py_pkg robot_news_station --ros-args -r __node:=station_2 -p robot_name:=R2D2

# Terminal 3
ros2 param list
ros2 param get /station_1 robot_name
ros2 param get /station_2 robot_name
ros2 topic echo /robot_news
```

`/station_1` and `/station_2` each hold their own `robot_name` parameter value and both publish to `/robot_news`. Stop all terminals with `Ctrl + C`.

Update the C++ equivalent in `~/ros2_ws/src/my_cpp_pkg/src/robot_news_station.cpp`:

##### **UPDATED** `~/ros2_ws/src/my_cpp_pkg/src/robot_news_station.cpp`

```cpp
#include "rclcpp/rclcpp.hpp"
#include "example_interfaces/msg/string.hpp"

using namespace std::chrono_literals;

class RobotNewsStationNode : public rclcpp::Node
{
public:
    RobotNewsStationNode() : Node("robot_news_station")
    {
        this->declare_parameter("robot_name", "R2D2");
        robot_name_ = this->get_parameter("robot_name").as_string();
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

Build and test the C++ node with a runtime `robot_name`:

```bash
cd ~/ros2_ws
colcon build --packages-select my_cpp_pkg
source install/setup.bash
ros2 run my_cpp_pkg robot_news_station --ros-args -p robot_name:=BB8
```

Stop with `Ctrl + C`.

#### 2. Add `led_states` Array Parameter to `led_panel` (Python & C++) & YAML Config

Update `led_panel.py` so `led_states_` is declared as an integer array parameter (default `[0, 0, 0]`). Because `callback_set_led` already checks `len(self.led_states_)`, resizing the panel via parameters works automatically.

##### **UPDATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/led_panel.py`

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from my_robot_interfaces.msg import LedStateArray
from my_robot_interfaces.srv import SetLed


class LEDPanelNode(Node):
    def __init__(self):
        super().__init__("led_panel")
        self.declare_parameter("led_states", [0, 0, 0])
        self.led_states_ = self.get_parameter("led_states").value
        self.led_states_pub_ = self.create_publisher(
            LedStateArray, "led_panel_state", 10)
        self.led_states_timer_ = self.create_timer(
            5.0, self.publish_led_states)
        self.set_led_service_ = self.create_service(
            SetLed, "set_led", self.callback_set_led)
        self.get_logger().info("LED panel node has been started.")

    def publish_led_states(self):
        msg = LedStateArray()
        msg.led_states = self.led_states_
        self.led_states_pub_.publish(msg)

    def callback_set_led(self, request: SetLed.Request, response: SetLed.Response):
        led_number = request.led_number
        state = request.state

        if led_number >= len(self.led_states_) or led_number < 0:
            response.success = False
            return response

        if state not in [0, 1]:
            response.success = False
            return response

        self.led_states_[led_number] = state
        self.publish_led_states()
        response.success = True
        return response


def main(args=None):
    rclpy.init(args=args)
    node = LEDPanelNode()
    rclpy.spin(node)
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

Test defaults first, then pass a 5-LED array from the CLI (arrays with spaces must be wrapped in quotes):

```bash
# Step 1: Verify defaults
# Terminal 1
ros2 run my_py_pkg led_panel

# Terminal 2
ros2 param list
ros2 param get /led_panel led_states
ros2 topic echo /led_panel_state
```

**Expected output (Terminal 2 — `ros2 param get`):**

```text
Integer values are: [0, 0, 0]
```

```bash
# Step 2: Override with 5 LEDs (quote the array)
# Terminal 1
ros2 run my_py_pkg led_panel --ros-args -p led_states:="[0, 0, 0, 0, 0]"

# Terminal 2
ros2 topic echo /led_panel_state
```

**Expected output (Terminal 2):**

```text
led_states:
- 0
- 0
- 0
- 0
- 0
---
```

> **Parameter validation:** Passing `[0, 0, 7]` succeeds unless you explicitly validate parameter contents after `get_parameter(...)`—unlike service requests, declared parameters accept any value matching the declared type (`int64[]`) by default.

Create `~/yaml_params/led_config.yaml` to configure a 4-LED panel via YAML:

```bash
cd ~/yaml_params
touch led_config.yaml
```

##### **CREATED** `~/yaml_params/led_config.yaml`

```yaml
/led_panel:
  ros__parameters:
    led_states: [0, 0, 0, 0]
```

Load `led_config.yaml` at startup and verify:

```bash
# Terminal 1
ros2 run my_py_pkg led_panel --ros-args --params-file ~/yaml_params/led_config.yaml

# Terminal 2
ros2 param get /led_panel led_states
ros2 topic echo /led_panel_state
```

**Expected output (Terminal 2):**

```text
Integer values are: [0, 0, 0, 0]
```

Stop both terminals with `Ctrl + C`.

Update the C++ equivalent in `~/ros2_ws/src/my_cpp_pkg/src/led_panel.cpp` using `std::vector<int64_t>{0, 0, 0}` and `.as_integer_array()`:

##### **UPDATED** `~/ros2_ws/src/my_cpp_pkg/src/led_panel.cpp`

```cpp
#include "rclcpp/rclcpp.hpp"
#include "my_robot_interfaces/msg/led_state_array.hpp"
#include "my_robot_interfaces/srv/set_led.hpp"

using namespace std::chrono_literals;
using namespace std::placeholders;

class LedPanelNode : public rclcpp::Node
{
public:
    LedPanelNode() : Node("led_panel")
    {
        this->declare_parameter("led_states", std::vector<int64_t>{0, 0, 0});
        led_states_ = this->get_parameter("led_states").as_integer_array();
        led_states_publisher_ =
            this->create_publisher<my_robot_interfaces::msg::LedStateArray>("led_panel_state", 10);
        led_states_timer_ =
            this->create_wall_timer(5s, std::bind(&LedPanelNode::publishLedStates, this));
        set_led_service_ = this->create_service<my_robot_interfaces::srv::SetLed>(
            "set_led",
            std::bind(&LedPanelNode::callbackSetLed, this, _1, _2));
        RCLCPP_INFO(this->get_logger(), "Led panel node has been started");
    }

private:
    void publishLedStates()
    {
        auto msg = my_robot_interfaces::msg::LedStateArray();
        msg.led_states = led_states_;
        led_states_publisher_->publish(msg);
    }

    void callbackSetLed(const my_robot_interfaces::srv::SetLed::Request::SharedPtr request,
                        const my_robot_interfaces::srv::SetLed::Response::SharedPtr response)
    {
        int64_t led_number = request->led_number;
        int64_t state = request->state;

        if (led_number >= (int64_t)led_states_.size() || led_number < 0)
        {
            response->success = false;
            return;
        }

        if (state != 0 && state != 1)
        {
            response->success = false;
            return;
        }

        led_states_.at(led_number) = state;
        response->success = true;
        publishLedStates();
    }

    std::vector<int64_t> led_states_;

    rclcpp::Publisher<my_robot_interfaces::msg::LedStateArray>::SharedPtr led_states_publisher_;
    rclcpp::TimerBase::SharedPtr led_states_timer_;
    rclcpp::Service<my_robot_interfaces::srv::SetLed>::SharedPtr set_led_service_;
};

int main(int argc, char **argv)
{
    rclcpp::init(argc, argv);
    auto node = std::make_shared<LedPanelNode>();
    rclcpp::spin(node);
    rclcpp::shutdown();
    return 0;
}
```

Build and verify the C++ node with `led_config.yaml`:

```bash
cd ~/ros2_ws
colcon build --packages-select my_cpp_pkg
source install/setup.bash
ros2 run my_cpp_pkg led_panel --ros-args --params-file ~/yaml_params/led_config.yaml
```

Stop with `Ctrl + C`.

---

### Runtime Parameter Callbacks (`add_post_set_parameters_callback`)

#### 1. The Problem with `ros2 param set` Alone

You can modify a running node's parameter from the CLI with `ros2 param set`:

```bash
# Terminal 1
ros2 run my_py_pkg number_publisher

# Terminal 2
ros2 param get /number_publisher number
ros2 topic echo /number

# Terminal 3
ros2 param set /number_publisher number 4
ros2 param get /number_publisher number
```

**Expected output (Terminal 3):**

```text
Set parameter successful
Integer value is: 4
```

Even though `ros2 param get` now reports `4`, **Terminal 2** (`ros2 topic echo /number`) continues printing `data: 2`! Because `self.number_` was only read once inside `__init__`, the node has no callback reacting to parameter updates while spinning. Stop all terminals with `Ctrl + C`.

#### 2. Add a Parameter Callback in Python (`number_publisher.py` — Final Code)

Import `Parameter` from `rclpy.parameter`, register `self.add_post_set_parameters_callback(self.parameters_callback)` in `__init__`, and update `self.number_` inside `parameters_callback`:

##### **UPDATED** `~/ros2_ws/src/my_py_pkg/my_py_pkg/number_publisher.py`

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from rclpy.parameter import Parameter
from example_interfaces.msg import Int64


class NumberPublisherNode(Node):
    def __init__(self):
        super().__init__("number_publisher")
        self.declare_parameter("number", 2)
        self.declare_parameter("timer_period", 1.0)
        self.number_ = self.get_parameter("number").value
        self.timer_period_ = self.get_parameter("timer_period").value
        self.add_post_set_parameters_callback(self.parameters_callback)

        self.number_publisher_ = self.create_publisher(Int64, "number", 10)
        self.number_timer_ = self.create_timer(self.timer_period_, self.publish_number)
        self.get_logger().info("Number publisher has been started.")

    def publish_number(self):
        msg = Int64()
        msg.data = self.number_
        self.number_publisher_.publish(msg)

    def parameters_callback(self, params: list[Parameter]):
        for param in params:
            if param.name == "number":
                self.number_ = param.value


def main(args=None):
    rclpy.init(args=args)
    node = NumberPublisherNode()
    rclpy.spin(node)
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

Re-run the live update test:

```bash
# Terminal 1
ros2 run my_py_pkg number_publisher

# Terminal 2
ros2 topic echo /number

# Terminal 3
ros2 param set /number_publisher number 4
```

**Expected output (Terminal 2 — updates immediately after `ros2 param set`):**

```text
data: 2
---
data: 4
---
data: 4
---
```

> **When to use callbacks:** Parameter callbacks are optional—most nodes only read parameters at startup. Also note that some parameters require extra teardown/setup logic when updated live (e.g., changing `timer_period` would require canceling and recreating `self.number_timer_`, and changing a hardware device path would require closing and reopening the connection). Another node can also trigger updates programmatically by calling `/number_publisher/set_parameters` with a service client.

Stop all terminals with `Ctrl + C`.

#### 3. Add a Parameter Callback in C++ (`number_publisher.cpp` — Final Code)

In `rclcpp`, store the returned `PostSetParametersCallbackHandle::SharedPtr` as a class member (`param_callback_handle_`) so the callback registration stays alive for the lifetime of the node:

##### **UPDATED** `~/ros2_ws/src/my_cpp_pkg/src/number_publisher.cpp`

```cpp
#include "rclcpp/rclcpp.hpp"
#include "example_interfaces/msg/int64.hpp"

using namespace std::chrono_literals;
using namespace std::placeholders;

class NumberPublisherNode : public rclcpp::Node
{
public:
    NumberPublisherNode() : Node("number_publisher")
    {
        this->declare_parameter("number", 2);
        this->declare_parameter("timer_period", 1.0);
        number_ = this->get_parameter("number").as_int();
        double timer_period = this->get_parameter("timer_period").as_double();

        param_callback_handle_ = this->add_post_set_parameters_callback(
            std::bind(&NumberPublisherNode::parametersCallback, this, _1));

        number_publisher_ = this->create_publisher<example_interfaces::msg::Int64>("number", 10);
        number_timer_ = this->create_wall_timer(std::chrono::duration<double>(timer_period),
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

    void parametersCallback(const std::vector<rclcpp::Parameter> & parameters)
    {
        for (const auto &param: parameters) {
            if (param.get_name() == "number") {
                number_ = param.as_int();
            }
        }
    }

    int number_;
    rclcpp::Publisher<example_interfaces::msg::Int64>::SharedPtr number_publisher_;
    rclcpp::TimerBase::SharedPtr number_timer_;
    PostSetParametersCallbackHandle::SharedPtr param_callback_handle_;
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

Build `my_cpp_pkg`, source, and verify live `ros2 param set` updates:

```bash
cd ~/ros2_ws
colcon build --packages-select my_cpp_pkg
source install/setup.bash
```

```bash
# Terminal 1
ros2 run my_cpp_pkg number_publisher

# Terminal 2
ros2 topic echo /number

# Terminal 3
ros2 param set /number_publisher number 4
```

Stop all terminals with `Ctrl + C`.

---

## ROS 2 Launch Files

### What is a ROS 2 Launch File?

Starting a multi-node robot application manually quickly becomes unmanageable. For example, running three camera driver nodes (each with its own node name, USB device, FPS, and simulation flag), a `robot_news_station` node with a custom parameter, and two `led_panel` nodes with remappings and array parameters requires opening a separate terminal per node and typing long `--ros-args` commands without mistakes.

A **ROS 2 launch file** lets you define and start your entire application—nodes, node renames, topic/service remappings, inline parameters, and YAML parameter files—from a single command.

![ROS 2 Launch File Overview](images/launch-file.webp "ROS 2 Launch File Overview")

#### Key Benefits

| Benefit                 | Description                                                                                                           |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------- |
| Single-Command Startup  | Launch dozens of nodes (real robots commonly run 10+ nodes and 200+ parameters) from one file instead of many shells. |
| Reproducible Config     | Centralize node names, remappings, and YAML parameters in version-controlled files instead of error-prone CLI flags.  |
| Multiple Startup Modes  | Maintain separate launch files for simulation, hardware bringup, calibration, or subsystem testing.                   |
| Cross-Package Execution | Start Python (`my_py_pkg`) and C++ (`my_cpp_pkg`) nodes together from one dedicated bringup package.                  |

---

### Create and Install a Launch File (XML)

While a launch file can technically live in any package, the ROS 2 standard convention is to create a dedicated `<robot_name>_bringup` package (here, `my_robot_bringup`) that holds all launch files and YAML configs for the application.

#### 1. Create the `my_robot_bringup` Package

Navigate to `~/ros2_ws/src` and create an `ament_cmake` package (omitting `--build-type` defaults to `ament_cmake`):

```bash
cd ~/ros2_ws/src
ros2 pkg create my_robot_bringup
```

Remove the unused `include/` and `src/` folders (this package will not compile C++ code) and create a `launch/` directory:

```bash
cd ~/ros2_ws/src/my_robot_bringup
rm -rf include src
mkdir launch
```

The package structure is now:

```text
my_robot_bringup/
├── launch/               # XML and Python launch files live here
├── CMakeLists.txt
└── package.xml
```

#### 2. Configure `CMakeLists.txt` to Install `launch/`

Add an `install(DIRECTORY ...)` rule between `find_package(...)` and `ament_package()` so `colcon` copies the `launch/` folder into `install/my_robot_bringup/share/my_robot_bringup/`.

##### **UPDATED** `~/ros2_ws/src/my_robot_bringup/CMakeLists.txt`

```cmake
cmake_minimum_required(VERSION 3.8)
project(my_robot_bringup)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

# find dependencies
find_package(ament_cmake REQUIRED)

install(DIRECTORY
  launch
  DESTINATION share/${PROJECT_NAME}/
)

ament_package()
```

> Use curly braces (`${PROJECT_NAME}`), not parentheses (`$(PROJECT_NAME)`), in `CMakeLists.txt`, and make sure the destination starts with `share/`.

#### 3. Create `number_app.launch.xml` (Incremental Step 1)

Create `number_app.launch.xml` inside `~/ros2_ws/src/my_robot_bringup/launch/`:

```bash
cd ~/ros2_ws/src/my_robot_bringup/launch
touch number_app.launch.xml
```

Every XML launch file starts with an outer `<launch>...</launch>` tag. Add one `<node>` tag for `my_py_pkg`/`number_publisher` and another for `my_cpp_pkg`/`number_counter` (the `pkg` and `exec` attributes match the arguments you pass to `ros2 run <pkg> <exec>`):

##### **CREATED** `~/ros2_ws/src/my_robot_bringup/launch/number_app.launch.xml`

```xml
<launch>
    <node pkg="my_py_pkg" exec="number_publisher" />
    <node pkg="my_cpp_pkg" exec="number_counter" />
</launch>
```

#### 4. Declare Execution Dependencies in `package.xml`

Because `my_robot_bringup` executes nodes from `my_py_pkg` and `my_cpp_pkg` at runtime without compiling against them, add them as `<exec_depend>` entries in `package.xml`.

##### **UPDATED** `~/ros2_ws/src/my_robot_bringup/package.xml`

```xml
<?xml version="1.0"?>
<?xml-model href="http://download.ros.org/schema/package_format3.xsd" schematypens="http://www.w3.org/2001/XMLSchema"?>
<package format="3">
  <name>my_robot_bringup</name>
  <version>0.0.0</version>
  <description>TODO: Package description</description>
  <maintainer email="ed@todo.todo">ed</maintainer>
  <license>TODO: License declaration</license>

  <buildtool_depend>ament_cmake</buildtool_depend>

  <exec_depend>my_py_pkg</exec_depend>
  <exec_depend>my_cpp_pkg</exec_depend>

  <test_depend>ament_lint_auto</test_depend>
  <test_depend>ament_lint_common</test_depend>

  <export>
    <build_type>ament_cmake</build_type>
  </export>
</package>
```

#### 5. Build, Source & Launch with `ros2 launch`

Build `my_robot_bringup`, source the workspace, and run the launch file from **Terminal 1** (note `ros2 launch`, not `ros2 run`):

```bash
# Terminal 1
cd ~/ros2_ws
colcon build --packages-select my_robot_bringup
source install/setup.bash
ros2 launch my_robot_bringup number_app.launch.xml
```

**Expected output (Terminal 1):**

```text
[INFO] [launch]: All log files can be found below /home/ed/.ros/log/...
[INFO] [launch]: Default logging verbosity is set to INFO
[INFO] [number_publisher-1]: process started with pid [12345]
[INFO] [number_counter-2]: process started with pid [12346]
[number_publisher-1] [INFO] [1700000000.123456789] [number_publisher]: Number publisher has been started.
[number_counter-2] [INFO] [1700000000.124567890] [number_counter]: Number counter has been started.
```

> Each time you add or edit a launch file, re-run `colcon build --packages-select my_robot_bringup` and `source install/setup.bash` so the updated file is copied to `install/`.

In **Terminal 2**, verify both nodes and topics are active and inspect the graph with `rqt_graph` (select **Nodes/Topics (all)** and uncheck the **Hide** boxes if needed):

```bash
# Terminal 2
ros2 node list
ros2 topic list
ros2 topic echo /number_count
rqt_graph
```

**Expected output (Terminal 2 — `ros2 node list` & `ros2 topic echo`):**

```text
/number_counter
/number_publisher
```

```text
data: 2
---
data: 4
---
```

Stop all terminals with `Ctrl + C`.

---

### Python Launch Files (Python vs. XML)

ROS 2 supports three launch file languages: **XML**, **Python**, and **YAML**.

| Format | Pros                                                                     | Cons / Recommendation                                                   |
| ------ | ------------------------------------------------------------------------ | ----------------------------------------------------------------------- |
| XML    | Concise, declarative, easy to read and debug (`<node>`, `<remap>`, etc.) | Advanced conditional/dynamic logic may require including a Python file  |
| Python | Full Python ecosystem, common in older ROS 2 tutorials/repos             | Verbose boilerplate and non-obvious imports for simple descriptions     |
| YAML   | Declarative syntax                                                       | Rarely used in the ROS 2 community; XML is clearer and less error-prone |

> Use **XML** whenever possible for clarity and maintainability. Knowing the Python launch structure lets you read existing repositories—and you can always `<include>` a Python launch file directly inside an XML launch file.

#### 1. Create `number_app.launch.py` (Minimal → Complete)

Create `number_app.launch.py` inside `~/ros2_ws/src/my_robot_bringup/launch/`:

```bash
cd ~/ros2_ws/src/my_robot_bringup/launch
touch number_app.launch.py
```

Every Python launch file must define `generate_launch_description()` and return a `LaunchDescription` object. Start with `LaunchDescription`, import `Node` from `launch_ros.actions`, create both node descriptions, and register them with `ld.add_action(...)`:

##### **CREATED** `~/ros2_ws/src/my_robot_bringup/launch/number_app.launch.py`

```python
from launch import LaunchDescription
from launch_ros.actions import Node


def generate_launch_description():
    ld = LaunchDescription()

    number_publisher = Node(
        package="my_py_pkg",
        executable="number_publisher"
    )

    number_counter = Node(
        package="my_cpp_pkg",
        executable="number_counter"
    )

    ld.add_action(number_publisher)
    ld.add_action(number_counter)

    return ld
```

Build, source, and test the Python launch file:

```bash
cd ~/ros2_ws
colcon build --packages-select my_robot_bringup
source install/setup.bash
ros2 launch my_robot_bringup number_app.launch.py
```

It starts `number_publisher` and `number_counter` identically to `number_app.launch.xml`. Stop with `Ctrl + C`.

#### 2. Include a Python Launch File Inside an XML Launch File

If an existing package provides a Python launch file (or uses Python-only launch logic), you can import it into an XML launch file with `<include>` and `$(find-pkg-share <package_name>)`:

```bash
cd ~/ros2_ws/src/my_robot_bringup/launch
touch number_app_from_python.launch.xml
```

##### **CREATED** `~/ros2_ws/src/my_robot_bringup/launch/number_app_from_python.launch.xml`

```xml
<launch>
    <include file="$(find-pkg-share my_robot_bringup)/launch/number_app.launch.py" />
</launch>
```

> `$(find-pkg-share my_robot_bringup)` resolves to `install/my_robot_bringup/share/my_robot_bringup`, which is why installing into `share/${PROJECT_NAME}/` in `CMakeLists.txt` is essential.

Build, source, launch, and verify with `rqt_graph` in a second terminal:

```bash
# Terminal 1
cd ~/ros2_ws
colcon build --packages-select my_robot_bringup
source install/setup.bash
ros2 launch my_robot_bringup number_app_from_python.launch.xml

# Terminal 2
rqt_graph
```

Stop all terminals with `Ctrl + C`.

---

### Renaming Nodes & Remapping Topics in a Launch File

Just like passing `--ros-args -r __node:=...` and `-r old_topic:=new_topic` on the CLI, you can rename nodes and remap topics or services directly inside a launch file.

#### 1. Rename Nodes (`name` Attribute)

Add `name="..."` to each `<node>` tag in `number_app.launch.xml`:

##### **UPDATED** `~/ros2_ws/src/my_robot_bringup/launch/number_app.launch.xml`

```xml
<launch>
    <node pkg="my_py_pkg" exec="number_publisher" name="my_number_publisher" />
    <node pkg="my_cpp_pkg" exec="number_counter" name="my_number_counter" />
</launch>
```

Build, source, launch, and verify the renamed nodes in **Terminal 2**:

```bash
# Terminal 1
cd ~/ros2_ws
colcon build --packages-select my_robot_bringup
source install/setup.bash
ros2 launch my_robot_bringup number_app.launch.xml

# Terminal 2
ros2 node list
rqt_graph
```

**Expected output (Terminal 2 — `ros2 node list`):**

```text
/my_number_counter
/my_number_publisher
```

Notice that the process logs in **Terminal 1** still show the executable names (`number_publisher-1`, `number_counter-2`), while the ROS 2 graph shows the new node names (`/my_number_publisher`, `/my_number_counter`). Stop all terminals with `Ctrl + C`.

#### 2. Remap Topics & Services (`<remap>` Tag)

To add child tags inside `<node>`, replace the self-closing `/>` with an explicit `</node>` closing tag and insert `<remap from="..." to="..." />`. Remap `number` to `my_number` on **both** nodes so the publisher and subscriber stay connected:

##### **UPDATED** `~/ros2_ws/src/my_robot_bringup/launch/number_app.launch.xml`

```xml
<launch>
    <node pkg="my_py_pkg" exec="number_publisher" name="my_number_publisher">
        <remap from="number" to="my_number" />
    </node>
    <node pkg="my_cpp_pkg" exec="number_counter" name="my_number_counter">
        <remap from="number" to="my_number" />
    </node>
</launch>
```

> `<remap>` works identically for both topics and services.

Build, source, launch, and verify `/my_number` is active in **Terminal 2**:

```bash
# Terminal 1
cd ~/ros2_ws
colcon build --packages-select my_robot_bringup
source install/setup.bash
ros2 launch my_robot_bringup number_app.launch.xml

# Terminal 2
ros2 topic list
rqt_graph
```

**Expected output (Terminal 2 — `ros2 topic list`):**

```text
/my_number
/number_count
/parameter_events
/rosout
```

Stop all terminals with `Ctrl + C`.

#### 3. Equivalent Python Syntax (`name` & `remappings`)

In `number_app.launch.py`, node renaming uses `name="..."` and remapping uses `remappings=[("from", "to")]` (a list of tuples):

##### **UPDATED** `~/ros2_ws/src/my_robot_bringup/launch/number_app.launch.py`

```python
from launch import LaunchDescription
from launch_ros.actions import Node


def generate_launch_description():
    ld = LaunchDescription()

    number_publisher = Node(
        package="my_py_pkg",
        executable="number_publisher",
        name="my_number_publisher",
        remappings=[("number", "my_number")]
    )

    number_counter = Node(
        package="my_cpp_pkg",
        executable="number_counter",
        name="my_number_counter",
        remappings=[("number", "my_number")]
    )

    ld.add_action(number_publisher)
    ld.add_action(number_counter)

    return ld
```

---

### Setting & Loading Parameters in a Launch File

Parameters can be set inline inside `<node>` tags (useful for 1–2 parameters) or loaded from YAML files stored inside the bringup package (recommended for larger configurations).

#### 1. Set Parameters Inline (`<param>` Tag)

`my_number_publisher` declares two parameters: `number` (`int64`) and `timer_period` (`float64`). Pass them with `<param name="..." value="..." />`:

##### **UPDATED** `~/ros2_ws/src/my_robot_bringup/launch/number_app.launch.xml`

```xml
<launch>
    <node pkg="my_py_pkg" exec="number_publisher" name="my_number_publisher">
        <remap from="number" to="my_number" />
        <param name="number" value="6" />
        <param name="timer_period" value="1.5" />
    </node>
    <node pkg="my_cpp_pkg" exec="number_counter" name="my_number_counter">
        <remap from="number" to="my_number" />
    </node>
</launch>
```

Build, source, launch, and verify the published value and parameter values in **Terminal 2**:

```bash
# Terminal 1
cd ~/ros2_ws
colcon build --packages-select my_robot_bringup
source install/setup.bash
ros2 launch my_robot_bringup number_app.launch.xml

# Terminal 2
ros2 topic echo /my_number
ros2 param list
ros2 param get /my_number_publisher number
ros2 param get /my_number_publisher timer_period
```

**Expected output (Terminal 2):**

```text
data: 6
---
```

```text
Integer value is: 6
Double value is: 1.5
```

Stop all terminals with `Ctrl + C`.

#### 2. Store & Install YAML Parameter Files in `config/`

Instead of keeping YAML files in `~/yaml_params/`, place them in a `config/` directory inside `my_robot_bringup` so everything travels with the package:

```bash
cd ~/ros2_ws/src/my_robot_bringup
mkdir config
touch config/number_app.yaml
```

Update `CMakeLists.txt` to install both `launch` and `config` into `share/${PROJECT_NAME}/`:

##### **UPDATED** `~/ros2_ws/src/my_robot_bringup/CMakeLists.txt`

```cmake
cmake_minimum_required(VERSION 3.8)
project(my_robot_bringup)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

# find dependencies
find_package(ament_cmake REQUIRED)

install(DIRECTORY
  launch config
  DESTINATION share/${PROJECT_NAME}/
)

ament_package()
```

Write `config/number_app.yaml` matching the renamed node (`/my_number_publisher`):

##### **CREATED** `~/ros2_ws/src/my_robot_bringup/config/number_app.yaml`

```yaml
/my_number_publisher:
  ros__parameters:
    number: 6
    timer_period: 1.5
```

#### 3. Load the YAML File in XML (`<param from="..." />`)

Comment out the inline `<param>` lines in `number_app.launch.xml` and load `number_app.yaml` using `$(find-pkg-share my_robot_bringup)`:

##### **UPDATED** `~/ros2_ws/src/my_robot_bringup/launch/number_app.launch.xml`

```xml
<launch>
    <node pkg="my_py_pkg" exec="number_publisher" name="my_number_publisher">
        <remap from="number" to="my_number" />
        <!-- <param name="number" value="6" />
        <param name="timer_period" value="1.5" /> -->
        <param from="$(find-pkg-share my_robot_bringup)/config/number_app.yaml" />
    </node>
    <node pkg="my_cpp_pkg" exec="number_counter" name="my_number_counter">
        <remap from="number" to="my_number" />
    </node>
</launch>
```

Build, source, launch, and verify parameters load from the YAML file:

```bash
# Terminal 1
cd ~/ros2_ws
colcon build --packages-select my_robot_bringup
source install/setup.bash
ros2 launch my_robot_bringup number_app.launch.xml

# Terminal 2
ros2 param get /my_number_publisher number
ros2 param get /my_number_publisher timer_period
```

**Expected output (Terminal 2):**

```text
Integer value is: 6
Double value is: 1.5
```

Stop all terminals with `Ctrl + C`.

#### 4. Equivalent Python Syntax (Inline & YAML)

In Python launch files, `parameters` takes a list of dictionaries (`[{"param": value}, ...]`) for inline values, or a file path built with `os.path.join(get_package_share_directory(...), ...)`:

##### **UPDATED** `~/ros2_ws/src/my_robot_bringup/launch/number_app.launch.py`

```python
from launch import LaunchDescription
from launch_ros.actions import Node
from ament_index_python.packages import get_package_share_directory
import os


def generate_launch_description():
    ld = LaunchDescription()

    param_config = os.path.join(get_package_share_directory("my_robot_bringup"),
                                "config", "number_app.yaml")

    number_publisher = Node(
        package="my_py_pkg",
        executable="number_publisher",
        name="my_number_publisher",
        remappings=[("number", "my_number")],
        # parameters=[
        #     {"number": 12},
        #     {"timer_period": 1.3}
        # ]
        parameters=[param_config]
    )

    number_counter = Node(
        package="my_cpp_pkg",
        executable="number_counter",
        name="my_number_counter",
        remappings=[("number", "my_number")]
    )

    ld.add_action(number_publisher)
    ld.add_action(number_counter)

    return ld
```

---

### Adding Namespaces to Nodes

A **namespace** prepends a prefix (such as `/robot1`, `/robot2`, or `/abc`) to a node's name as well as its relative topics and services. This lets you run multiple identical robot stacks in the same ROS 2 graph without name collisions or cross-talk.

#### 1. Add a Namespace from the CLI (`__ns`)

First run `number_publisher` normally to confirm its default names:

```bash
# Terminal 1
ros2 run my_cpp_pkg number_publisher

# Terminal 2
ros2 node list
ros2 topic list
```

**Expected output (Terminal 2):**

```text
/number_publisher
```

```text
/number
/parameter_events
/rosout
```

Stop **Terminal 1** (`Ctrl + C`) and restart with `-r __ns:=/test`:

```bash
# Terminal 1
ros2 run my_cpp_pkg number_publisher --ros-args -r __ns:=/test

# Terminal 2
ros2 node list
ros2 topic list
ros2 param list
```

**Expected output (Terminal 2):**

```text
/test/number_publisher
```

```text
/parameter_events
/rosout
/test/number
```

```text
/test/number_publisher:
  number
  ...
```

The namespace `/test` automatically prefixed both the node name (`/test/number_publisher`) and the topic (`/test/number`). Stop all terminals with `Ctrl + C`.

#### 2. Leading Slash Behavior (`"number"` vs. `"/number"`)

In `number_publisher.py`, `"number"` has no leading `/`, so ROS 2 treats it as **relative** to the node's namespace. Temporarily test changing `"number"` to `"/number"` (an **absolute** name):

```python
        # Temporary experiment in number_publisher.py
        self.number_publisher_ = self.create_publisher(Int64, "/number", 10)
```

Build `my_py_pkg`, source, and run with `-r __ns:=/test`:

```bash
cd ~/ros2_ws
colcon build --packages-select my_py_pkg
source install/setup.bash

# Terminal 1
ros2 run my_py_pkg number_publisher --ros-args -r __ns:=/test

# Terminal 2
ros2 node list
ros2 topic list
```

**Expected output (Terminal 2):**

```text
/test/number_publisher
```

```text
/number
/parameter_events
/rosout
```

Because `"/number"` starts with `/`, it ignores the `/test` namespace and stays at the root (`/number`). Always omit leading slashes in node code (`"number"`, not `"/number"`) so nodes remain portable across namespaces.

Revert `number_publisher.py` back to `"number"`, rebuild `my_py_pkg`, and verify `/test/number` returns:

```python
        self.number_publisher_ = self.create_publisher(Int64, "number", 10)
```

```bash
cd ~/ros2_ws
colcon build --packages-select my_py_pkg
source install/setup.bash
```

Stop all terminals with `Ctrl + C`.

#### 3. Namespaces & Remappings in Launch Files

Add `namespace="/abc"` to `my_number_publisher` first, and watch how `<remap>` interacts with leading slashes:

- If a `<remap>` uses a leading slash (`from="/number"`), adding `namespace="/abc"` causes a mismatch because the topic is now `/abc/number`, not `/number`, so the remapping silently fails to match.
- Using **relative** names in `<remap from="number" to="my_number" />` (without leading slashes) applies the namespace automatically so `/abc/number` remaps to `/abc/my_number`.

Apply `namespace="/abc"` to **both** nodes in `number_app.launch.xml` (Final Code):

##### **UPDATED** `~/ros2_ws/src/my_robot_bringup/launch/number_app.launch.xml`

```xml
<launch>
    <node pkg="my_py_pkg" exec="number_publisher" name="my_number_publisher" namespace="/abc">
        <remap from="number" to="my_number" />
        <!-- <param name="number" value="6" />
        <param name="timer_period" value="1.5" /> -->
        <param from="$(find-pkg-share my_robot_bringup)/config/number_app.yaml" />
    </node>
    <node pkg="my_cpp_pkg" exec="number_counter" name="my_number_counter" namespace="/abc">
        <remap from="number" to="my_number" />
    </node>
</launch>
```

And the equivalent final `number_app.launch.py` using `namespace="/abc"`:

##### **UPDATED** `~/ros2_ws/src/my_robot_bringup/launch/number_app.launch.py`

```python
from launch import LaunchDescription
from launch_ros.actions import Node
from ament_index_python.packages import get_package_share_directory
import os

def generate_launch_description():
    ld = LaunchDescription()

    param_config = os.path.join(get_package_share_directory("my_robot_bringup"),
                                 "config", "number_app.yaml")

    number_publisher = Node(
        package="my_py_pkg",
        executable="number_publisher",
        namespace="/abc",
        name="my_number_publisher",
        remappings=[("number", "my_number")],
        # parameters=[
        #     {"number": 12},
        #     {"timer_period": 1.3}
        # ]
        parameters=[param_config]
    )

    number_counter = Node(
        package="my_cpp_pkg",
        executable="number_counter",
        namespace="/abc",
        name="my_number_counter",
        remappings=[("number", "my_number")]
    )

    ld.add_action(number_publisher)
    ld.add_action(number_counter)

    return ld
```

Build, source, launch, and inspect in **Terminal 2**:

```bash
# Terminal 1
cd ~/ros2_ws
colcon build --packages-select my_robot_bringup
source install/setup.bash
ros2 launch my_robot_bringup number_app.launch.xml

# Terminal 2
ros2 node list
ros2 topic list
rqt_graph
```

**Expected output (Terminal 2):**

```text
/abc/my_number_counter
/abc/my_number_publisher
```

```text
/abc/my_number
/abc/number_count
/parameter_events
/rosout
```

> In `rqt_graph`, adjust the **Group: Namespaces** spinbox (`0` vs. `1`) to toggle bounding boxes around nodes sharing the `/abc` namespace.

Stop all terminals with `Ctrl + C`.

---

### Activity: Launch the Robot News Radio System

Build an XML launch file (`radio.launch.xml`) in `my_robot_bringup` that starts five `robot_news_station` nodes—each with a unique node name and `robot_name` parameter—together with the `smartphone` subscriber node to produce the following `rqt_graph`:

![Robot News Radio Launch File rqt_graph](images/activity-launch-file.webp "Robot News Radio Launch File rqt_graph")

#### 1. Verify Node, Topic & Parameter Names via CLI

Before writing the launch file, run one `robot_news_station` instance from the terminal to confirm the exact executable, topic, and parameter names:

```bash
# Terminal 1
ros2 run my_py_pkg robot_news_station --ros-args -r __node:=robot_news_station_giskard -p robot_name:=Giskard

# Terminal 2
ros2 node list
ros2 topic list
ros2 param list
ros2 topic echo /robot_news
```

**Expected output (Terminal 2):**

```text
/robot_news_station_giskard
```

```text
/parameter_events
/robot_news
```

```text
data: Hi, this is Giskard from the robot news station.
---
```

Stop both terminals with `Ctrl + C`.

#### 2. Create `radio.launch.xml` Incrementally (Inline Parameters)

Create `radio.launch.xml` inside `~/ros2_ws/src/my_robot_bringup/launch/` and test **Step 1** with a single publisher first:

```bash
cd ~/ros2_ws/src/my_robot_bringup/launch
touch radio.launch.xml
```

##### **CREATED** `~/ros2_ws/src/my_robot_bringup/launch/radio.launch.xml`

```xml
<launch>
    <node pkg="my_py_pkg" exec="robot_news_station" name="robot_news_station_giskard">
        <param name="robot_name" value="Giskard" />
    </node>
</launch>
```

Build, source, launch, and verify `/robot_news` and `rqt_graph`:

```bash
# Terminal 1
cd ~/ros2_ws
colcon build --packages-select my_robot_bringup
source install/setup.bash
ros2 launch my_robot_bringup radio.launch.xml

# Terminal 2
ros2 node list
ros2 topic echo /robot_news
```

Stop both terminals (`Ctrl + C`), then expand `radio.launch.xml` to all five stations (`giskard`, `bb8`, `daneel`, `jander`, `c3po`) plus `smartphone`:

##### **UPDATED** `~/ros2_ws/src/my_robot_bringup/launch/radio.launch.xml`

```xml
<launch>
    <node pkg="my_py_pkg" exec="robot_news_station" name="robot_news_station_giskard">
        <param name="robot_name" value="Giskard" />
    </node>
    <node pkg="my_py_pkg" exec="robot_news_station" name="robot_news_station_bb8">
        <param name="robot_name" value="BB8" />
    </node>
    <node pkg="my_py_pkg" exec="robot_news_station" name="robot_news_station_daneel">
        <param name="robot_name" value="Daneel" />
    </node>
    <node pkg="my_py_pkg" exec="robot_news_station" name="robot_news_station_jander">
        <param name="robot_name" value="Jander" />
    </node>
    <node pkg="my_py_pkg" exec="robot_news_station" name="robot_news_station_c3po">
        <param name="robot_name" value="C3PO" />
    </node>
    <node pkg="my_py_pkg" exec="smartphone" />
</launch>
```

Build, source, and launch to confirm all five stations and `smartphone` run together:

```bash
# Terminal 1
cd ~/ros2_ws
colcon build --packages-select my_robot_bringup
source install/setup.bash
ros2 launch my_robot_bringup radio.launch.xml

# Terminal 2
rqt_graph
```

**Expected output (Terminal 1 — `smartphone` receiving all five stations):**

```text
[smartphone-6] [INFO] [1700000000.123456789] [smartphone]: Hi, this is Giskard from the robot news station.
[smartphone-6] [INFO] [1700000000.124567890] [smartphone]: Hi, this is BB8 from the robot news station.
[smartphone-6] [INFO] [1700000000.125678901] [smartphone]: Hi, this is Daneel from the robot news station.
[smartphone-6] [INFO] [1700000000.126789012] [smartphone]: Hi, this is Jander from the robot news station.
[smartphone-6] [INFO] [1700000000.127890123] [smartphone]: Hi, this is C3PO from the robot news station.
```

Stop both terminals with `Ctrl + C`.

#### 3. Refactor Parameters into `config/radio_config.yaml` (Final Code)

Move all five `robot_name` parameters into a single YAML file inside `config/` (already installed by `CMakeLists.txt`). Match each top-level YAML key (with leading `/`) to its node `name`:

```bash
cd ~/ros2_ws/src/my_robot_bringup/config
touch radio_config.yaml
```

##### **CREATED** `~/ros2_ws/src/my_robot_bringup/config/radio_config.yaml`

```yaml
/robot_news_station_giskard:
  ros__parameters:
    robot_name: "Giskard"

/robot_news_station_bb8:
  ros__parameters:
    robot_name: "BB8"

/robot_news_station_daneel:
  ros__parameters:
    robot_name: "Daneel"

/robot_news_station_jander:
  ros__parameters:
    robot_name: "Jander"

/robot_news_station_c3po:
  ros__parameters:
    robot_name: "C3PO"
```

Update `radio.launch.xml` so every station node loads its block from `radio_config.yaml`:

##### **UPDATED** `~/ros2_ws/src/my_robot_bringup/launch/radio.launch.xml`

```xml
<launch>
    <node pkg="my_py_pkg" exec="robot_news_station" name="robot_news_station_giskard">
        <param from="$(find-pkg-share my_robot_bringup)/config/radio_config.yaml" />
    </node>
    <node pkg="my_py_pkg" exec="robot_news_station" name="robot_news_station_bb8">
        <param from="$(find-pkg-share my_robot_bringup)/config/radio_config.yaml" />
    </node>
    <node pkg="my_py_pkg" exec="robot_news_station" name="robot_news_station_daneel">
        <param from="$(find-pkg-share my_robot_bringup)/config/radio_config.yaml" />
    </node>
    <node pkg="my_py_pkg" exec="robot_news_station" name="robot_news_station_jander">
        <param from="$(find-pkg-share my_robot_bringup)/config/radio_config.yaml" />
    </node>
    <node pkg="my_py_pkg" exec="robot_news_station" name="robot_news_station_c3po">
        <param from="$(find-pkg-share my_robot_bringup)/config/radio_config.yaml" />
    </node>
    <node pkg="my_py_pkg" exec="smartphone" />
</launch>
```

Build `my_robot_bringup`, source, launch, and verify in **Terminal 2** with `rqt_graph`:

```bash
# Terminal 1
cd ~/ros2_ws
colcon build --packages-select my_robot_bringup
source install/setup.bash
ros2 launch my_robot_bringup radio.launch.xml

# Terminal 2
rqt_graph
```

`smartphone` prints news from all five stations (`Giskard`, `BB8`, `Daneel`, `Jander`, `C3PO`) and `rqt_graph` matches the target diagram. Stop all terminals with `Ctrl + C`.

---

## Turtlesim "Catch Them All" Project

### Project Overview & Architecture

This capstone project combines nodes, topics, services, custom interfaces, parameters, and launch files into a complete multi-node application using `turtlesim`: a master turtle (`turtle1`) continuously chases and removes newly spawned target turtles across the arena.

![Turtlesim Catch Them All Final Output](images/final-output.gif "Turtlesim Catch Them All Final Output")

#### System Architecture

The application splits responsibilities across three nodes:

| Component                                        | Role                                                                                                                                              |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `turtlesim_node` (`turtlesim`)                   | Simulates the 2D arena (`0.0–11.0`), publishes `/turtle1/pose`, subscribes to `/turtle1/cmd_vel`, and serves `/spawn` and `/kill`.                |
| `turtle_controller` (`turtlesim_catch_them_all`) | Runs a `100 Hz` P-controller loop on `/turtle1/pose` → `/turtle1/cmd_vel`, picks targets from `/alive_turtles`, and calls `/catch_turtle`.        |
| `turtle_spawner` (`turtlesim_catch_them_all`)    | Calls `/spawn` on a timer, tracks alive turtles, publishes `/alive_turtles`, and serves `/catch_turtle` by calling `/kill` and updating the list. |

![Turtlesim Catch Them All Node Graph](images/turtlesim-project.webp "Turtlesim Catch Them All Node Graph")

#### Build Roadmap (6 Incremental Steps)

1. **Step 1 — P-Controller (`turtle_controller`):** Subscribe to `/turtle1/pose` and publish `/turtle1/cmd_vel` to drive `turtle1` to a hardcoded target point.
2. **Step 2 — Turtle Spawner (`turtle_spawner`):** Call `/spawn` periodically with random coordinates and unique names.
3. **Step 3 — Alive Turtles Topic (`/alive_turtles`):** Define `Turtle.msg` and `TurtleArray.msg`, publish active targets from `turtle_spawner`, and chase the first target in `turtle_controller`.
4. **Step 4 — Catch & Kill Service (`/catch_turtle`):** Define `CatchTurtle.srv`, call `/catch_turtle` when `turtle1` reaches a target, invoke `/kill`, and republish `/alive_turtles`.
5. **Step 5 — Closest-Target Selection:** Upgrade `turtle_controller` to compute distances to all alive turtles and prioritize the closest one.
6. **Step 6 — Parameters & Bringup Launch:** Expose `catch_closest_turtle_first`, `turtle_name_prefix`, and `spawn_frequency`, and launch everything with `my_robot_bringup`.

---

### Step 1: Control `turtle1` to Reach a Target Point (`turtle_controller.py`)

#### 1. Inspect `turtlesim` Topics & Interfaces

Start `turtlesim_node` in **Terminal 1** and inspect its topics and message definitions in **Terminal 2**:

```bash
# Terminal 1
ros2 run turtlesim turtlesim_node

# Terminal 2
ros2 topic list
ros2 topic echo /turtle1/pose
```

**Expected output (Terminal 2 — `ros2 topic echo /turtle1/pose`):**

```text
x: 5.544444561004639
y: 5.544444561004639
theta: 0.0
linear_velocity: 0.0
angular_velocity: 0.0
---
```

`turtle1` starts at the center `(5.5, 5.5)` facing `theta = 0.0` radians (right) inside an `11.0 × 11.0` arena. Inspect both `/turtle1/pose` and `/turtle1/cmd_vel` types and launch `rqt_graph` (uncheck **Hide** filters to view `/turtlesim`'s publishers and subscribers):

```bash
# Terminal 2
ros2 topic info /turtle1/pose
ros2 interface show turtlesim/msg/Pose
ros2 topic info /turtle1/cmd_vel
ros2 interface show geometry_msgs/msg/Twist
rqt_graph
```

**Expected output (`ros2 interface show`):**

```text
# turtlesim/msg/Pose
float32 x
float32 y
float32 theta
float32 linear_velocity
float32 angular_velocity
```

```text
# geometry_msgs/msg/Twist
Vector3  linear
	float64 x
	float64 y
	float64 z
Vector3  angular
	float64 x
	float64 y
	float64 z
```

Keep `turtlesim_node` running (or stop with `Ctrl + C` while creating the package).

#### 2. Create the `turtlesim_catch_them_all` Package

Create a dedicated Python package in `~/ros2_ws/src` with `rclpy` and `turtlesim` dependencies:

```bash
cd ~/ros2_ws/src
ros2 pkg create turtlesim_catch_them_all --build-type ament_python --dependencies rclpy turtlesim
```

Create and make executable `turtle_controller.py`:

```bash
cd ~/ros2_ws/src/turtlesim_catch_them_all/turtlesim_catch_them_all
touch turtle_controller.py
chmod +x turtle_controller.py
```

Add `geometry_msgs` (and `my_robot_interfaces`, which we will use in Steps 3–4) to `package.xml`:

##### **UPDATED** `~/ros2_ws/src/turtlesim_catch_them_all/package.xml`

```xml
<?xml version="1.0"?>
<?xml-model href="http://download.ros.org/schema/package_format3.xsd" schematypens="http://www.w3.org/2001/XMLSchema"?>
<package format="3">
  <name>turtlesim_catch_them_all</name>
  <version>0.0.0</version>
  <description>TODO: Package description</description>
  <maintainer email="ed@todo.todo">ed</maintainer>
  <license>TODO: License declaration</license>

  <depend>rclpy</depend>
  <depend>turtlesim</depend>
  <depend>geometry_msgs</depend>
  <depend>my_robot_interfaces</depend>

  <test_depend>ament_copyright</test_depend>
  <test_depend>ament_flake8</test_depend>
  <test_depend>ament_pep257</test_depend>
  <test_depend>python3-pytest</test_depend>

  <export>
    <build_type>ament_python</build_type>
  </export>
</package>
```

#### 3. Implement the `100 Hz` P-Controller Loop

Separate topic I/O from control logic: `callback_pose` stores the latest `Pose`, while a `0.01s` (`100 Hz`) timer runs `control_loop`:

1. Guard against startup before the first pose arrives (`if self.pose_ == None: return`).
2. Compute Euclidean distance to the temporary target `(8.0, 4.0)`:
   $$\text{distance} = \sqrt{\Delta x^2 + \Delta y^2}, \quad \Delta x = x_{\text{target}} - x, \quad \Delta y = y_{\text{target}} - y$$
3. While `distance > 0.5`:
   - Set `cmd.linear.x = 2 * distance`.
   - Compute target heading `goal_theta = math.atan2(dist_y, dist_x)` and steering error `diff = goal_theta - self.pose_.theta`, wrapped into $[-\pi, \pi]$ (`± 2 * math.pi`) to avoid wrap-around jumps.
   - Set `cmd.angular.z = 6 * diff`.
4. Once `distance <= 0.5`, stop the turtle (`cmd.linear.x = 0.0`, `cmd.angular.z = 0.0`).

##### **CREATED** `~/ros2_ws/src/turtlesim_catch_them_all/turtlesim_catch_them_all/turtle_controller.py`

```python
#!/usr/bin/env python3
import math
import rclpy
from rclpy.node import Node
from turtlesim.msg import Pose
from geometry_msgs.msg import Twist


class TurtleControllerNode(Node):
    def __init__(self):
        super().__init__("turtle_controller")
        self.target_x_ = 8.0
        self.target_y_ = 4.0
        self.pose_: Pose = None
        self.cmd_vel_publisher_ = self.create_publisher(
            Twist, "/turtle1/cmd_vel", 10)
        self.pose_subscriber_ = self.create_subscription(
            Pose, "/turtle1/pose", self.callback_pose, 10)
        self.control_loop_timer_ = self.create_timer(
            0.01, self.control_loop)

    def callback_pose(self, pose: Pose):
        self.pose_ = pose

    def control_loop(self):
        if self.pose_ == None:
            return

        dist_x = self.target_x_ - self.pose_.x
        dist_y = self.target_y_ - self.pose_.y
        distance = math.sqrt(dist_x * dist_x + dist_y * dist_y)

        cmd = Twist()

        if distance > 0.5:
            # position
            cmd.linear.x = 2 * distance

            # orientation
            goal_theta = math.atan2(dist_y, dist_x)
            diff = goal_theta - self.pose_.theta
            if diff > math.pi:
                diff -= 2 * math.pi
            elif diff < -math.pi:
                diff += 2 * math.pi
            cmd.angular.z = 6 * diff
        else:
            # target reached
            cmd.linear.x = 0.0
            cmd.angular.z = 0.0

        self.cmd_vel_publisher_.publish(cmd)


def main(args=None):
    rclpy.init(args=args)
    node = TurtleControllerNode()
    rclpy.spin(node)
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

> Always assign floats (`0.0`, not `0`) to `Twist` fields—`geometry_msgs/msg/Twist` defines `float64` fields, so passing an integer raises a `TypeError` when the turtle stops at the goal.

Register `controller` in `setup.py`:

##### **UPDATED** `~/ros2_ws/src/turtlesim_catch_them_all/setup.py`

```python
    entry_points={
        'console_scripts': [
            "controller = turtlesim_catch_them_all.turtle_controller:main"
        ],
    },
```

Build with `--symlink-install`, source, and test across two terminals:

```bash
# Terminal 1
ros2 run turtlesim turtlesim_node

# Terminal 2
cd ~/ros2_ws
colcon build --packages-select turtlesim_catch_them_all --symlink-install
source install/setup.bash
ros2 run turtlesim_catch_them_all controller
```

`turtle1` steers toward `(8.0, 4.0)` and stops within `0.5` units. Stop **Terminal 2** (`Ctrl + C`), test updating `self.target_x_ = 2.0` and `self.target_y_ = 8.0` (no rebuild needed thanks to `--symlink-install`), and re-run `controller` to watch `turtle1` drive across to `(2.0, 8.0)`. Stop both terminals with `Ctrl + C`.

---

### Step 2: Spawn Turtles Periodically (`turtle_spawner.py`)

Steps 1 and 2 are independent—`turtle_spawner` manages spawning (and later removing) target turtles using `turtlesim`'s built-in services.

#### 1. Inspect & Test `/spawn` via CLI

Start `turtlesim_node` in **Terminal 1** and inspect `/spawn` in **Terminal 2**:

```bash
# Terminal 1
ros2 run turtlesim turtlesim_node

# Terminal 2
ros2 service list
ros2 service type /spawn
ros2 interface show turtlesim/srv/Spawn
```

**Expected output (`ros2 interface show turtlesim/srv/Spawn`):**

```text
float32 x
float32 y
float32 theta
string name # Optional.  A unique name will be created and returned if this is empty
---
string name
```

Test spawning a turtle manually from the CLI (`theta: 3.14` ≈ $\pi$ radians, facing left):

```bash
ros2 service call /spawn turtlesim/srv/Spawn "{x: 3.4, y: 4.5, theta: 3.14, name: 'abc'}"
```

**Expected output:**

```text
response:
turtlesim.srv.Spawn_Response(name='abc')
```

Stop **Terminal 1** (`Ctrl + C`).

#### 2. Call `/spawn` Once from `turtle_spawner.py` (Incremental Step 1)

Create `turtle_spawner.py` and make it executable:

```bash
cd ~/ros2_ws/src/turtlesim_catch_them_all/turtlesim_catch_them_all
touch turtle_spawner.py
chmod +x turtle_spawner.py
```

Write `call_spawn_service(turtle_name, x, y, theta)` using `create_client(Spawn, "/spawn")`, `call_async`, and `functools.partial`. Note that `/spawn` returns an empty string (`""`) if the requested turtle name already exists. Test it with a single call from `main()` first:

##### **CREATED** `~/ros2_ws/src/turtlesim_catch_them_all/turtlesim_catch_them_all/turtle_spawner.py`

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from functools import partial
from turtlesim.srv import Spawn


class TurtleSpawnerNode(Node):
    def __init__(self):
        super().__init__("turtle_spawner")
        self.spawn_client_ = self.create_client(Spawn, "/spawn")

    def call_spawn_service(self, turtle_name, x, y, theta):
        while not self.spawn_client_.wait_for_service(1.0):
            self.get_logger().warn("Waiting for spawn service...")

        request = Spawn.Request()
        request.x = x
        request.y = y
        request.theta = theta
        request.name = turtle_name

        future = self.spawn_client_.call_async(request)
        future.add_done_callback(
            partial(self.callback_call_spawn_service, request=request))

    def callback_call_spawn_service(self, future, request: Spawn.Request):
        response: Spawn.Response = future.result()
        if response.name != "":
            self.get_logger().info("New alive turtle: " + response.name)


def main(args=None):
    rclpy.init(args=args)
    node = TurtleSpawnerNode()
    node.call_spawn_service("test", 3.0, 3.0, 0.0)
    rclpy.spin(node)
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

Add `spawner` to `setup.py` (matches final `code_end/turtlesim_catch_them_all/setup.py`):

##### **UPDATED** `~/ros2_ws/src/turtlesim_catch_them_all/setup.py`

```python
    entry_points={
        'console_scripts': [
            "controller = turtlesim_catch_them_all.turtle_controller:main",
            "spawner = turtlesim_catch_them_all.turtle_spawner:main"
        ],
    },
```

Build with `--symlink-install` (required whenever a new file/entry point is added), source, and test:

```bash
# Terminal 1
ros2 run turtlesim turtlesim_node

# Terminal 2
cd ~/ros2_ws
colcon build --packages-select turtlesim_catch_them_all --symlink-install
source install/setup.bash
ros2 run turtlesim_catch_them_all spawner
```

**Expected output (Terminal 2):**

```text
[INFO] [1700000000.123456789] [turtle_spawner]: New alive turtle: test
```

Stop both terminals with `Ctrl + C`.

#### 3. Spawn Random Turtles on a Timer (Incremental Step 2)

Remove the one-shot call in `main()`, add `turtle_name_prefix_ = "turtle"` and `turtle_counter_ = 0`, and attach a `2.0s` timer calling `spawn_new_turtle` with random coordinates (`x`, `y` in `[0.0, 11.0]` and `theta` in `[0.0, 2 * math.pi]`):

##### **UPDATED** `~/ros2_ws/src/turtlesim_catch_them_all/turtlesim_catch_them_all/turtle_spawner.py`

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from functools import partial
import random
import math
from turtlesim.srv import Spawn


class TurtleSpawnerNode(Node):
    def __init__(self):
        super().__init__("turtle_spawner")
        self.turtle_name_prefix_ = "turtle"
        self.turtle_counter_ = 0
        self.spawn_client_ = self.create_client(Spawn, "/spawn")
        self.spawn_turtle_timer_ = self.create_timer(2.0, self.spawn_new_turtle)

    def spawn_new_turtle(self):
        self.turtle_counter_ += 1
        name = self.turtle_name_prefix_ + str(self.turtle_counter_)
        x = random.uniform(0.0, 11.0)
        y = random.uniform(0.0, 11.0)
        theta = random.uniform(0.0, 2 * math.pi)
        self.call_spawn_service(name, x, y, theta)

    # ... call_spawn_service and callback_call_spawn_service unchanged ...


def main(args=None):
    rclpy.init(args=args)
    node = TurtleSpawnerNode()
    rclpy.spin(node)
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

Re-run `turtlesim_node` and `spawner`:

```bash
# Terminal 1
ros2 run turtlesim turtlesim_node

# Terminal 2
ros2 run turtlesim_catch_them_all spawner
```

**Expected output (Terminal 2):**

```text
[INFO] [1700000004.123456789] [turtle_spawner]: New alive turtle: turtle2
[INFO] [1700000006.123456789] [turtle_spawner]: New alive turtle: turtle3
```

Because `turtle1` already exists in `turtlesim`, the first `/spawn` attempt (`turtle1`) returns `""` and is skipped cleanly, after which `turtle2`, `turtle3`, ... spawn across the window every 2 seconds. Stop both terminals with `Ctrl + C`.

---

### Step 3: Publish `/alive_turtles` & Chase the First Turtle

Now connect the two nodes: `turtle_spawner` publishes the active turtles on `/alive_turtles` using custom messages, and `turtle_controller` subscribes and steers `turtle1` toward `msg.turtles[0]`.

#### 1. Create `Turtle.msg` & `TurtleArray.msg` in `my_robot_interfaces`

Create both message files in `~/ros2_ws/src/my_robot_interfaces/msg/`:

```bash
cd ~/ros2_ws/src/my_robot_interfaces/msg
touch Turtle.msg TurtleArray.msg
```

##### **CREATED** `~/ros2_ws/src/my_robot_interfaces/msg/Turtle.msg`

```text
string name
float64 x
float64 y
float64 theta
```

##### **CREATED** `~/ros2_ws/src/my_robot_interfaces/msg/TurtleArray.msg`

```text
Turtle[] turtles
```

Register both messages in `my_robot_interfaces/CMakeLists.txt`:

##### **UPDATED** `~/ros2_ws/src/my_robot_interfaces/CMakeLists.txt`

```cmake
rosidl_generate_interfaces(${PROJECT_NAME}
  "msg/HardwareStatus.msg"
  "msg/LedStateArray.msg"
  "msg/Turtle.msg"
  "msg/TurtleArray.msg"
  "srv/ComputeRectangleArea.srv"
  "srv/SetLed.srv"
  "srv/CatchTurtle.srv"
)
```

> You can add `"srv/CatchTurtle.srv"` in Step 4 when you create that file—or create all three interfaces before building. For Step 3 alone, add `"msg/Turtle.msg"` and `"msg/TurtleArray.msg"` first.

Build `my_robot_interfaces`, source the workspace, and verify both messages:

```bash
cd ~/ros2_ws
colcon build --packages-select my_robot_interfaces
source install/setup.bash
ros2 interface show my_robot_interfaces/msg/Turtle
ros2 interface show my_robot_interfaces/msg/TurtleArray
```

**Expected output (`ros2 interface show my_robot_interfaces/msg/TurtleArray`):**

```text
Turtle[] turtles
	string name
	float64 x
	float64 y
	float64 theta
```

> Restart VS Code from a sourced terminal (`source ~/ros2_ws/install/setup.bash && cd ~/ros2_ws/src && code .`) so Python/C++ IntelliSense picks up the new `my_robot_interfaces` messages.

#### 2. Publish `/alive_turtles` from `turtle_spawner.py` & Verify via CLI

Update `turtle_spawner.py` to store spawned turtles in `self.alive_turtles_` and publish a `TurtleArray` message on `alive_turtles` whenever a new turtle spawns:

##### **UPDATED** `~/ros2_ws/src/turtlesim_catch_them_all/turtlesim_catch_them_all/turtle_spawner.py`

```python
# Add imports:
from my_robot_interfaces.msg import Turtle
from my_robot_interfaces.msg import TurtleArray
```

```python
    # In __init__:
        self.alive_turtles_ = []
        self.alive_turtles_publisher_ = self.create_publisher(
            TurtleArray, "alive_turtles", 10)
```

```python
    def publish_alive_turtles(self):
        msg = TurtleArray()
        msg.turtles = self.alive_turtles_
        self.alive_turtles_publisher_.publish(msg)

    def callback_call_spawn_service(self, future, request: Spawn.Request):
        response: Spawn.Response = future.result()
        if response.name != "":
            self.get_logger().info("New alive turtle: " + response.name)
            new_turtle = Turtle()
            new_turtle.name = response.name
            new_turtle.x = request.x
            new_turtle.y = request.y
            new_turtle.theta = request.theta
            self.alive_turtles_.append(new_turtle)
            self.publish_alive_turtles()
```

Verify the topic output before editing the controller:

```bash
# Terminal 1
ros2 run turtlesim turtlesim_node

# Terminal 2
ros2 run turtlesim_catch_them_all spawner

# Terminal 3
ros2 topic echo /alive_turtles
```

**Expected output (Terminal 3):**

```text
turtles:
- name: turtle2
  x: 4.12
  y: 7.85
  theta: 1.94
- name: turtle3
  x: 9.01
  y: 2.33
  theta: 5.10
---
```

Stop all terminals with `Ctrl + C`.

#### 3. Subscribe to `/alive_turtles` in `turtle_controller.py`

Replace the hardcoded `target_x_` / `target_y_` with `self.turtle_to_catch_: Turtle = None`, subscribe to `alive_turtles`, select `msg.turtles[0]` when non-empty, and guard `control_loop` with `if self.pose_ == None or self.turtle_to_catch_ == None: return`:

##### **UPDATED** `~/ros2_ws/src/turtlesim_catch_them_all/turtlesim_catch_them_all/turtle_controller.py`

```python
# Add imports:
from my_robot_interfaces.msg import Turtle
from my_robot_interfaces.msg import TurtleArray
```

```python
    # In __init__ (remove target_x_ and target_y_):
        self.turtle_to_catch_: Turtle = None
        self.pose_: Pose = None
        self.cmd_vel_publisher_ = self.create_publisher(
            Twist, "/turtle1/cmd_vel", 10)
        self.pose_subscriber_ = self.create_subscription(
            Pose, "/turtle1/pose", self.callback_pose, 10)
        self.alive_turtles_subscriber_ = self.create_subscription(
            TurtleArray, "alive_turtles", self.callback_alive_turtles, 10)
        self.control_loop_timer_ = self.create_timer(
            0.01, self.control_loop)

    def callback_alive_turtles(self, msg: TurtleArray):
        if len(msg.turtles) > 0:
            self.turtle_to_catch_ = msg.turtles[0]

    def control_loop(self):
        if self.pose_ == None or self.turtle_to_catch_ == None:
            return

        dist_x = self.turtle_to_catch_.x - self.pose_.x
        dist_y = self.turtle_to_catch_.y - self.pose_.y
        # ... rest of control_loop unchanged ...
```

Test across three terminals (`turtlesim_node`, `controller`, and `spawner`):

```bash
# Terminal 1
ros2 run turtlesim turtlesim_node

# Terminal 2
ros2 run turtlesim_catch_them_all controller

# Terminal 3
ros2 run turtlesim_catch_them_all spawner
```

`controller` stays idle until `spawner` spawns `turtle2`, then drives `turtle1` directly to `turtle2` and stops there. Stop all terminals with `Ctrl + C`.

---

### Step 4: Kill Caught Turtles via `/catch_turtle` Service

To keep `alive_turtles_` synchronized in one place, `turtle_controller` does not call `/kill` directly. Instead, `turtle_spawner` exposes a `/catch_turtle` service, calls `turtlesim`'s `/kill` service, removes the caught turtle from `alive_turtles_`, and republishes `/alive_turtles`.

#### 1. Inspect `/kill` & Create `CatchTurtle.srv`

Inspect and test `turtlesim`'s `/kill` service from the CLI:

```bash
# Terminal 1
ros2 run turtlesim turtlesim_node

# Terminal 2
ros2 service type /kill
ros2 interface show turtlesim/srv/Kill
ros2 service call /spawn turtlesim/srv/Spawn "{x: 3.0, y: 3.0, theta: 0.0, name: 'turtle2'}"
ros2 service call /kill turtlesim/srv/Kill "{name: 'turtle2'}"
```

**Expected output (`ros2 interface show turtlesim/srv/Kill`):**

```text
string name
---
```

Stop **Terminal 1** (`Ctrl + C`). Now create `CatchTurtle.srv` in `~/ros2_ws/src/my_robot_interfaces/srv/`:

```bash
cd ~/ros2_ws/src/my_robot_interfaces/srv
touch CatchTurtle.srv
```

##### **CREATED** `~/ros2_ws/src/my_robot_interfaces/srv/CatchTurtle.srv`

```text
string name
---
bool success
```

Ensure `"srv/CatchTurtle.srv"` is listed in `my_robot_interfaces/CMakeLists.txt`, build `my_robot_interfaces`, source, and verify:

```bash
cd ~/ros2_ws
colcon build --packages-select my_robot_interfaces
source install/setup.bash
ros2 interface show my_robot_interfaces/srv/CatchTurtle
```

**Expected output:**

```text
string name
---
bool success
```

#### 2. Add `/catch_turtle` Server & `/kill` Client in `turtle_spawner.py`

In `turtle_spawner.py`, add `kill_client_` (`/kill`), `catch_turtle_service_` (`catch_turtle`), `call_kill_service`, and `callback_call_kill_service` (which deletes the matching turtle from `self.alive_turtles_` and calls `self.publish_alive_turtles()`):

##### **UPDATED** `~/ros2_ws/src/turtlesim_catch_them_all/turtlesim_catch_them_all/turtle_spawner.py`

```python
# Add imports:
from turtlesim.srv import Kill
from my_robot_interfaces.srv import CatchTurtle
```

```python
    # In __init__:
        self.kill_client_ = self.create_client(Kill, "/kill")
        self.catch_turtle_service_ = self.create_service(
            CatchTurtle, "catch_turtle", self.callback_catch_turtle)
```

```python
    def callback_catch_turtle(self, request: CatchTurtle.Request, response: CatchTurtle.Response):
        self.call_kill_service(request.name)
        response.success = True
        return response

    def call_kill_service(self, turtle_name):
        while not self.kill_client_.wait_for_service(1.0):
            self.get_logger().warn("Waiting for kill service...")

        request = Kill.Request()
        request.name = turtle_name

        future = self.kill_client_.call_async(request)
        future.add_done_callback(
            partial(self.callback_call_kill_service, turtle_name=turtle_name))

    def callback_call_kill_service(self, future, turtle_name):
        for (i, turtle) in enumerate(self.alive_turtles_):
            if turtle.name == turtle_name:
                del self.alive_turtles_[i]
                self.publish_alive_turtles()
                break
```

#### 3. Call `/catch_turtle` from `turtle_controller.py`

In `turtle_controller.py`, add `catch_turtle_client_` and call `self.call_catch_turtle_service(self.turtle_to_catch_.name)` inside the `else:` branch when `distance <= 0.5`, then clear `self.turtle_to_catch_ = None` so `turtle1` stops sending velocity commands until the updated `/alive_turtles` list arrives:

##### **UPDATED** `~/ros2_ws/src/turtlesim_catch_them_all/turtlesim_catch_them_all/turtle_controller.py`

```python
# Add imports:
from functools import partial
from my_robot_interfaces.srv import CatchTurtle
```

```python
    # In __init__:
        self.catch_turtle_client_ = self.create_client(CatchTurtle, "catch_turtle")
```

```python
        # Inside control_loop() else branch:
        else:
            # target reached
            cmd.linear.x = 0.0
            cmd.angular.z = 0.0
            self.call_catch_turtle_service(self.turtle_to_catch_.name)
            self.turtle_to_catch_ = None
```

```python
    def call_catch_turtle_service(self, turtle_name):
        while not self.catch_turtle_client_.wait_for_service(1.0):
            self.get_logger().warn("Waiting for catch turtle service...")

        request = CatchTurtle.Request()
        request.name = turtle_name

        future = self.catch_turtle_client_.call_async(request)
        future.add_done_callback(
            partial(self.callback_call_catch_turtle_service, turtle_name=turtle_name))

    def callback_call_catch_turtle_service(self, future, turtle_name):
        response: CatchTurtle.Response = future.result()
        if not response.success:
            self.get_logger().error("Turtle " + turtle_name + " could not be removed")
```

Run all three nodes and verify `turtle1` catches and removes each turtle continuously:

```bash
# Terminal 1
ros2 run turtlesim turtlesim_node

# Terminal 2
ros2 run turtlesim_catch_them_all controller

# Terminal 3
ros2 run turtlesim_catch_them_all spawner
```

Stop all terminals with `Ctrl + C`.

---

### Step 5: Prioritize the Closest Turtle

If you temporarily lower the spawn timer period in `turtle_spawner.py` to `0.5` seconds and re-run, `turtle1` always chases the oldest turtle (`msg.turtles[0]`), often crossing right past nearby turtles.

Update `callback_alive_turtles` in `turtle_controller.py` with a `catch_closest_turtle_first_` flag (`True` by default) that scans `msg.turtles` for the minimum Euclidean distance from `self.pose_`—and because `callback_alive_turtles` runs every time `/alive_turtles` updates, `turtle1` dynamically retargets if a closer turtle spawns mid-chase:

##### **UPDATED** `~/ros2_ws/src/turtlesim_catch_them_all/turtlesim_catch_them_all/turtle_controller.py`

```python
    # In __init__:
        self.catch_closest_turtle_first_ = True
```

```python
    def callback_alive_turtles(self, msg: TurtleArray):
        if len(msg.turtles) > 0:
            if self.catch_closest_turtle_first_:
                closest_turtle = None
                closest_turtle_distance = None

                for turtle in msg.turtles:
                    dist_x = turtle.x - self.pose_.x
                    dist_y = turtle.y - self.pose_.y
                    distance = math.sqrt(dist_x * dist_x + dist_y * dist_y)
                    if closest_turtle == None or distance < closest_turtle_distance:
                        closest_turtle = turtle
                        closest_turtle_distance = distance
                self.turtle_to_catch_ = closest_turtle
            else:
                self.turtle_to_catch_ = msg.turtles[0]
```

Test with a `0.8` second spawn timer in `turtle_spawner.py`:

```bash
# Terminal 1
ros2 run turtlesim turtlesim_node

# Terminal 2
ros2 run turtlesim_catch_them_all controller

# Terminal 3
ros2 run turtlesim_catch_them_all spawner
```

`turtle1` now clears nearby turtles smoothly instead of crisscrossing the arena. Stop all terminals with `Ctrl + C`.

---

### Step 6: Parameters, Launch File & YAML Config (Final Code)

Replace hardcoded settings with ROS 2 parameters and wire all three nodes together in `my_robot_bringup`.

#### 1. Declare Parameters in `turtle_controller.py` & `turtle_spawner.py` (Final Code)

Expose `catch_closest_turtle_first` (default `True`) in `turtle_controller.py`:

##### **UPDATED** `~/ros2_ws/src/turtlesim_catch_them_all/turtlesim_catch_them_all/turtle_controller.py`

```python
#!/usr/bin/env python3
import math
import rclpy
from functools import partial
from rclpy.node import Node
from turtlesim.msg import Pose
from geometry_msgs.msg import Twist
from my_robot_interfaces.msg import Turtle
from my_robot_interfaces.msg import TurtleArray
from my_robot_interfaces.srv import CatchTurtle


class TurtleControllerNode(Node):
    def __init__(self):
        super().__init__("turtle_controller")
        self.declare_parameter("catch_closest_turtle_first", True)

        self.catch_closest_turtle_first_ = self.get_parameter(
            "catch_closest_turtle_first").value
        self.turtle_to_catch_: Turtle = None
        self.pose_: Pose = None
        self.cmd_vel_publisher_ = self.create_publisher(
            Twist, "/turtle1/cmd_vel", 10)
        self.pose_subscriber_ = self.create_subscription(
            Pose, "/turtle1/pose", self.callback_pose, 10)
        self.alive_turtles_subscriber_ = self.create_subscription(
            TurtleArray, "alive_turtles", self.callback_alive_turtles, 10)
        self.catch_turtle_client_ = self.create_client(CatchTurtle, "catch_turtle")
        self.control_loop_timer_ = self.create_timer(
            0.01, self.control_loop)

    def callback_pose(self, pose: Pose):
        self.pose_ = pose

    def callback_alive_turtles(self, msg: TurtleArray):
        if len(msg.turtles) > 0:
            if self.catch_closest_turtle_first_:
                closest_turtle = None
                closest_turtle_distance = None

                for turtle in msg.turtles:
                    dist_x = turtle.x - self.pose_.x
                    dist_y = turtle.y - self.pose_.y
                    distance = math.sqrt(dist_x * dist_x + dist_y * dist_y)
                    if closest_turtle == None or distance < closest_turtle_distance:
                        closest_turtle = turtle
                        closest_turtle_distance = distance
                self.turtle_to_catch_ = closest_turtle
            else:
                self.turtle_to_catch_ = msg.turtles[0]

    def control_loop(self):
        if self.pose_ == None or self.turtle_to_catch_ == None:
            return

        dist_x = self.turtle_to_catch_.x - self.pose_.x
        dist_y = self.turtle_to_catch_.y - self.pose_.y
        distance = math.sqrt(dist_x * dist_x + dist_y * dist_y)

        cmd = Twist()

        if distance > 0.5:
            # position
            cmd.linear.x = 2*distance

            # orientation
            goal_theta = math.atan2(dist_y, dist_x)
            diff = goal_theta - self.pose_.theta
            if diff > math.pi:
                diff -= 2*math.pi
            elif diff < -math.pi:
                diff += 2*math.pi
            cmd.angular.z = 6*diff
        else:
            # target reached
            cmd.linear.x = 0.0
            cmd.angular.z = 0.0
            self.call_catch_turtle_service(self.turtle_to_catch_.name)
            self.turtle_to_catch_ = None

        self.cmd_vel_publisher_.publish(cmd)

    def call_catch_turtle_service(self, turtle_name):
        while not self.catch_turtle_client_.wait_for_service(1.0):
            self.get_logger().warn("Waiting for catch turtle service...")

        request = CatchTurtle.Request()
        request.name = turtle_name

        future = self.catch_turtle_client_.call_async(request)
        future.add_done_callback(
            partial(self.callback_call_catch_turtle_service, turtle_name=turtle_name))

    def callback_call_catch_turtle_service(self, future, turtle_name):
        response: CatchTurtle.Response = future.result()
        if not response.success:
            self.get_logger().error("Turtle " + turtle_name + " could not be removed")


def main(args=None):
    rclpy.init(args=args)
    node = TurtleControllerNode()
    rclpy.spin(node)
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

Expose `turtle_name_prefix` (default `"turtle"`) and `spawn_frequency` (default `1.0` Hz, converted to timer period via `1.0 / self.spawn_frequency_`) in `turtle_spawner.py`:

##### **UPDATED** `~/ros2_ws/src/turtlesim_catch_them_all/turtlesim_catch_them_all/turtle_spawner.py`

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from functools import partial
import random
import math
from turtlesim.srv import Spawn
from turtlesim.srv import Kill
from my_robot_interfaces.msg import Turtle
from my_robot_interfaces.msg import TurtleArray
from my_robot_interfaces.srv import CatchTurtle


class TurtleSpawnerNode(Node):
    def __init__(self):
        super().__init__("turtle_spawner")
        self.declare_parameter("turtle_name_prefix", "turtle")
        self.declare_parameter("spawn_frequency", 1.0)

        self.turtle_name_prefix_ = self.get_parameter("turtle_name_prefix").value
        self.spawn_frequency_ = self.get_parameter("spawn_frequency").value
        self.turtle_counter_ = 0
        self.alive_turtles_ = []
        self.alive_turtles_publisher_ = self.create_publisher(
            TurtleArray, "alive_turtles", 10)
        self.spawn_client_ = self.create_client(Spawn, "/spawn")
        self.kill_client_ = self.create_client(Kill, "/kill")
        self.catch_turtle_service_ = self.create_service(
            CatchTurtle, "catch_turtle", self.callback_catch_turtle)
        self.spawn_turtle_timer_ = self.create_timer(
            1.0/self.spawn_frequency_, self.spawn_new_turtle)

    def callback_catch_turtle(self, request: CatchTurtle.Request, response: CatchTurtle.Response):
        self.call_kill_service(request.name)
        response.success = True
        return response

    def publish_alive_turtles(self):
        msg = TurtleArray()
        msg.turtles = self.alive_turtles_
        self.alive_turtles_publisher_.publish(msg)

    def spawn_new_turtle(self):
        self.turtle_counter_ += 1
        name = self.turtle_name_prefix_ + str(self.turtle_counter_)
        x = random.uniform(0.0, 11.0)
        y = random.uniform(0.0, 11.0)
        theta = random.uniform(0.0, 2*math.pi)
        self.call_spawn_service(name, x, y, theta)

    def call_spawn_service(self, turtle_name, x, y, theta):
        while not self.spawn_client_.wait_for_service(1.0):
            self.get_logger().warn("Waiting for spawn service...")

        request = Spawn.Request()
        request.x = x
        request.y = y
        request.theta = theta
        request.name = turtle_name

        future = self.spawn_client_.call_async(request)
        future.add_done_callback(
            partial(self.callback_call_spawn_service, request=request))

    def callback_call_spawn_service(self, future, request: Spawn.Request):
        response: Spawn.Response = future.result()
        if response.name != "":
            self.get_logger().info("New alive turtle: " + response.name)
            new_turtle = Turtle()
            new_turtle.name = response.name
            new_turtle.x = request.x
            new_turtle.y = request.y
            new_turtle.theta = request.theta
            self.alive_turtles_.append(new_turtle)
            self.publish_alive_turtles()

    def call_kill_service(self, turtle_name):
        while not self.kill_client_.wait_for_service(1.0):
            self.get_logger().warn("Waiting for kill service...")

        request = Kill.Request()
        request.name = turtle_name

        future = self.kill_client_.call_async(request)
        future.add_done_callback(
            partial(self.callback_call_kill_service, turtle_name=turtle_name))

    def callback_call_kill_service(self, future, turtle_name):
        for (i, turtle) in enumerate(self.alive_turtles_):
            if turtle.name == turtle_name:
                del self.alive_turtles_[i]
                self.publish_alive_turtles()
                break


def main(args=None):
    rclpy.init(args=args)
    node = TurtleSpawnerNode()
    rclpy.spin(node)
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

#### 2. Create Launch File & YAML Config in `my_robot_bringup`

Create `catch_them_all_config.yaml` and `turtlesim_catch_them_all.launch.xml` inside `my_robot_bringup` (whose `CMakeLists.txt` already installs both `launch` and `config`):

```bash
cd ~/ros2_ws/src/my_robot_bringup
touch config/catch_them_all_config.yaml
touch launch/turtlesim_catch_them_all.launch.xml
```

Verify the exact node names with `ros2 node list` (`/turtle_controller` and `/turtle_spawner`) and configure `catch_them_all_config.yaml`:

##### **CREATED** `~/ros2_ws/src/my_robot_bringup/config/catch_them_all_config.yaml`

```yaml
/turtle_controller:
  ros__parameters:
    catch_closest_turtle_first: True

/turtle_spawner:
  ros__parameters:
    turtle_name_prefix: "my_turtle"
    spawn_frequency: 1.5
```

Create `turtlesim_catch_them_all.launch.xml` to launch `turtlesim_node`, `controller`, and `spawner` while loading `catch_them_all_config.yaml`:

##### **CREATED** `~/ros2_ws/src/my_robot_bringup/launch/turtlesim_catch_them_all.launch.xml`

```xml
<!-- Commented lines are if you want to start the C++ executable instead of the Python one -->
<launch>
    <node pkg="turtlesim" exec="turtlesim_node" />
    <node pkg="turtlesim_catch_them_all" exec="controller">
    <!-- <node pkg="turtlesim_project_cpp" exec="controller"> -->
        <param from="$(find-pkg-share my_robot_bringup)/config/catch_them_all_config.yaml" />
    </node>
    <node pkg="turtlesim_catch_them_all" exec="spawner">
    <!-- <node pkg="turtlesim_project_cpp" exec="spawner"> -->
        <param from="$(find-pkg-share my_robot_bringup)/config/catch_them_all_config.yaml" />
    </node>
</launch>
```

Declare `turtlesim` and `turtlesim_catch_them_all` as execution dependencies in `my_robot_bringup/package.xml`:

##### **UPDATED** `~/ros2_ws/src/my_robot_bringup/package.xml`

```xml
<?xml version="1.0"?>
<?xml-model href="http://download.ros.org/schema/package_format3.xsd" schematypens="http://www.w3.org/2001/XMLSchema"?>
<package format="3">
  <name>my_robot_bringup</name>
  <version>0.0.0</version>
  <description>TODO: Package description</description>
  <maintainer email="ed@todo.todo">ed</maintainer>
  <license>TODO: License declaration</license>

  <buildtool_depend>ament_cmake</buildtool_depend>

  <exec_depend>my_py_pkg</exec_depend>
  <exec_depend>my_cpp_pkg</exec_depend>
  <exec_depend>turtlesim</exec_depend>
  <exec_depend>turtlesim_catch_them_all</exec_depend>

  <test_depend>ament_lint_auto</test_depend>
  <test_depend>ament_lint_common</test_depend>

  <export>
    <build_type>ament_cmake</build_type>
  </export>
</package>
```

#### 3. Build, Launch & Tune Parameters

Build the updated packages, source, and launch the entire application from one command:

```bash
# Terminal 1
cd ~/ros2_ws
colcon build --packages-select my_robot_interfaces turtlesim_catch_them_all my_robot_bringup --symlink-install
source install/setup.bash
ros2 launch my_robot_bringup turtlesim_catch_them_all.launch.xml

# Terminal 2
ros2 node list
rqt_graph
```

**Expected output (Terminal 1 & Terminal 2):**

```text
[INFO] [turtlesim_node-1]: process started with pid [12345]
[INFO] [controller-2]: process started with pid [12346]
[INFO] [spawner-3]: process started with pid [12347]
[spawner-3] [INFO] [1700000001.123456789] [turtle_spawner]: New alive turtle: my_turtle1
```

```text
/turtle_controller
/turtle_spawner
/turtlesim
```

To test a completely different setup—for example, `turtle_name_prefix: "test"` and `spawn_frequency: 5.0` (5 turtles/sec)—edit `catch_them_all_config.yaml`, rebuild `my_robot_bringup`, source, and relaunch without touching Python source files:

```bash
cd ~/ros2_ws
colcon build --packages-select my_robot_bringup
source install/setup.bash
ros2 launch my_robot_bringup turtlesim_catch_them_all.launch.xml
```

Stop all terminals with `Ctrl + C`.

---

### C++ Equivalent Package (`turtlesim_project_cpp`)

The equivalent C++ implementation uses a dedicated `ament_cmake` package (`turtlesim_project_cpp`) whose `controller` and `spawner` executables expose the exact same topics, services, and parameters—allowing seamless Python/C++ mixing or switching via `turtlesim_catch_them_all.launch.xml`.

#### 1. Create the C++ Package

```bash
cd ~/ros2_ws/src
ros2 pkg create turtlesim_project_cpp --build-type ament_cmake --dependencies rclcpp turtlesim geometry_msgs my_robot_interfaces
```

##### **CREATED** `~/ros2_ws/src/turtlesim_project_cpp/package.xml`

```xml
<?xml version="1.0"?>
<?xml-model href="http://download.ros.org/schema/package_format3.xsd" schematypens="http://www.w3.org/2001/XMLSchema"?>
<package format="3">
  <name>turtlesim_project_cpp</name>
  <version>0.0.0</version>
  <description>TODO: Package description</description>
  <maintainer email="ed@todo.todo">ed</maintainer>
  <license>TODO: License declaration</license>

  <buildtool_depend>ament_cmake</buildtool_depend>

  <depend>rclcpp</depend>
  <depend>turtlesim</depend>
  <depend>geometry_msgs</depend>
  <depend>my_robot_interfaces</depend>

  <test_depend>ament_lint_auto</test_depend>
  <test_depend>ament_lint_common</test_depend>

  <export>
    <build_type>ament_cmake</build_type>
  </export>
</package>
```

#### 2. `turtle_controller.cpp` & `turtle_spawner.cpp` (Final Code)

##### **CREATED** `~/ros2_ws/src/turtlesim_project_cpp/src/turtle_controller.cpp`

```cpp
#include "rclcpp/rclcpp.hpp"
#include <cmath>
#include "turtlesim/msg/pose.hpp"
#include "geometry_msgs/msg/twist.hpp"
#include "my_robot_interfaces/msg/turtle.hpp"
#include "my_robot_interfaces/msg/turtle_array.hpp"
#include "my_robot_interfaces/srv/catch_turtle.hpp"

using namespace std::chrono_literals;
using namespace std::placeholders;

class TurtleControllerNode : public rclcpp::Node
{
public:
    TurtleControllerNode() : Node("turtle_controller"), name_("turtle1"), turtlesim_up_(false)
    {
        this->declare_parameter("catch_closest_turtle_first", true);
        catch_closest_turtle_first_ = this->get_parameter("catch_closest_turtle_first").as_bool();

        cmd_vel_publisher_ = this->create_publisher<geometry_msgs::msg::Twist>(
            name_ + "/cmd_vel", 10);
        pose_subscriber_ = this->create_subscription<turtlesim::msg::Pose>(
            name_ + "/pose", 10, std::bind(&TurtleControllerNode::callbackPose, this, _1));
        alive_turtles_subscriber_ = this->create_subscription<my_robot_interfaces::msg::TurtleArray>(
            "alive_turtles", 10, std::bind(&TurtleControllerNode::callbackAliveTurtles, this, _1));
        catch_turtle_client_ = this->create_client<my_robot_interfaces::srv::CatchTurtle>("catch_turtle");

        control_loop_timer_ = this->create_wall_timer(
            0.01s, std::bind(&TurtleControllerNode::controlLoop, this));
    }

private:
    void callbackPose(const turtlesim::msg::Pose::SharedPtr pose)
    {
        pose_ = *pose.get();
        turtlesim_up_ = true;
    }

    double getDistanceFromCurrentPose(my_robot_interfaces::msg::Turtle turtle)
    {
        double dist_x = turtle.x - pose_.x;
        double dist_y = turtle.y - pose_.y;
        return std::sqrt(dist_x * dist_x + dist_y * dist_y);
    }


    void callbackAliveTurtles(const my_robot_interfaces::msg::TurtleArray::SharedPtr msg)
    {
        if (!msg->turtles.empty())
        {
            if (catch_closest_turtle_first_)
            {
                my_robot_interfaces::msg::Turtle closest_turtle = msg->turtles.at(0);
                double closest_turtle_distance = getDistanceFromCurrentPose(closest_turtle);

                for (int i = 1; i < (int)msg->turtles.size(); i++)
                {
                    double distance = getDistanceFromCurrentPose(msg->turtles.at(i));
                    if (distance < closest_turtle_distance)
                    {
                        closest_turtle = msg->turtles.at(i);
                        closest_turtle_distance = distance;
                    }
                }

                turtle_to_catch_ = closest_turtle;
            }
            else
            {
                turtle_to_catch_ = msg->turtles.at(0);
            }
        }
    }

    void publishCmdVel(double x, double theta)
    {
        auto msg = geometry_msgs::msg::Twist();
        msg.linear.x = x;
        msg.angular.z = theta;
        cmd_vel_publisher_->publish(msg);
    }

    void controlLoop()
    {
        if (!turtlesim_up_ || turtle_to_catch_.name == "")
        {
            return;
        }

        double dist_x = turtle_to_catch_.x - pose_.x;
        double dist_y = turtle_to_catch_.y - pose_.y;
        double distance = std::sqrt(dist_x * dist_x + dist_y * dist_y);

        auto msg = geometry_msgs::msg::Twist();

        if (distance > 0.5)
        {
            // position
            msg.linear.x = 2 * distance;

            // orientation
            double steering_angle = std::atan2(dist_y, dist_x);
            double angle_diff = steering_angle - pose_.theta;
            if (angle_diff > M_PI)
            {
                angle_diff -= 2 * M_PI;
            }
            else if (angle_diff < -M_PI)
            {
                angle_diff += 2 * M_PI;
            }
            msg.angular.z = 6 * angle_diff;
        }
        else
        {
            // target reached!
            msg.linear.x = 0.0;
            msg.angular.z = 0.0;
            callCatchTurtleService(turtle_to_catch_.name);
            turtle_to_catch_.name = "";
        }

        cmd_vel_publisher_->publish(msg);
    }

    void callCatchTurtleService(std::string turtle_name)
    {
        while (!catch_turtle_client_->wait_for_service(1s))
        {
            RCLCPP_WARN(this->get_logger(), "Waiting for Service Server to be up...");
        }

        auto request = std::make_shared<my_robot_interfaces::srv::CatchTurtle::Request>();
        request->name = turtle_name;

        catch_turtle_client_->async_send_request(
            request, std::bind(&TurtleControllerNode::callbackCallCatchTurtleService, this, _1));
    }

    void callbackCallCatchTurtleService(rclcpp::Client<my_robot_interfaces::srv::CatchTurtle>::SharedFuture future)
    {
        auto response = future.get();
        if (!response->success)
        {
            RCLCPP_ERROR(this->get_logger(), "Failed to remove turtle");
        }
    }

    std::string name_;
    turtlesim::msg::Pose pose_;
    bool turtlesim_up_;
    bool catch_closest_turtle_first_;
    my_robot_interfaces::msg::Turtle turtle_to_catch_;

    rclcpp::Publisher<geometry_msgs::msg::Twist>::SharedPtr cmd_vel_publisher_;
    rclcpp::Subscription<turtlesim::msg::Pose>::SharedPtr pose_subscriber_;
    rclcpp::Subscription<my_robot_interfaces::msg::TurtleArray>::SharedPtr alive_turtles_subscriber_;
    rclcpp::Client<my_robot_interfaces::srv::CatchTurtle>::SharedPtr catch_turtle_client_;
    rclcpp::TimerBase::SharedPtr control_loop_timer_;
};

int main(int argc, char **argv)
{
    rclcpp::init(argc, argv);
    auto node = std::make_shared<TurtleControllerNode>();
    rclcpp::spin(node);
    rclcpp::shutdown();
    return 0;
}
```

##### **CREATED** `~/ros2_ws/src/turtlesim_project_cpp/src/turtle_spawner.cpp`

```cpp
#include "rclcpp/rclcpp.hpp"
#include <cmath>
#include "turtlesim/srv/spawn.hpp"
#include "turtlesim/srv/kill.hpp"
#include "my_robot_interfaces/msg/turtle.hpp"
#include "my_robot_interfaces/msg/turtle_array.hpp"
#include "my_robot_interfaces/srv/catch_turtle.hpp"

using namespace std::placeholders;
using namespace std::chrono_literals;

class TurtleSpawnerNode : public rclcpp::Node
{
public:
    TurtleSpawnerNode() : Node("turtle_spawner"), turtle_counter_(0)
    {
        this->declare_parameter("turtle_name_prefix", "turtle");
        this->declare_parameter("spawn_frequency", 0.5);
        turtle_name_prefix_ = this->get_parameter("turtle_name_prefix").as_string();
        spawn_frequency_ = this->get_parameter("spawn_frequency").as_double();

        alive_turtles_publisher_ =
            this->create_publisher<my_robot_interfaces::msg::TurtleArray>("alive_turtles", 10);
        spawn_client_ = this->create_client<turtlesim::srv::Spawn>("spawn");
        kill_client_= this->create_client<turtlesim::srv::Kill>("kill");
        catch_turtle_service_ = this->create_service<my_robot_interfaces::srv::CatchTurtle>(
            "catch_turtle", std::bind(&TurtleSpawnerNode::callbackCatchTurtle, this, _1, _2));
        spawn_turtle_timer_ = this->create_wall_timer(
            std::chrono::milliseconds((int)(1000.0 / spawn_frequency_)),
            std::bind(&TurtleSpawnerNode::spawnNewTurtle, this));
    }

private:
    void publishAliveTurtles()
    {
        auto msg = my_robot_interfaces::msg::TurtleArray();
        msg.turtles = alive_turtles_;
        alive_turtles_publisher_->publish(msg);
    }

    void callbackCatchTurtle(const my_robot_interfaces::srv::CatchTurtle::Request::SharedPtr request,
                             const my_robot_interfaces::srv::CatchTurtle::Response::SharedPtr response)
    {
        callKillTurtleService(request->name);
        response->success = true;
    }

    // returns random double number in range [0.0, 1.0)
    double randomDouble()
    {
        return double(std::rand()) / (double(RAND_MAX) + 1.0);
    }

    void spawnNewTurtle()
    {
        turtle_counter_++;
        auto name = turtle_name_prefix_ + std::to_string(turtle_counter_);
        double x = randomDouble() * 10.0;
        double y = randomDouble() * 10.0;
        double theta = randomDouble() * 2 * M_PI;

        callSpawnTurtleService(name, x, y, theta);
    }

    void callSpawnTurtleService(std::string turtle_name, double x, double y, double theta)
    {
        while (!spawn_client_->wait_for_service(1s))
        {
            RCLCPP_WARN(this->get_logger(), "Waiting for Service Server to be up...");
        }

        auto request = std::make_shared<turtlesim::srv::Spawn::Request>();
        request->name = turtle_name;
        request->x = x;
        request->y = y;
        request->theta = theta;

        turtle_to_save_ = my_robot_interfaces::msg::Turtle();
        turtle_to_save_.name = turtle_name;
        turtle_to_save_.x = x;
        turtle_to_save_.y = y;
        turtle_to_save_.theta = theta;

        spawn_client_->async_send_request(
            request, std::bind(&TurtleSpawnerNode::callbackCallSpawnTurtleService, this, _1));
    }

    void callbackCallSpawnTurtleService(rclcpp::Client<turtlesim::srv::Spawn>::SharedFuture future)
    {
        auto response = future.get();
        if (response->name != "")
        {
            RCLCPP_INFO(this->get_logger(), "Turtle %s is now alive.", response->name.c_str());
            auto new_turtle = my_robot_interfaces::msg::Turtle();
            new_turtle.name = turtle_to_save_.name;
            new_turtle.x = turtle_to_save_.x;
            new_turtle.y = turtle_to_save_.y;
            new_turtle.theta = turtle_to_save_.theta;
            alive_turtles_.push_back(new_turtle);
            publishAliveTurtles();

        }
    }

    void callKillTurtleService(std::string turtle_name)
    {
        while (!kill_client_->wait_for_service(std::chrono::seconds(1)))
        {
            RCLCPP_WARN(this->get_logger(), "Waiting for Service Server to be up...");
        }

        auto request = std::make_shared<turtlesim::srv::Kill::Request>();
        request->name = turtle_name;

        turtle_to_remove_ = turtle_name;

        kill_client_->async_send_request(
            request, std::bind(&TurtleSpawnerNode::callbackCallKillTurtleService, this, _1));
    }

    void callbackCallKillTurtleService(rclcpp::Client<turtlesim::srv::Kill>::SharedFuture future)
    {
        (void)future;
        for (int i = 0; i < (int)alive_turtles_.size(); i++)
        {
            if (alive_turtles_.at(i).name == turtle_to_remove_)
            {
                alive_turtles_.erase(alive_turtles_.begin() + i);
                publishAliveTurtles();
                break;
            }
        }
    }


    std::string turtle_name_prefix_;
    int turtle_counter_;
    double spawn_frequency_;
    my_robot_interfaces::msg::Turtle turtle_to_save_;
    std::vector<my_robot_interfaces::msg::Turtle> alive_turtles_;
    std::string turtle_to_remove_;

    rclcpp::Publisher<my_robot_interfaces::msg::TurtleArray>::SharedPtr alive_turtles_publisher_;
    rclcpp::Client<turtlesim::srv::Spawn>::SharedPtr spawn_client_;
    rclcpp::Client<turtlesim::srv::Kill>::SharedPtr kill_client_;
    rclcpp::Service<my_robot_interfaces::srv::CatchTurtle>::SharedPtr catch_turtle_service_;
    rclcpp::TimerBase::SharedPtr spawn_turtle_timer_;

};

int main(int argc, char **argv)
{
    rclcpp::init(argc, argv);
    auto node = std::make_shared<TurtleSpawnerNode>();
    rclcpp::spin(node);
    rclcpp::shutdown();
    return 0;
}
```

#### 3. Configure `CMakeLists.txt`, Build & Run

##### **UPDATED** `~/ros2_ws/src/turtlesim_project_cpp/CMakeLists.txt`

```cmake
cmake_minimum_required(VERSION 3.8)
project(turtlesim_project_cpp)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

# find dependencies
find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(turtlesim REQUIRED)
find_package(geometry_msgs REQUIRED)
find_package(my_robot_interfaces REQUIRED)

add_executable(controller src/turtle_controller.cpp)
ament_target_dependencies(controller rclcpp turtlesim geometry_msgs my_robot_interfaces)

add_executable(spawner src/turtle_spawner.cpp)
ament_target_dependencies(spawner rclcpp turtlesim my_robot_interfaces)

install(TARGETS
  controller
  spawner
  DESTINATION lib/${PROJECT_NAME}
)

ament_package()
```

Build `turtlesim_project_cpp`, source, and run directly (or uncomment the `turtlesim_project_cpp` lines in `turtlesim_catch_them_all.launch.xml`):

```bash
cd ~/ros2_ws
colcon build --packages-select turtlesim_project_cpp
source install/setup.bash
```

```bash
# Terminal 1
ros2 run turtlesim turtlesim_node

# Terminal 2
ros2 run turtlesim_project_cpp controller

# Terminal 3
ros2 run turtlesim_project_cpp spawner
```

Stop all terminals with `Ctrl + C`.
