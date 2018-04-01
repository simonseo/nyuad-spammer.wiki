IP: http://139.59.92.250/  
OS: Ubuntu 16.04.4  
1 vCPU  
25GB SSD  
1 TB transfer rate  

`root@nyuad-spammer:~# lspci -nnk | grep net -A2`  
`00:03.0 Ethernet controller [0200]: Red Hat, Inc Virtio network device [1af4:1000]`  
&nbsp;&nbsp;&nbsp;&nbsp;`Subsystem: Red Hat, Inc Virtio network device [1af4:0001]`  
	&nbsp;&nbsp;&nbsp;&nbsp;`Kernel driver in use: virtio-pci`  
`00:04.0 Ethernet controller [0200]: Red Hat, Inc Virtio network device [1af4:1000]`  
	&nbsp;&nbsp;&nbsp;&nbsp;`Subsystem: Red Hat, Inc Virtio network device [1af4:0001]`  
	&nbsp;&nbsp;&nbsp;&nbsp;`Kernel driver in use: virtio-pci`  
`00:05.0 SCSI storage controller [0100]: Red Hat, Inc Virtio SCSI [1af4:1004] `  


`root@nyuad-spammer:~# hwinfo --short`\
`> pppoe.2: discovery                                        `\
`cpu:                                                            `\
                       &nbsp;&nbsp;&nbsp;&nbsp;`Intel(R) Xeon(R) CPU E5-2650L v3 @ 1.80GHz, 1800 MHz`\
`keyboard:`\
  &nbsp;&nbsp;&nbsp;&nbsp;`/dev/input/event1    AT Translated Set 2 keyboard`\
  &nbsp;&nbsp;&nbsp;&nbsp;`/dev/ttyS0           serial console`\
`mouse:`\
  &nbsp;&nbsp;&nbsp;&nbsp;`/dev/input/mice      VirtualPS/2 VMware VMMouse`\
  &nbsp;&nbsp;&nbsp;&nbsp;`/dev/input/mice      VirtualPS/2 VMware VMMouse`\
`graphics card:`\
                       &nbsp;&nbsp;&nbsp;&nbsp;`Red Hat QEMU Virtual Machine`\
`storage:`\
                       &nbsp;&nbsp;&nbsp;&nbsp;`Floppy disk controller`\
                       &nbsp;&nbsp;&nbsp;&nbsp;`Red Hat Qemu virtual machine`\
                       &nbsp;&nbsp;&nbsp;&nbsp;`Red Hat Virtio SCSI`\
                       &nbsp;&nbsp;&nbsp;&nbsp;`Red Hat Virtio block device`\
                       &nbsp;&nbsp;&nbsp;&nbsp;`Virtio Storage 0`\
`network:`\
                       &nbsp;&nbsp;&nbsp;&nbsp;`Red Hat Virtio network device`\
                       &nbsp;&nbsp;&nbsp;&nbsp;`Red Hat Virtio network device`\
  &nbsp;&nbsp;&nbsp;&nbsp;`eth0                 Virtio Ethernet Card 0`\
  &nbsp;&nbsp;&nbsp;&nbsp;`eth1                 Virtio Ethernet Card 1`\
`network interface:`\
  &nbsp;&nbsp;&nbsp;&nbsp;`eth1                 Ethernet network interface`\
  &nbsp;&nbsp;&nbsp;&nbsp;`eth0                 Ethernet network interface`\
  &nbsp;&nbsp;&nbsp;&nbsp;`lo                   Loopback network interface`\
`disk:`\
  &nbsp;&nbsp;&nbsp;&nbsp;`/dev/vda             Disk`\
`partition:`\
 &nbsp;&nbsp;&nbsp;&nbsp; `/dev/vda1            Partition`\
  &nbsp;&nbsp;&nbsp;&nbsp;`/dev/vda14           Partition`\
  &nbsp;&nbsp;&nbsp;&nbsp;`/dev/vda15           Partition`\
`usb controller:`\
                       &nbsp;&nbsp;&nbsp;&nbsp;`Red Hat QEMU Virtual Machine`\
`bios:`\
                       &nbsp;&nbsp;&nbsp;&nbsp;`BIOS`\
`bridge:`\
                       &nbsp;&nbsp;&nbsp;&nbsp;`Red Hat Qemu virtual machine`\
                       &nbsp;&nbsp;&nbsp;&nbsp;`Red Hat Qemu virtual machine`\
                       &nbsp;&nbsp;&nbsp;&nbsp;`Red Hat Qemu virtual machine`\
`hub:`\
                       &nbsp;&nbsp;&nbsp;&nbsp;`Linux Foundation 1.1 root hub`\
`memory:`\
                       &nbsp;&nbsp;&nbsp;&nbsp;`Main Memory`\
`unknown:`\
                       &nbsp;&nbsp;&nbsp;&nbsp;`FPU`\
                       &nbsp;&nbsp;&nbsp;&nbsp;`DMA controller`\
                       &nbsp;&nbsp;&nbsp;&nbsp;`PIC`\
                       &nbsp;&nbsp;&nbsp;&nbsp;`Keyboard controller`\
                       &nbsp;&nbsp;&nbsp;&nbsp;`PS/2 Controller`\
                       &nbsp;&nbsp;&nbsp;&nbsp;`Red Hat Virtio memory balloon`\
                       &nbsp;&nbsp;&nbsp;&nbsp;`Virtio Unclassified device`\
                       &nbsp;&nbsp;&nbsp;&nbsp;`Virtio Unclassified device`\
  `/dev/ttyS0           16550A`\
