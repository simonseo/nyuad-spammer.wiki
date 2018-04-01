IP: http://139.59.92.250/
OS: Ubuntu 16.04.4
1 vCPU
25GB SSD
1 TB transfer rate

`root@nyuad-spammer:~# lspci -nnk | grep net -A2`
`00:03.0 Ethernet controller [0200]: Red Hat, Inc Virtio network device [1af4:1000]`
	`Subsystem: Red Hat, Inc Virtio network device [1af4:0001]`
	`Kernel driver in use: virtio-pci`
`00:04.0 Ethernet controller [0200]: Red Hat, Inc Virtio network device [1af4:1000]`
	`Subsystem: Red Hat, Inc Virtio network device [1af4:0001]`
	`Kernel driver in use: virtio-pci`
`00:05.0 SCSI storage controller [0100]: Red Hat, Inc Virtio SCSI [1af4:1004] `


`root@nyuad-spammer:~# hwinfo --short`
`> pppoe.2: discovery                                        `
`cpu:                                                            `
                       `Intel(R) Xeon(R) CPU E5-2650L v3 @ 1.80GHz, 1800 MHz`
`keyboard:`
  `/dev/input/event1    AT Translated Set 2 keyboard`
  `/dev/ttyS0           serial console`
`mouse:`
  `/dev/input/mice      VirtualPS/2 VMware VMMouse`
  `/dev/input/mice      VirtualPS/2 VMware VMMouse`
`graphics card:`
                       `Red Hat QEMU Virtual Machine`
`storage:`
                       `Floppy disk controller`
                       `Red Hat Qemu virtual machine`
                       `Red Hat Virtio SCSI`
                       `Red Hat Virtio block device`
                       `Virtio Storage 0`
`network:`
                       `Red Hat Virtio network device`
                       `Red Hat Virtio network device`
  `eth0                 Virtio Ethernet Card 0`
  `eth1                 Virtio Ethernet Card 1`
`network interface:`
  `eth1                 Ethernet network interface`
  `eth0                 Ethernet network interface`
  `lo                   Loopback network interface`
`disk:`
  `/dev/vda             Disk`
`partition:`
  `/dev/vda1            Partition`
  `/dev/vda14           Partition`
  `/dev/vda15           Partition`
`usb controller:`
                       `Red Hat QEMU Virtual Machine`
`bios:`
                       `BIOS`
`bridge:`
                       `Red Hat Qemu virtual machine`
                       `Red Hat Qemu virtual machine`
                       `Red Hat Qemu virtual machine`
`hub:`
                       `Linux Foundation 1.1 root hub`
`memory:`
                       `Main Memory`
`unknown:`
                       `FPU`
                       `DMA controller`
                       `PIC`
                       `Keyboard controller`
                       `PS/2 Controller`
                       `Red Hat Virtio memory balloon`
                       `Virtio Unclassified device`
                       `Virtio Unclassified device`
  `/dev/ttyS0           16550A`
