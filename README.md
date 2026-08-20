# Macbook-Unsupported-Windows
This repositiory will be mainly for people wanting to run windows on a unsupported mac. Mainly the MacBookPro 7,1 (AKA 13" mid 2010)

This is not so much a beter version of guide by Bricker-9080, of witch this is fork, as much as it is my guide over it . Since in the original guide looks like it was passed through google translate. Now it's just my lacking knowlege of english ;). Also original guide heavely depends youtube vidio that no longer exists. I filled in the missing info with the way i installed Windows 10 on my Mac.




Installation of Windows CSM/MBR to avoid black screen after drivers install




Basically with this method we will be using a Windows PE environment to allow us to use WinNTSetup to use a install.esd or .win file. To install windows as MBR while booted into EFI mode. For some reason macs only see EFI/UEFI while booted into usb unlike older pcs, that can do both.

What you need to do is boot into a Windows PE environment with WinNTSetup on it.
If you need one, i reccomend searhing the web for it, since i have a good version but it's in russian, if that is not a problem for you here is a Magnet Link:
<code>magnet:?xt=urn:btih:d9271d73e076699264e0db12ad41dae2d15764ca&dn=Windows%2010%20PE%2019045.6456%20Compact%20%5B02.07.2026%5D.iso&xl=830654464&tr=http%3A%2F%2Fbt4.t-ru.org%2Fann%3Fmagnet</code>

​

**Instructions**​

**Step One**

Flash/write the Windows PE iso using Rufus or other tool as UEFI/GPT. Recommend using a flash drive because you will need to wipe it.

**Step Two**

Once done download or use Microsoft Iso of choice Windows 8,1, 10, 7 which ever you want.

**Step Three**

Next open iso, you need to use an another pc for this. It might be possible to do this on Mac OS but i don't know about that. Mount the iso using explorer, and go to the sources folder, once there look for install.esd or install.wim and copy over to the USB.

**Step Four**

Next you need to wait for it to copy, then boot into iso on Mac

**Step Five**

First, create partitions for windows, Open up CMD in your Windows PE.

put in:

<pre><code>diskpart
list disk</code></pre>
Return shuld be something like:

<pre><code>Disk0      300 GB
Disk1      32  GB</code></pre>

Select drive on wich you want your windows

With
<pre><code>
Select disc 0
</code></pre>

(0 is just a number it may vairy )

**Step Six**

Next commands are:
<pre><code>
Clean
convert mbr
</code></pre>
This will coonvert yor drive into MBR, it will wipe all files on it, beware of that

**Step Seven**

next up:

<pre><code>*list partition* </code></pre>

return shuld be:
<pre><code>*There are no partitions on this disk*</code></pre>

and create Boot partition with:
<pre><code>*create partition primary size=300*
*format fs=ntfs quick  assign letter=F label="BOOT" active*</code></pre>

And main parititom 
<pre><code>*create partition primary*
*format fs=ntfs quick  assign letter=C*
</code></pre>

**The worst part is over now**

**Step Eight**

Launch the WinNTSetup, in the "Path to Windows installation files" select your install.esd or install.wim file

Boot partition is the 300MB BOOT partition

And the Windows partition is the main one with a C

Select wich version of windows 10 you want, fill the other selection fields as you deem fit and press Install

**Step Nine**

In the popup window select BCD: BIOS 

You can click shutdown after install, it wont fuck up anything 

And press OK

**Step Ten**
Once that done you can power on the Mac and hold the alt/option key and select windows this should take about 30 seconds to load windows start up if your using a MacBook Pro 7,1 use nvidia 321 drivers others seems to have issues. Also use bootcamp 4.0.4033 this version should work just fine for Nvidia 320m and 9400m models of macs. After installing bootcamp drivers you should update Nvidia drivers to 321 if using a 320 Nvidia gpu. Hope you enjoyed this guide and windows. Let me know if I forgot anything or you have questions.


**I reccomend yousing good tool called brigadir that will install Boot Camp packeges on it's own, just connect your mac to internet via LAN for good speed https://github.com/timsutton/brigadier**

**If you have a black screen after installin drivers, try swichin automatic brightnes adjusment off in display settings**

**Useful drivers links**

NVIDIA 321 drivers
https://www.nvidia.com/download/driverResults.aspx/71706/en-us

BOOTCAMP DRIVERS 4.0.433 (Setup shuld be started with Windows 7 cmompatability enabled)
https://drive.google.com/file/d/1hkVkGNo4q-viL-7FZu_ptLuBHHKP4EE1/view

There is also unofficial Bettercamp on the GitHub: https://github.com/vinaypundith/bettercamp  Heare you can find better drivers. Especialy MacHALDriver.sys that is known to cause BSOD with the WDF_VIOLATION code



We see a boot and windows running completely fine with little to no issues. Despite apple saying this machine is unsupported for windows 10 bootcamp

**Links for help or questions left by the original creator
**

https://linktr.ee/Howeitworks

**DO NOT WORK**

https://www.howeitworks.com/direction

https://discord.gg/tCHPXVKZ
