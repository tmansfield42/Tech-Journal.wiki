# Milestone 9 - Blue1.local

# Summary

In this milestone we deployed Active Directory Domain Services to the Blue network using a combination of PowerCLI and Ansible. A new Windows Server 2019 VM was provisioned as the Domain Controller (dc-blue1), assigned a static IP through a new 480-utils function, and then promoted to a DC with a full OU structure via Ansible.

---

# 9.1 Server Linked Clone & Static IP

Used the existing `Final` function in 480-utils to create a linked clone of the Windows Server 2019 base, named it dc-blue1, and dropped it onto the BLUE-LAN. Powered it on with `StartaVM`.

### Set-WindowsIP Function

Added a new function to [480-utils.psm1](https://github.com/tmansfield42/Tech-Journal/blob/main/SEC-480/modules/480-utils/480-utils.psm1) that sets a static IP on a Windows VM using [Invoke-VMScript](https://developer.broadcom.com/powercli/latest/vmware.vimautomation.core/doc/invoke-vmscript). The function lists all available VMs, prompts to pick one, then collects the IP, subnet mask, gateway, DNS server, and interface name.

Guest credentials are handled securely. The password is captured with `Read-Host -AsSecureString` and converted to a plain string only inside the function scope using `System.Net.NetworkCredential`, so nothing is ever stored in the script or driver.

Once everything is collected, the function builds two `netsh` commands and fires them at the guest OS through `Invoke-VMScript -ScriptType Bat`:

`netsh interface ip set address name="Ethernet0" static <ip> <mask> <gateway>`

`netsh interface ip set dns name="Ethernet0" static <dns>`

For dc-blue1, the static config is 10.0.5.5 / 255.255.255.0, gateway 10.0.5.2, DNS pointing at itself (10.0.5.5).

---

# 9.2 ADDS Deployment over Ansible

Created a [windows.yaml](https://github.com/tmansfield42/Tech-Journal/blob/main/SEC-480/ansible/inventories/windows.yaml) inventory with a `servers` child group containing dc-blue1. It specifies the WinRM connection parameters: port 5985, NTLM transport, and certificate validation disabled for the lab environment.

### Playbook Split

The AD deployment is spread across two playbooks. The authentication context changes when a machine is promoted to a DC. Before promotion, Ansible connects as the local Administrator. After promotion, that local account is gone and connections need to use the domain account (BLUE1\Administrator). Splitting at the reboot boundary keeps the inventory and credential handling clean for each stage.

### Part 1: [ad-config.yml](https://github.com/tmansfield42/Tech-Journal/blob/main/SEC-480/ansible/ad-config.yml)

The [ad-config.yml](https://github.com/tmansfield42/Tech-Journal/blob/main/SEC-480/ansible/ad-config.yml) playbook handles everything up to and including the forest creation. It uses `vars_prompt` with `private: yes` to collect both the deployer password and the desired Administrator password at runtime so nothing is hardcoded.

Task order:

- Set the local Administrator password with `win_user`
- Set the hostname to dc-blue1 with `win_hostname`, registered so the following reboot only fires when needed
- Reboot with `win_reboot`
- Install AD DS and create the BLUE1.LOCAL forest using `microsoft.ad.domain`, with the safe mode password pulled from the same prompted variable

### Part 2: [ad-config-part2.yml](https://github.com/tmansfield42/Tech-Journal/blob/main/SEC-480/ansible/ad-config-part2.yml)

After rebooting dc-blue1 so it fully initializes as a Domain Controller, [ad-config-part2.yml](https://github.com/tmansfield42/Tech-Journal/blob/main/SEC-480/ansible/ad-config-part2.yml) finishes the provisioning using domain credentials supplied via `--ask-pass`.

Task order:

- Add a DNS forwarder with `win_shell` calling `Add-DnsServerForwarder`
- Create the OU structure with `win_shell` and `New-ADOrganizationalUnit`: a top-level `BLUE1` OU, with `Accounts`, `Groups`, and `Computers` nested under it, and `Servers` and `Workstations` nested inside `Computers`

---

# Troubleshooting

### win_domain module removed

The lab references `win_domain`, but the current ansible.windows collection (3.0.0+) has removed it in favor of the dedicated [microsoft.ad](https://docs.ansible.com/ansible/latest/collections/microsoft/ad/index.html) collection. Installing it with `ansible-galaxy collection install microsoft.ad` and swapping `win_domain` for `microsoft.ad.domain` resolves it. The parameters are the same.

### WinRM basic auth on dc-blue1

Before the first playbook run, WinRM had to be configured on dc-blue1 to accept the connection. Ran the following in PowerShell:

```
Set-Item WSMan:\localhost\Service\Auth\Basic -Value $true
Set-Item WSMan:\localhost\Service\AllowUnencrypted -Value $true
```

The `winrm` CLI equivalent (`winrm set winrm/config/service/auth @{Basic="true"}`) throws "Invalid use of command line" in PowerShell because the braces get parsed as script blocks. The `Set-Item` form avoids that.

### NTLM transport for domain credentials

Part 2 was failing with `basic: the specified credentials were rejected by the server` when connecting as BLUE1\Administrator, even with correct credentials. Basic auth over WinRM doesn't handle `DOMAIN\user` format cleanly. Switching `ansible_winrm_transport` from `basic` to `ntlm` in windows.yaml fixed it. NTLM handles domain credentials natively and doesn't need any of the server-side basic auth flags enabled.