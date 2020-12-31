# Introduction

This page describes one concrete way to set up a virtual testing environment where experiments with the xdp package can be performed safely.

# Prerequisites

1. Familiarity with Linux and virtualization.
2. Host computer with enough memory and CPU cores to run at least 2 virtual machines.
3. Some up-to-date distribution of Linux as the host OS, e.g. Fedora Linux.

# Steps

## Install Virtual Machine Manager

In _Software_ app, look for and install the _Virtual Machine Manager_, it's a GUI which allows to manage KVM/QEMU virtual machines and virtual networks that connect them.

<a href="https://ibb.co/jGZB598"><img src="https://i.ibb.co/jGZB598/Screenshot-from-2020-12-31-15-40-56.png" alt="Screenshot-from-2020-12-31-15-40-56" border="0"></a>

## Create an isolated virtual network for XDP experiments

Open _Virtual Machine Manager_, click _Edit_ → _Connection Details_ → _Virtual Networks_ and add a new 'isolated' network for XDP experiments, each VM will have a second network interface connected to this network to enable the VMs to communicate using XDP with each other without risking leaking the packets into your home/office network.

<a href="https://ibb.co/TP3xVbP"><img src="https://i.ibb.co/TP3xVbP/Screenshot-from-2020-12-31-15-52-00.png" alt="Screenshot-from-2020-12-31-15-52-00" border="0"></a>

## Install and configure an Ubuntu 20.04 VM

[Download Ubuntu 20.04 Server ISO](https://releases.ubuntu.com/20.04/ubuntu-20.04.1-live-server-amd64.iso.torrent) and use it to create a new virtual machine in _Virtual Machine Manager_.

Once the VM is installed, log in and install the software that you will need, it's better to do this now, because we will use this first VM as a "template" to instantiate a second VM, for example:
```
sudo apt install ethtool tmux git golang vim netcat iperf3 tcpdump
go get github.com/asavie/xdp
```

### Configure the second network interface

Shut down the VM and in it's window, click _View_ → _Details_ → _Add Hardware_ and add a second network interface, putting it inside the XDP test network and adding the `<driver name="vhost" queues="X"/>` (where X is the number of queues you want the network interface to have) line in the network interface's XML, to enable multi-queue.

<a href="https://ibb.co/xGkX2nB"><img src="https://i.ibb.co/xGkX2nB/Screenshot-from-2020-12-31-15-58-34.png" alt="Screenshot-from-2020-12-31-15-58-34" border="0"></a> <a href="https://ibb.co/SmSwHZ6"><img src="https://i.ibb.co/SmSwHZ6/Screenshot-from-2020-12-31-15-58-57.png" alt="Screenshot-from-2020-12-31-15-58-57" border="0"></a>

## Clone the first VM to create a pair of testing VMs

Right-click on the original Ubuntu VM and then click _Clone..._.

Log into the cloned VM using the _Virtual Machine Manager_'s GUI console and

1. Change the hostname of the cloned VM:
```
sudo hostnamctl set-hostname u002
# Edit /etc/hosts to add an entry for 127.0.0.1 for the new hostname:
sudo vi /etc/hosts
```

2. Generate a new machine ID so that the cloned VM doesn't get the same IP address as the original VM:
```
sudo rm -f /etc/machine-id
sudo systemd-machine-id-setup
sudo reboot
```

## Check if configuration is working and start experimenting

Bring the second network interfaces up on each VM by running `sudo dhclient enp6s0` and not the IP address that was assigned to the second network interface by running `ip addr`.

Try pinging the other VM using the second network interface's IP address to check that there's connectivity between the VMs.

Before starting the experiments, you might want to configure the queues on the second network interface, you can do that using the `sudo ethtool -L enp6s0 combined X` command, where _X_ is the number of RX queues you want the network interface to have.
It seems that at least in Linux kernel 5.4, the [virtio_net driver](https://github.com/torvalds/linux/blob/master/drivers/net/virtio_net.c) doesn't allow any more fine-tuning than this (e.g. the `ethtool -N` command is not supported), but it's still enough to be able to experiment with multiple queues.

Start experimenting with XDP!

# References

* https://fedoramagazine.org/full-virtualization-system-on-fedora-workstation-30/
* https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/virtualization_tuning_and_optimization_guide/sect-virtualization_tuning_optimization_guide-networking-techniques
* https://unix.stackexchange.com/questions/419321/why-are-my-cloned-linux-vms-fighting-for-the-same-ip