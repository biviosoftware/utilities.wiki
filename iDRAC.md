### Dell Remote Access Controller with Lifecycle Controller (iDRAC/DRAC)

This document discusses configuring a m620 iDRAC 7 controller. There
may be differences with various versions of firmware. We are using
version 2.15.10.10 m620 iDRAC Lifecycle Controller firmware
and 5.11.200.201510140002 m1000e Chassis Management Controller (CMC).

#### Intent

The goal of this document is to help us understand how we are
configuring our m1000e and m620 boxes with an emphasis on
the iDRAC. Hopefully, you'll find it useful, too. YMMV.

There are many issues with the Dell tools, which are documented
here. It's not clear why there are so many problems. The
Dell documentation is voluminous and unclear at the same time.
Here's
[a typical post](http://lists.us.dell.com/pipermail/linux-poweredge/2013-December/048699.html)
(of a Dell employee) who ran into
lots of problems, too. Hopefully, the following will save you
time.

Also, be prepared for "not founds" when you click on links
on the Dell site. Download the PDF instead of trying to browse
the docs. The manuals we use are located in
[the manuals folder](manuals).

#### Basic Config

The m620 is a blade in a m1000e enclosure. The Chassis Management
Controller (CMC) firmware (version 5.11) has a feature for setting up
the network ports of inserted blades. See the discussion here.

For this document, we'll assume our iDRAC is at 192.168.1.233 on
a secure network, which is tunneled to your desktop via port
2033.

Also, we'll assume the root password for the iDRAC is stored in
`somefile`. The racadm program (below) would otherwise require you
supply the password on the command line, which means it will
show up in your shell history. Not a good thing.

### idracadm7 (racadm)

`racadm` is a program and a protocol and a command. This makes it a
bit confusing. You'll see references to the program a lot, but you
don't need the program to get started. You can just execute it via
ssh to the iDRAC. For example,

```text
$ ssh root@192.168.1.233
root@192.168.233's password:
/admin1-> racadm
racadm>>getsysinfo

racadm getsysinfo

RAC Information:
RAC Date/Time           = Wed Dec 30 23:01:52 2015

Firmware Version        = 2.15.10.10
Firmware Build          = 08
Last Firmware Update    = 12/08/2015 12:11:51
Hardware Version        = 0.01
MAC Address             = F8:DB:88:74:7C:8D
[...snip...]
```

The first thing you should change the default password from
`calvin` to whater you like, e.g.

```text
racadm>>config -g cfgUserAdmin -o cfgUserAdminPassword -i 2 SOMEPASS
```

We do this in an ssh session to avoid the new password showing up
in the command (bash) history on your Linux system when
you are using racadm from the command line.

#### Dell System Update (install racadm program)

To install `racadm` on your Linux box, you can get it from
the (Dell System Update
repo)[http://linux.dell.com/repo/hardware/dsu], which has a nice
curl installer.

If you are running on CentOS 6.x, you'll need to first install a
backwards compatible version of openssl:

```bash
# yum install -y openssl098e.x86_64
```

The curl installer puts all the files in `/opt/dell` so it's safe
to do this:

```bash
# curl -L -s -S http://linux.dell.com/repo/hardware/latest/bootstrap.cgi | bash
```

The idrac7 commands are
[not installed with this command](http://en.community.dell.com/techcenter/systems-management/f/4469/t/19488346)
so you'll need to:

```bash
# yum install srvadmin-idrac7 srvadmin-idracadm7
```

You'll want the path set for your session:

```bash
$ export PATH="/opt/dell/srvadmin/bin:$PATH"
```

There are actually a number of racadm commands. You probably want
to use `idracadm7`, since it is compatible with the m620 with the
2.15 firmware.

One handy feature of the ssh racadm is that you get autocomplete with
tab. It's also faster, because it doesn't have to handshake with each
call. `idracadm7` is needed for scripting, of course, so you
can experiment with the interactive version until you get the
hang of what you want to do.



#### Serial over LAN (SOL) Console

One of the things you want to be able to do is connect to the
console port of the computer so you can configure the BIOS and
such.

Serial over LAN is a standard protocol in the
[Intelligent Platform Management Interface (IPMI)](https://en.wikipedia.org/wiki/Intelligent_Platform_Management_Interface),
which is a set of protocols for communicating out-of-band with the
computer system via the Baseboard Management Controller (BMC),
aka. Dell's iDRAC. One of the protocols is Serial over LAN (SOL)
console.

You can connect to the SOL console in a number of ways. The most
popular (and the one Dell recommends) is
[ipmitool](http://sourceforge.net/projects/ipmitool/). This is
available as an rpm for CentOS.

Unfortunately, `ipmitool` is a bit lame. Here's an example output:

```
$ ipmitool -v -I lanplus -H 192.168.1.233 -U root sol activate
Password:
Running Get PICMG Properties my_addr 0x20, transit 0, target 0x20
Error Response 0xc1 from Get PICMG Properities
No PICMG Extenstion discovered
[SOL Session operational.  Use ~? for help]
```

That's it. You don't get any more information, because nothing is
happening. You don't know if the machine is booted, hung in the
boot, or whatever. SOL doesn't have the ability to retrieve history.
It's still useful to have, especially when you aren't in a position
to use a GUI so let's configure it.

#### Configuring ipmitool (and SOL console)

You can't just use ipmitool, however. You first have to configure
the iDRAC to allow it. There are some gotchas.


First you have to configure IPMI over the LAN using racadam.
[Others hand edit the BIOS](http://www.openfusion.net/linux/ipmi_on_centos),
but we're trying to be fully automated here.

Here's the command to turn on Dell's `IPMILan` feature;

```text
$ idracadm7 -r 192.168.1.233 -u root -p "$(cat somefile)" set iDRAC.IPMILan.Enable 1
Password:
Security Alert: Certificate is invalid - self signed certificate
Continuing execution. Use -S option for racadm to stop execution on
certificate-related errors.
[Key=iDRAC.Embedded.1#IPMILan.1]
Object value modified successfully
```

Unlike many other BIOS configuration options, this takes effect
immediately. See
[RACADM Command Line Reference Guide iDRAC7 (p278)](manuals/dell-drac7-command-line.pdf)
for a complete description of this command.

Note that the certificate built into the iDRAC is invalid, because it is
self-signed. For the rest of this doc, that message will not be shown.
It's output on every racadm call from Linux, unfortunately.  Also,
the `-S` flag doesn't work in the version we're using. It simply
prints:

```text
$ idracadm7 -S -r 192.168.1.233 -u root -p "$(cat somefile)" get iDRAC.IPMILan
Security Alert: Certificate is invalid - self signed certificate
Racadm not continuing execution of the command.
ERROR: Unable to connect to RAC at specified IP address.

In fact, the whole thing is rather annoying so let's make a little
shell function to help us out:
```

In order to make things easier, we created a convenient shell function
that hides the above message as well as supplying the IP, user, and
password:


```bash
ra() {
    idracadm7 -r 192.168.1.233 -u root -p "$(cat somefile)" "$@" \
        | egrep -v '^(Security Alert: Certificate|Continuing execution. Use -S)'
}
```

#### SerialCommSettings

Before you can use the SOL console, you have to set the
SerialCommSettings. Let's get them first:

```text
$ ra get BIOS.SerialCommSettings
[Key=BIOS.Setup.1-1#SerialCommSettings]
ConTermType=Vt100Vt220
FailSafeBaud=115200
RedirAfterBoot=Enabled
SerialComm=Off
SerialPortAddress=Com1
```

This might be how your SerialCommSettings are set by default. Just to
be sure, these are all the racadm commands to set this up:

```bash
$ ra set BIOS.SerialCommSettings.ConTermType Vt100Vt220
$ ra set BIOS.SerialCommSettings.RedirAfterBoot Enabled
$ ra set BIOS.SerialCommSettings.SerialPortAddress Com1
$ ra set BIOS.SerialCommSettings.SerialComm OnConRedir
$ ra set BIOS.SerialCommSettings.FailSafeBaud 115200
```

The gotcha here is that you have to
[commit the changes](http://jonamiki.com/2014/10/18/racadm-change-bios-settings-create-commit-job-reboot-and-apply)
and reboot the computer to get the BIOS changes to stick.


### Jobs

The iDRAC uses a concept of "jobs" to do certain activities. For
our particular situation (BIOS settings above), we have to run this
job:

```text
$ ra jobqueue create BIOS.Setup.1-1 -r pwrcycle -s TIME_NOW -e TIME_NA
RAC1024: Successfully scheduled a job.
Verify the job status using "racadm jobqueue view -i JID_xxxxx"
command.
Commit JID = JID_515145731719
Reboot JID = RID_515145732427
```

This will only work if the computer is set to boot cleanly. The output
of `jobqueue view` should look something like:

```text
$ ra jobqueue view
[Job ID=JID_515145731719]
Job Name=Configure: BIOS.Setup.1-1
Status=Running
Start Time=[Now]
Expiration Time=[Not Applicable]
Message=[PR20: Job in progress]
Percent Complete=[34]
----------------------------------------------------------
[Job ID=RID_515145732427]
Job Name=Reboot: Power cycle
Status=Reboot Completed
Start Time=[Now]
Expiration Time=[Not Applicable]
Message=[RED030: Reboot is complete.]
Percent Complete=[NA]
----------------------------------------------------------
```

If the RAID config is not cleared properly, the boot will stop at:

```text
PowerEdge Expandable RAID Controller BIOS
Copyright(c) 2011 LSI Corporation
Press <Ctrl><R> to Run Configuration Utility
HA -0 (Bus 2 Dev 0) PERC H310 Mini
FW package: 20.11.0-0002


All of the disks from your previous configuration are gone.  If this is
an unexpected message, then please power off your system and check your cables
to ensure all disks are present.
Press any key to continue, or 'C' to load the configuration utility.
```

There doesn't seem to be a way around clicking space, because the
lifecycle controller job execution only happens after the RAID
controller boots. This happens for refurbished computers, but
not new ones.

You will have to [reset the RAID controller](#configure-disks)
before continuing.

Note that when the boot is stuck you won't see any errors
in the output of `jobqueue view`. You'll just see that the
reboot is complete and the task is scheduled:

```text
$ ra jobqueue view
-------------------------JOB\ QUEUE------------------------
[Job ID=JID_515145731719]
Job Name=Configure: BIOS.Setup.1-1
Status=Scheduled
Start Time=[Now]
Expiration Time=[Not Applicable]
Message=[JCP001: Task successfully scheduled.]
Percent Complete=[0]
----------------------------------------------------------
[Job ID=RID_515145732427]
Job Name=Reboot: Power cycle
Status=Reboot Completed
Start Time=[Now]
Expiration Time=[Not Applicable]
Message=[RED030: Reboot is complete.]
Percent Complete=[NA]
----------------------------------------------------------
```

#### Clearing the Job Queue

This

If you get into this state, you will have to
[clear the jobqueue](http://blog.igics.com/2014/08/how-to-clear-all-jobs-on-dell-lifecycle.html)
with:

```bash
$ ra jobqueue delete --all
$ sleep 120
$ ra racreset
```

$ ra jobqueue delete -i JID_CLEARALL_FORCE


We don't have a console to see this problem, because the serial
console hasn't been setup. However, you can use the Java console,
which works pretty well.

### Java Console

If you have an iDRAC Enterprise license, you can use VNC to connect
to your iDRAC. We don't so we have to use the built-in VNC console
written in Java that's built into the iDRAC. It doesn't work out of
the box unless you are on the same net as you iDRAC, unfortunately,
which isn't the case.

We don't want our iDRAC directly connected to the Internet. We
also don't want to hang out in a data center -- rather noisy
especially when the m1000e boots. This means we have to
tunnel our console ports via ssh. Unfortunately, the
Java console is not aware that we are doing that, and it doesn't
work by simply clicking on `Launch Virtual Console` in the iDRAC web
GUI.

We wrote a simple wrapper called
[idrac-java-console](https://github.com/biviosoftware/utilities/blob/master/bin/idrac-java-console),
which does the work of fixing up the JLNP file
created by the iDRAC. It's a bit of a hack, but works with
our verison (2.15.10.10) of the iDRAC firmware. If there's enough
interest, we'll generalize it. The
[Python docstring](https://github.com/biviosoftware/utilities/blob/master/bin/idrac-java-console#L3)
tells you how to use the program.

Once setup, you'll be able to see the console. This is useful
if you haven't installed one of these puppies before. (Would
you be reading this if you were an expert at configuring Dell blades?)

### Configure Disks

You can configure the disks with racadm. In our case, we have one
disk so it is easy.

```
$ ra storage resetconfig:RAID.Integrated.1-1
$ ra jobqueue create RAID.Integrated.1-1 -r pwrcycle -s TIME_NOW -e TIME_NA

http://thornelabs.net/2014/09/03/reconfigure-a-dell-raid-perc-controller-through-the-dell-idrac-using-racadm.html

This didn't work to fix the reset problem


$ ra get storage.physicaldisk
Storage.physicaldisk.1 [Key=Disk.Bay.0:Enclosure.Internal.0-1:RAID.Integrated.1-1#PhysicalDisk]
$ ra storage converttoraid:Disk.Bay.0:Enclosure.Internal.0-1:RAID.Integrated.1-1
$ ra storage createvd:RAID.Integrated.1-1 -rl r0 -wp wt -rp nra -pdkey:Disk.Bay.0:Enclosure.Internal.0-1:RAID.Integrated.1-1
```

write through no read ahead



https://localhost:2004/start.html

doesn't work remotely with idracadm7 but does work via ssh

racadm raid get vdisks

cant seem to configure disks when in unconfig state. The boot hangs
asking to configure the disks. Strange.
