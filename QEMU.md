# Virtual Machines with QEMU

* Create disk

```
qemu-img create -f raw debian9-amd64.img 15G
```

* Start machine

Create a shell script:

```
#!/bin/sh
exec qemu-system-x86_64 -enable-kvm \
     -machine type=pc,accel=kvm \
     -cpu host \
     -smp 2 \
     -m 1536M \
     -drive file=debian9-amd64.img,format=raw,if=virtio \
     -netdev user,id=net0,hostfwd=tcp::22961-:22 \
     -device virtio-net-pci,netdev=net0 \
     -usb \
     -device usb-tablet \
     -name "debian9-amd64" \
     $@
```

Use `qemu-system-i386` if a 32 bit machine is needed.

Start VM: `./qemu-ubuntu.sh`

* Start machine and boot from a ISO

Run the above script with arguments:
`./qemu-ubuntu.sh -boot d -cdrom ubuntu-16.04.6-desktop-i386.iso`