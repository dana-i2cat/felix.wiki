OVERVIEW OF KVM-CRM
===================

FELIX KVM-based Compute Resource Manager (KVM-CRM) is a KVM-based virtual
machine (VM) management software for testbed management. It based on OFELIA
Control Framework (OCF).
It controls experimentation life-cycle; reservation,
instantiation, configuration, monitoring and uninistantiation.

KVM-CRM replaces some of components of XEN-based OCF to use KVM.
So the KVM-CRM package provides only a VT manager for KVM (KVM-VT)
and KVM-based OXAD (KVM-OXAD). KVM-VT is a master server of KVM-CRM
and KVM-OXAD is a KVM agent for virtualization purposes.

INSTALLING KVM-CRM
==================

# 1. Requirements


* KVM-VT (VT manager for KVM)
  * One (or more) GNU/Linux Debian-based distros
  * Developed and ensured to work under Debian 7.0 (Wheezy) using
    the following packages:
    * Python 2.7
    * Django 1.4.19 (automatically installed)
    * MySQL server (automatically installed)
* KVM-OXAD (KVM agent for virtualization purposes)
  * Ubuntu 14.04 or later
  * Developed and ensured to work under Ubuntu 14.04 (or later) using
    the following packages:
    * libvirt-bin
    * qemu-kvm
    * Python 2.7
    * Django 1.4.19
    * MySQL server

