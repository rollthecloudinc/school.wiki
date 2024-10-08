## Install Pop-OS

Enter machine BIOS and change boot order making USB Drive first option. Go to security settings in BIOS and disable secure boot if available and enabled. Save settings, shut down machine. Insert thumb drive with Pop-OS OS image/disk and follow instructions to install.

* user: Todd Zmijewski
* username: tzmijewski

Once POP-OS installed click option to shut down machine instead of restart. Once machine shut down take out thumb drive. Once thumb drive out of machine start-up machine and finish set-up process.

NOTE: POP-OS can only be installed on 64bit machines.

## SSH Set-up

For Ansible to connect remotely to machines to install software ssh must be set-up. POP OS does not by default some configured with SSH installed. Therefore, SSH must be installed manually via apt package repo.

install ssh server:
```bash
sudo apt update
sudo apt install openssh-server
```

start ssh:
```bash
sudo systemctl start ssh
```

enable ssh:
```bash
sudo systemctl enable ssh
```