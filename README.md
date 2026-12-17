# Centralized Remote Access Gateway with Apache Guacamole

University mini-project, **Sujet 2**: *Déploiement d'une passerelle d'accès distant centralisée aux environnements Cloud avec Apache Guacamole.*

**Team:** Eya Sghaier, Mohammed Yassin Rekik, Loujein Mbarek, Wiem Rhouma

## 1\. Overview

Users open a Linux terminal on remote servers from a web browser, with no SSH client to install. Apache Guacamole is the single entry point: it authenticates users, decides which servers each one may open, and records every connection.

The remote environments are represented by two independent Ubuntu Server virtual machines.

|User|VM A|VM B|
|-|-|-|
|Administrator (`gwadmin`)|Allowed|Allowed|
|User A (`usera`)|Allowed|**Denied**|
|User B (`userb`)|**Denied**|Allowed|

## 2\. Architecture

```mermaid
flowchart TB
  subgraph HOST\["Windows 11 host"]
    B\["Browser"]
    subgraph DOCKER\["Docker Desktop: guac-net 172.30.0.0/24"]
      G\["Guacamole :8080"]
      D\["guacd :4822"]
      P\[("PostgreSQL :5432")]
    end
    subgraph VBOX\["VirtualBox host-only: 192.168.56.0/24"]
      A\["Ubuntu VM A<br/>192.168.56.21"]
      C\["Ubuntu VM B<br/>192.168.56.22"]
    end
  end
  B -->|"HTTP / WebSocket, 127.0.0.1:8080"| G
  G -->|"SQL: users, permissions"| P
  G -->|"Guacamole protocol"| D
  D -->|"SSH :22"| A
  D -->|"SSH :22"| C
```

|Component|Role|
|-|-|
|Guacamole 1.6.0|Web application: login, permission checks, administration|
|guacd 1.6.0|Proxy: opens the SSH sessions and translates them for the browser|
|PostgreSQL 16|Stores users, password hashes, connections, permissions and history|
|Docker Compose|Deploys the three services, their network and the database volume|
|VirtualBox|Runs the two Ubuntu Server 24.04 LTS target servers|

### What happens when a user connects

1. The browser sends the username and password to Guacamole.
2. **Authentication:** Guacamole checks the password against the hash stored in PostgreSQL.
3. **Authorization:** Guacamole loads only the connections the user has the `READ` permission on.
4. The user opens a connection, and Guacamole checks the permission again on the server side.
5. Guacamole gives guacd the server address and SSH credentials.
6. guacd opens the SSH session, and the terminal is displayed in the browser.

The user never needs to know the server's SSH password.

### Network

Each VM has two network adapters:

* **NAT**, for Internet access (system updates).
* **Host-only**, with a fixed address, used for SSH.

The host-only network was preferred to a bridged one because its addresses do not change with the Wi-Fi network and the VMs are not exposed to the local network.

|Port|Use|Reachable from|
|-|-|-|
|8080|Guacamole web interface|The host only (`127.0.0.1`)|
|4822|guacd|Docker network only|
|5432|PostgreSQL|Docker network only|
|22|SSH on the VMs|`192.168.56.1` only (firewall rule)|

## 3\. Repository content

```text
.
├── docker-compose.yml     # The three services, network and volume
├── .env.example           # Variables to define, with no real secret
├── .gitattributes         # Keeps Linux line endings
├── .gitignore             # Excludes .env, keys and database dumps
├── initdb/initdb.sql      # Guacamole database schema
└── README.md
```

## 4\. Installation

### Requirements

* Windows with Docker Desktop (WSL 2), VirtualBox 7 and Git
* About 6 GB of available RAM and 20 GB of disk space
* A VirtualBox host-only network on `192.168.56.1/24`

### 4.1 Create VM A

Create an Ubuntu Server 24.04 VM with 2 vCPU, 2 GB of RAM and a 15 GB disk.

* Adapter 1: **NAT**
* Adapter 2: **Host-only Adapter**, on the `192.168.56.0/24` network

In the VM, as an administrator:

```bash
sudo apt update
sudo apt install -y openssh-server
sudo netplan set --origin-hint 60-hostonly ethernets.enp0s8.dhcp4=false
sudo netplan set --origin-hint 60-hostonly "ethernets.enp0s8.addresses=\[192.168.56.21/24]"
sudo netplan apply
sudo hostnamectl set-hostname vm-a
sudo adduser guacssh
```

Also replace the old name with `vm-a` in `/etc/hosts`.

`guacssh` is the account used by Guacamole. It deliberately has no `sudo` rights.

### 4.2 Create VM B

Shut down VM A, then clone it from PowerShell:

```powershell
$vbox = "C:\\Program Files\\Oracle\\VirtualBox\\VBoxManage.exe"
\& $vbox clonevm "guac-vm-a" --name "guac-vm-b" --mode machine --register
\& $vbox startvm "guac-vm-b"
```

While VM A is still off, give the clone its own address, name, machine ID and SSH keys:

```bash
sudo sed -i 's/192.168.56.21/192.168.56.22/' /etc/netplan/60-hostonly.yaml
sudo sed -i 's/vm-a/vm-b/g' /etc/hosts
sudo hostnamectl set-hostname vm-b
uuidgen | tr -d '-' | sudo tee /etc/machine-id
sudo ln -sf /etc/machine-id /var/lib/dbus/machine-id
sudo rm /etc/ssh/ssh\_host\_\*
sudo ssh-keygen -A
sudo reboot
```

### 4.3 Enable the firewall on both VMs

```bash
sudo ufw allow from 192.168.56.1 to any port 22 proto tcp
sudo ufw enable
```

Connections opened by guacd reach the VMs from the host address, `192.168.56.1`. This rule therefore accepts the gateway but stops a user on one VM from connecting directly to the other.

### 4.4 Start Guacamole

```powershell
git clone https://github.com/Wiem-rhouma/guacamole-gateway.git
cd guacamole-gateway
Copy-Item .env.example .env
```

Edit `.env` and replace `change\_me` with a strong password, then:

```powershell
docker compose up -d
docker compose ps
```

PostgreSQL loads `initdb/initdb.sql` automatically the first time it starts, when its volume is empty. The file was generated from the official image:

```powershell
cmd /c "docker run --rm guacamole/guacamole:1.6.0 /opt/guacamole/bin/initdb.sh --postgresql > initdb\\initdb.sql"
```

Open [http://localhost:8080/guacamole/](http://localhost:8080/guacamole/).

## 5\. Configuration in Guacamole

Users and connections are not committed, because the database contains the SSH passwords. Create them in the web interface.

1. Log in with the default account, `guacadmin` / `guacadmin`.
2. In **Settings → Users**, create `gwadmin` with all permissions.
3. Log in as `gwadmin` and tick **Login disabled** on `guacadmin`.
4. Create `usera` and `userb` with **no** administration permission.
5. In **Settings → Connections**, create:

|Name|Protocol|Hostname|Port|Username|
|-|-|-|-|-|
|`vm-a-ssh`|SSH|`192.168.56.21`|22|`guacssh`|
|`vm-b-ssh`|SSH|`192.168.56.22`|22|`guacssh`|

6. Edit `usera` and tick only `vm-a-ssh`. Edit `userb` and tick only `vm-b-ssh`.

## 6\. Tests

|#|Test|Expected result|
|-|-|-|
|1|Open the web interface|Login page displayed|
|2|Log in with a wrong password|Refused|
|3|Log in with `guacadmin`|Refused, account disabled|
|4|`gwadmin` opens both connections|`hostname` returns `vm-a`, then `vm-b`|
|5|`usera` logs in|Only VM A is available|
|6|`userb` logs in|Only VM B is available|
|7|`usera` pastes the direct address of VM B|"The requested connection does not exist"|
|8|SSH from VM A to VM B|Blocked by the firewall|
|9|`docker compose down`, then `up -d`|Users and permissions are kept|

Test 7 shows that access is refused by the server, not just hidden in the menu.

Permissions can be read directly in the database:

```powershell
docker compose exec postgres psql -U guacamole\_user -d guacamole\_db -c "SELECT e.name, c.connection\_name, p.permission FROM guacamole\_connection\_permission p JOIN guacamole\_entity e USING (entity\_id) JOIN guacamole\_connection c USING (connection\_id) WHERE e.name IN ('usera','userb') ORDER BY 1;"
```

```text
 name  | connection\_name | permission
-------+-----------------+------------
 usera | vm-a-ssh        | READ
 userb | vm-b-ssh        | READ
```

## 7\. Security choices

* The default administrator account is disabled.
* Only port 8080 is published, and only on the local machine.
* Guacamole uses an SSH account without `sudo` rights.
* The VMs accept SSH only from the gateway's host.
* Real passwords stay in `.env`, which Git ignores.

## 8\. Limits and possible improvements

* **HTTPS:** the interface uses HTTP, which is acceptable here because it is only reachable from the local machine. A real deployment would need a reverse proxy with TLS.
* **LDAP or Active Directory:** accounts could come from a central directory instead of PostgreSQL.
* **SSH keys:** they could replace the password of the `guacssh` account.
* **Individual Linux accounts:** all sessions currently use `guacssh` on the VMs. Guacamole's history identifies the real user.

## 9\. Useful commands

```powershell
docker compose ps        # Status of the services
docker compose logs -f   # Live logs
docker compose stop      # Stop, keeping the data
docker compose start     # Start again
```

`docker compose down -v` also deletes the database: users, connections and permissions are lost.

