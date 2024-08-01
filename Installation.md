# Use case

I wanted to have central identity management system in my homelab that I could use for various things, including LDAP/S for other services that rely on this for authenticating users. While there are many much slimmer applications available that can provide LDAP services, I wanted one that was easy to manage through a web gui once set up and I wanted it to be independent of my docker host. 

# Requirements

* Stable platform independent of docker
* Fully fledged LDAP/S platform that is easy to manage
* GUI that can support SSL with Let's Encrypt certificates that can be auto renewed
* System that will integrate with my existing DNS Resolver service to resolve other services on my homelab AND
* Have its own fully fledged DNS service so that entries needed to support IPA are automatically added and maintained

# Prerequisites

I chose to use Rocky Linux because it seems to be very close to RHEL which I think is important given the product is complex and updates, patches and fixes are most likely to be released to EPEL repositories quicker than you might find with other distros.

This install is based on Rocky Linux 9.4, with Base environment of 'Server' selected during the install process with NO additional software selected.

# Hardware
I am using a VM for this install although its probably better to have an IPA server running on its own dedicated hardware.
CPUs: 4
RAM: 4GB
HDD: 50GB


![Screenshot 2024-08-02 at 1 03 21 AM](https://github.com/user-attachments/assets/7e6ec9af-efdf-4b28-aa45-6161a77e13f9)

