# Install CLORE.AI Hosting

## System requirements

* Ubuntu Server 18.04+ (Recommended Ubuntu Server 24.04+) or HiveOS
* GPU: NVIDIA
* CUDA: 11.7+ (Recommended 13.0+)
* RAM: Minimum 4 GB (16 GB+ recommended — many AI workloads benefit from more memory)
* Disk: Minimum 32 GB

## About the workloads

CLORE.AI lets customers rent your system for everything from everyday tasks to heavy 3D rendering and AI training. These intensive workloads often benefit from faster CPUs and extra RAM. You’re not required to upgrade, but higher specs can earn you a higher price. Above all, maintain excellent uptime—any avoidable downtime can create problems for your customers.

## Step-by-step installation

### 1. Install Ubuntu Server 24.04+ on your system

We also recommend installing openssh-server so you can connect to the system remotely.

### 2. Install NVIDIA drivers

#### If you’re running Ubuntu

Connect over SSH and list available drivers:

`ubuntu-drivers list`

Example output:

``` bash
nvidia-driver-515
nvidia-driver-510-server
nvidia-driver-390
nvidia-driver-520
nvidia-driver-515-server
nvidia-driver-470-server
nvidia-driver-470
nvidia-driver-510
nvidia-driver-450-server
nvidia-driver-418-server
```

Install the latest non-server driver. For the list above:
`sudo apt install nvidia-driver-520`

#### If you’re using HiveOS (ensure CUDA 11.7+)

Example:

``` bash
nvidia-driver-update 515.86.01 --force
```

### 3. Reboot

`sudo reboot`

### 4. Install the CLORE.AI Hosting

Switch to root:
`sudo -i`

Run the installer:

``` bash
bash <(curl -s https://gitlab.com/cloreai-public/hosting-agent-installer/-/raw/legacy/install.sh)
```

When the installation completes, you’ll see INSTALLATION COMPLETE and be prompted to run:
`/opt/clore-hosting/clore.sh --init-token <token>`
You’ll get this token from clore.ai when you create your server.

### 5. Reboot again

After you successfully connect your machine to CLORE.AI, perform one final reboot. The machine should appear as Running in your dashboard, where you can set the rental price and adjust availability.

## Final note (uptime & maintenance)

Do not power off your machine while it’s rented. If you need to shut it down for maintenance or to move it, first set its availability to "Not available" in the settings and wait until it’s no longer rented.

We also recommend enabling “Power on after AC power loss” in your BIOS, so the system automatically starts when power is restored—this helps minimize downtime.
