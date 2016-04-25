# Windows Server OS install

## Background

In broadening our platforms supported, enabling RackHD to provision and install Windows Server infrastructure OS is a nessecary step for supporting the Hyper-V hypervisor. Legacy workflows and tasks are in the RackHD repositories, but nothing has been maintained or fully built out and validated for quite a while. This proposal would add Windows Server to the list of OS that we can install as a part of a larger Infra M&O platform.

ref:
- https://technet.microsoft.com/en-us/magazine/2008.07.desktopfiles.aspx

## Goals

- Create an WindowsServer OS.Install workflow
  - develop post-install processes to set a static network configuration akin to what's provided in Linux
  - enable setting a default administrator password
  - enable a remote repository location for the Windows OS installation material
  - support installing Windows Server 2012 as a first WinOS version supported
- Develop and document how to assemble a WinPE microkernel
  - include documentation in RackHD user's guide on how to recreate
  - for internal build tools, include scripts that can build the WinPE microkernel from MS source files
- Documentation
  - add user's guide documentation on how to configure a remote Windows OS installation media repository
  - add user's guide documentation/example on how to invoke a Windows install
