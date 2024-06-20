Welcome to the KVM wiki!

1. ...todo
2. ...todo
3. ...todo
4. ...todo
5. DM-Multipath Setup Overview (see https://help.ubuntu.com/lts/serverguide/device-mapper-multipathing.html).
DM-Multipath includes compiled-in default settings that are suitable for common multipath configurations. Setting up DM-multipath is often a simple procedure. The basic procedure for configuring your system with DM-Multipath is as follows:

Install the packages _**multipath-tools**_ (and _**multipath-tools-boot**_ if you need to boot from multipath device; I don't need it).

<pre> root@kvmserver:~# apt install multipath-tools </pre>

Create an empty config file, /etc/multipath.conf, that re-defines the following

If necessary, edit the multipath.conf configuration file to modify default values and save the updated file.

Start the multipath daemon

Update initial ramdisk (??? probably if you need to boot from multipath device; I don't need it).

For detailed setup instructions for multipath configuration see Section, Setting Up DM-Multipath.

_**A basic**_ /etc/multipath.conf _**need not even exist!**_ 
<br>When multipath is run without an accompanying /etc/multipath.conf, it draws from it's internal database to find a suitable configuration, it also draws from it's internal blacklist.

If after running _**multipath -ll**_ without a config file, no multipaths are discovered, one must proceed to increase the verbosity to discover why a multipath was not created.
<br>Consider referencing the SAN vendor's documentation, the multipath example config files found in /usr/share/doc/multipath-tools/examples, and the live multipathd database:

<pre># echo 'show config' | multipathd -k > multipath.conf-live</pre>

and restart multipathd:

</pre># systemctl restart multipath-tools.service</pre>

Now the "show config" command will return the live database.

So far I didnt use /etc/multipath.conf and use default system values.

Just add an entry to /dev/fstab as:
<pre>
....
/dev/mapper/3600d0231000be73843ce43536d7953ba-part1 /Storage0Lun0 ext3    errors=remount-ro 0       2
</pre>
6. ...todo Create new VM
<br>...todo configure VM options...
<br> Use **"qemu-img"** command to create new disk(s)...
<br> (use "man qemu-img" to see the full options) e.g.:
<pre>
# qemu-img create -f qcow2  Disk0.qcow2 8G
</pre>
7. Migrate a Windows VM from VMware (vSphere, Workstation, Player) to KVM:
<br> see https://platform9.com/support/migrate­a­windows­vm­from­vsphere­to­kvm/
<br> After virtio driver setup, should you convert VMDK file, you can use **"qemu-img"** command
<br> (use "man qemu-img" to see the full options) e.g.:
<pre>
# qemu-img convert -f vmdk -O qcow2 Disk0.vmdk Disk0.qcow2
</pre>
<i>
<u>NOTE:</u>
<br> "qemu-img convert" can handles a lot of formats! Sometimes I also used it to convert VMware disk image to Hyper-V.
<br>
<br> Should you get this Windows mount error message:
</i>
<pre>
Attach VHD gives an error:
   The requested operation could not be completed due to a virtual disk
system limitation. Virtual hard disk files must be uncompressed and unencrypted and must not be sparse.
</pre>
<i>
... Try "qemu-img" convert with below options:
</i>
<pre>
# qemu-img convert -f vmdk -o subformat=fixed,force_size -O vpc -p Disk2.vmdk Disk2.vhd
</pre>


