# Documentation Steps & What I Learned
Here I will be listing my steps and thought process while building this AD Server.

### 💫 Installing Windows Server on Virtual Machine
* Downloaded Windows Server ISO - Windows Server 2025
* Installed VMware Workstation Pro --> Later switched to Oracle VirtualBox and Created VM there.
* Created a new VM

### 💫 Initial Setup and Installing AD DS
* I attempted to us VMware Workstation but found it runs very slowly on my HP laptop, so I decided to try using Oracle VirtualBox instead.
* Got stuck in an installation boot loop and after searching online I learned it's because the windows server ISO file is still attached to my Virtual machine. So to fix this, I just had to remove the installation media (ISO).
* Re-did installation steps. Found it is still slow. So I researched google and it said I could try raising it to 2 vCPU / 4GB, then install guest additions and maybe it will run smoother.
* Restart time took longer than expected, google said to plug in laptop charger and turn on battery saving mode, so I did that.
* Had to turn off memory integrity since the green turtle icon was blocking it.
