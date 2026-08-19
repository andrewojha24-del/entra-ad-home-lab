# On-Prem Active Directory to Microsoft Entra ID Hybrid Home Lab

## Overview
This project builds a small on-premises Active Directory environment inside a virtual machine and connects it to this portfolio's existing Microsoft Entra ID tenant using Microsoft Entra Connect. It covers the full path from a blank Windows Server install to a working Domain Controller with Organizational Units, security groups, a test user, and a Group Policy Object, finishing with a live hybrid sync so that on prem AD objects appear in the cloud tenant.

**Status:** Complete. Domain Controller built and promoted, AD structure created, a Group Policy Object applied, and hybrid sync verified end to end with a synced user visible in Entra ID.

## Why this project
Most home lab projects stop at installing Active Directory and creating a few users. This one goes a step further and actually connects that on prem AD to a real Microsoft Entra ID tenant, which is the piece that most closely resembles how a real organisation runs identity today: on prem AD for legacy systems and internal resources, synced to the cloud for Microsoft 365, SSO, and modern app access. This hybrid identity model remains one of the most common setups in enterprise IT, and unlike the rest of this portfolio, which is entirely cloud native Entra ID, this project is the one piece demonstrating on prem and hybrid identity, not just cloud.

## What was built
- A Windows Server 2025 Standard (Desktop Experience) virtual machine, **AD DC001**, running in VirtualBox
- Promoted to a Domain Controller for a new forest, **homelab.local**, with DNS installed alongside AD DS
- A static IP configuration so the Domain Controller has a fixed address on the network
- Active Directory structure: Organizational Units (IT, Sales, HR), a security group in the IT OU and one in the Sales OU, and a test user
- A Group Policy Object linked to the IT OU enforcing a minimum password length
- Microsoft Entra Connect installed and configured with Password Hash Synchronization and Seamless SSO, syncing the IT and Sales OUs to the existing Entra ID tenant used throughout this portfolio
- Verified hybrid sync: the on prem test user appears in the Entra admin center with a matching UPN, confirming the sync pipeline works end to end

## Repo structure
```
entra-ad-home-lab/
├── screenshots/
│   ├── 01-virtualbox-installed.png
│   ├── 02-vm-created.png
│   ├── 03-virtualization-check.png
│   ├── 04-boot-order-check.png
│   ├── 05-storage-check.png
│   ├── 06-display-settings.png
│   ├── 07-windows-setup-screen.png
│   ├── 08-set-admin-password.png
│   ├── 09-rename-computer.png
│   ├── 10-ipconfig-check.png
│   ├── 11-static-ip-setup.png
│   ├── 12-post-restart-verification.png
│   ├── 13-adds-installing.png
│   ├── 14-adds-installed.png
│   ├── 15-domain-name-setup.png
│   ├── 16-dc-options.png
│   ├── 17-dns-warning.png
│   ├── 18-prereq-check.png
│   ├── 19-whoami-verification.png
│   ├── 20-ous-created.png
│   ├── 21-security-group-created.png
│   ├── 22-test-user-created.png
│   ├── 23-gpo-created.png
│   ├── 24-gpo-password-policy.png
│   ├── 25-entra-connect-downloaded.png
│   ├── 26-entra-connect-installer.png
│   ├── 27-entra-connect-signin-method.png
│   ├── 28-entra-connect-ad-directory-before.png
│   ├── 29-entra-connect-ad-directory-added.png
│   ├── 30-domain-ou-filtering.png
│   ├── 31-uniquely-identifying-users.png
│   ├── 32-optional-features.png
│   ├── 33-single-sign-on.png
│   ├── 34-ready-to-configure.png
│   ├── 35-entra-connect-configuration-complete.png
│   └── 36-synced-user-in-entra.png
├── docs/
└── README.md
```

## Setup (to reproduce)
1. Install VirtualBox and download the Windows Server 2025 evaluation ISO from Microsoft's evaluation center
2. Create a VM (AD DC001) with 4096 MB RAM, 2 CPUs, and an 80GB dynamically allocated virtual disk
3. Attach the ISO and install Windows Server 2025 Standard Evaluation with Desktop Experience
4. Set the Graphics Controller to VMSVGA (see Troubleshooting notes below, this matters)
5. Switch the VM's network adapter from NAT to Bridged Adapter so it gets a real address on the local network
6. Rename the computer to AD DC001 and assign a static IP
7. Install the AD DS role through Server Manager
8. Promote the server to a Domain Controller for a new forest, homelab.local
9. Create Organizational Units, security groups, and a test user in Active Directory Users and Computers
10. Create and link a Group Policy Object enforcing a minimum password length
11. Download Microsoft Entra Connect from the Entra admin center and run the Custom install: Password Hash Synchronization, connect to the Entra ID tenant, connect the on prem forest with a dedicated sync account, scope the sync to the relevant OUs, and complete configuration
12. Verify the sync in the Entra admin center by checking that the test user appears with the correct UPN

## Troubleshooting notes (real issues hit during the build)
- **Black screen on first boot.** After attaching the ISO and starting the VM, the window stayed completely black with no text at all. Ruled out, one at a time: virtualization disabled on the host (it was enabled), incorrect boot order (Optical was already ahead of Hard Disk), and the ISO not being attached (it was attached correctly). The actual cause was the Graphics Controller setting, VBoxSVGA, which had a rendering issue with the Windows Server 2025 installer. Switching it to VMSVGA in VM Settings, Display tab, fixed it immediately.
- **Renamed the wrong field.** When renaming the computer, the new name was first typed into the Computer Description field instead of using the Change button next to Full Computer Name. Description fields are just labels, they do not change the actual computer name. Used the Change button to set the real name instead.
- **NAT networking was not suitable.** The VM's default NAT network mode isolates it behind VirtualBox's internal router, which is a problem for a Domain Controller that needs to be reachable on the network and needs full internet access for the later Entra Connect sync. Switched to Bridged Adapter so the VM gets its own address directly on the home network.
- **VM clock could not sync and blocked sign-in.** Multi factor authentication codes were not arriving when signing in to the Entra admin center from inside the VM, despite arriving fine from a normal browser. This traced back to the VM's system clock being wrong, which breaks time sensitive authentication tokens. Attempting to fix it automatically failed, `w32tm /resync /force` returned "no time data was available," pointing to NTP traffic being blocked at the network level. The Settings app's manual time entry was also greyed out, which turned out to be expected behavior on a Domain Controller, since DCs are meant to be authoritative time sources and Windows restricts casual manual changes there. The fix was to set the date and time directly through an elevated Command Prompt (`net stop w32time`, `date`, `time`, `net start w32time`), which resolved both the clock and the sign in issue.
- **Outdated Entra Connect download link.** Microsoft's Download Center previously hosted the Entra Connect installer directly, but that link no longer works. Entra Connect is now only distributed through the Entra admin center itself, under Identity Governance, Entra Connect, Get Started, Manage, Download Connect Sync Agent.
- **Account sign-in confusion during Entra Connect setup.** Signing into the Entra admin center from inside the Entra Connect wizard using a personal Microsoft account email produced an external or guest style identity error. The fix was to look up the account's actual User Principal Name in the Entra admin center under Identity, Users, All users, and sign in with that exact UPN instead of the personal email address.
- **VM froze during directory setup.** The VM became unresponsive while adding the on prem forest as a directory inside the Entra Connect wizard. A restart and re running the Entra Connect installer from the beginning resolved it with no lasting damage, confirming the wizard is safe to repeat from scratch if it hangs.

## Key takeaway
The technical steps to stand up a Domain Controller are well documented and mostly straightforward, but the real learning came from the failures: a graphics driver mismatch causing a misleading black screen with no obvious cause, a Domain Controller's time authority behavior blocking what looked like a normal Settings change, and an outdated vendor download link that no longer matched current documentation. Diagnosing each of these required ruling things out methodically rather than guessing, which is the same discipline this kind of troubleshooting demands in a real environment, and it is also the one project in this portfolio that required working across two systems, on prem Windows Server and cloud Entra ID, at the same time.

## Possible extensions (not yet built)
- Add a second Domain Controller for redundancy and test AD replication
- Enable the Active Directory Recycle Bin, which Entra Connect flagged as disabled but recommended
- Configure Seamless SSO through Group Policy for a smoother sign in experience, as suggested at the end of the Entra Connect setup
- Add more OUs and a more realistic group and permissions structure
- Explore Conditional Access policies in Entra ID against the newly synced hybrid users
