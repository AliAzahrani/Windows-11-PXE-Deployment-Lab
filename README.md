[README.md](https://github.com/user-attachments/files/36978862/README.md)
# Windows-11-PXE-Deployment-Lab
Windows 11 Pro network deployment lab using WDS, PXE, Sysprep and DISM on Windows Server 2022 in VirtualBox.
# Windows-11-PXE-Deployment-Lab

## Objective

This lab demonstrates network deployment of Windows 11 Pro over PXE using Windows Deployment Services (WDS) in a virtualized environment. It covers preparing a reference image, capturing it and deploying it to a new UEFI client.

### Skills Learned

- Windows Deployment: configuring WDS and PXE boot for UEFI clients.
- Image Management: preparing, capturing and importing WIM images.
- Network Services: configuring DHCP scopes, exclusions and bindings.
- Troubleshooting: diagnosing DHCP, image capture, image metadata and storage problems.

### Tools Used

- Windows Server 2022 (WDS Standalone and DHCP)
- Windows 11 Pro
- Oracle VirtualBox
- Sysprep, DISM and wimlib

## Steps

### Ref 1: Network Topology

![Network Topology](images/ref01.png)

Description: The server, the reference VM and the new UEFI client on the NAT Network.

### Ref 2: VirtualBox NAT Network

![VirtualBox NAT Network](images/ref02.png)

Description: Creating the WDS-LAB network (192.168.10.0/24) with VirtualBox DHCP disabled, so only the Windows Server hands out addresses.

### Ref 3: Server Static IP

![Server Static IP](images/ref03.png)

Description: Assigning the static address 192.168.10.10 to the server.

### Ref 4: DHCP and WDS Server Roles

![DHCP and WDS Server Roles](images/ref04.png)

Description: Installing the DHCP Server and Windows Deployment Services roles.

### Ref 5: DHCP New Scope

![DHCP New Scope](images/ref05.png)

Description: Creating the DHCP scope that leases addresses to PXE clients.

### Ref 6: Configuring WDS

![Configuring WDS](images/ref06.png)

Description: Setting the PXE server to respond to all client computers, known and unknown.

### Ref 7: Audit Mode and Answer File

![Audit Mode and Answer File](images/ref07.png)

Description: An unattend.xml answer file with CopyProfile, for use with Sysprep on the reference machine.

### Ref 8: Running Sysprep

![Running Sysprep](images/ref08.png)

Description: Running Sysprep with the unattend file, then shutting down the machine.

### Ref 9: Capturing the Image with DISM

![Capturing the Image with DISM](images/ref09.png)

Description: Identifying the Windows volume with diskpart, then capturing it with maximum compression and integrity checks.

### Ref 10: Adding the Boot Image

![Adding the Boot Image](images/ref10.png)

Description: Adding boot.wim from Windows 10 media. This is a lab workaround and is not officially supported for deploying Windows 11.

### Ref 11: Adding the Install Image

![Adding the Install Image](images/ref11.png)

Description: Importing the captured w11ref.wim into WDS.

### Ref 12: PXE Boot over IPv4

![PXE Boot over IPv4](images/ref12.png)

Description: Selecting UEFI PXEv4 in the client's Boot Manager.

### Ref 13: Selecting the Image

![Selecting the Image](images/ref13.png)

Description: Choosing the captured Windows 11 Pro reference image.

### Ref 14: Installing Windows through PXE

![Installing Windows through PXE](images/ref14.png)

Description: Windows 11 Pro installing on the client over the network.

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| DHCP gave no addresses | Exclusion range covered the whole scope, and the binding was disabled | Corrected the exclusion range and enabled the binding |
| Deprecation warning with `boot.wim` | WDS boot images from Windows 11 media are deprecated for deployment | Used `boot.wim` from Windows 10 |
| Corrupted WIM file | VirtualBox crashed | Captured the image again |
| WDS rejected the image | Image metadata showed as `undefined` | Fixed the metadata with `wimlib` |
| Server saw an old version of the disk | VirtualBox snapshots | Checked which disk state was attached before continuing |

## Conclusion

This lab covers the full image deployment cycle, from a reference machine to a new client installed over the network.

### Key Takeaways

- Check DHCP exclusions and bindings before troubleshooting PXE.
- Verify drive letters in Windows PE before capturing.
- Snapshots can change which version of a disk a VM sees.
- Plan disk space for both the captured WIM and the WDS image store.
