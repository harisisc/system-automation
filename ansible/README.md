# Ansible

Configures a workstation after it's been provisioned by `../autoinstall`.
Run all commands from this directory so `ansible.cfg` is picked up.

## Install role/collection dependencies

```sh
ansible-galaxy role install -r roles_external/requirements.yaml -p ./roles_external
ansible-galaxy collection install -r collections/requirements.yaml -p ./collections
```

The `users` role also needs ImageMagick's `convert` on the control machine
(not the target) if you're using avatar images — see below.

```sh
sudo apt install imagemagick
```

## Back Up the Ansible SSH Key

`ansible_ssh_private_key_file` (`~/.ssh/ansible_ed25519` by default -
see `inventory.example/group_vars/all.yaml`) only ever exists on this
control machine. Every managed machine only ever gets its *public* half
(baked into `authorized_keys` at install time by `../autoinstall`), so
there's no copy anywhere else to fall back on - if this machine dies
without a backup, you lose SSH access to every machine you manage at
once. Deliberately not fixed by copying the private key to the managed
machines too - that would mean one compromised machine handing over
access to all of them.

Back it up yourself instead: copy the private key's contents (`cat
~/.ssh/ansible_ed25519`) into your password manager as a secure note,
along with its passphrase.

## Inventory

`inventory/` isn't tracked in git — it holds real hostnames, IPs, real
names, and avatar photos. `inventory.example/` mirrors its structure
with dummy data; copy it into place before anything else here will work:

```sh
cp -r inventory.example inventory
```

Then edit `inventory/hosts.yaml` and `inventory/group_vars/all.yaml`
with your own machines and users.

Settings for a single machine go in `inventory/host_vars/<hostname>.yaml`.
The example's `host_vars/example-workstation.yaml` adds extra packages
for that one host with `apt_packages_extra` and `snap_packages_extra`.

`inventory/hosts.yaml` has two groups, reflecting a machine's lifecycle:

- **`bootstrap`** — freshly autoinstalled machines, reachable only by IP,
  still with the template's default hostname and no Tailscale.
  `playbooks/bootstrap.yaml` targets this group.
- **`workstations`** — fully set up machines (real hostname, Tailscale
  connected), identified by hostname instead of IP. `provision.yaml`
  targets this group, not `bootstrap`.

Once `bootstrap.yaml` has run against a `bootstrap` entry, move it by
hand: delete its IP-keyed line from `bootstrap.hosts` and add a
hostname-keyed line under `workstations.hosts` instead.

## Bootstrap a Freshly Installed Machine

Run once against a freshly autoinstalled machine, in order: creates
configured user accounts, fully patches the system (apt/snap/flatpak, so
everything after this lands on a current base rather than whatever the
ISO snapshot shipped with), sets a real hostname, and installs Tailscale
(connected with an auth key if you give one at the prompt, otherwise left
unauthenticated for you to connect by hand). Deliberately doesn't install the curated apt/snap package
lists (`apt_packages`, `snap_packages`) — that's `provision.yaml`'s job,
once this host is promoted to `workstations`. Targets exactly one host
at a time:

```sh
ansible-playbook playbooks/bootstrap.yaml --limit 192.168.1.91
```

Before changing anything, it checks that it's pointed at the right
machine:

- **Exactly one host**, or it stops.
- **Freshly installed only.** The target must still have the
  autoinstall template's `ubuntu` hostname and `ubuntu` account.
  Bootstrap changes both, so an already bootstrapped machine is refused,
  whichever inventory or directory you ran from. To bootstrap one on
  purpose anyway, pass `-e bootstrap_force=true`.
- **Typed confirmation.** It shows the target's current hostname and IP
  and the hostname it's about to set, and you have to type that new
  hostname to continue. Without a terminal to answer (CI, piped input)
  it stops.

Tagged the same way as `provision.yaml`, by concern (`users`,
`system_update`, `hostname`, `tailscale`), if you want to re-run just one
step.

It prompts for three things each run: the machine's hostname, a shared
initial password for the configured accounts, and an optional Tailscale
auth key (see below). That password isn't stored
anywhere — it's typed fresh every run and immediately hashed on the fly —
and it only needs to work long enough for someone to log in once and set
their own (see [Change Your Password](#change-your-password) below).
Nothing about a user's real password ever lives in this repo.

### Change Your Password

Every new account starts with the shared initial password, and nothing
forces a change. Each user should change it right after their first
login, **from inside their desktop session**:

- **Settings → System → Users → Password**, or
- `passwd` in a terminal.

Changing it from inside the session also re-encrypts the GNOME login
keyring (`~/.local/share/keyrings`) with the new password. Change it any
other way and the keyring stays locked with the old password, and every
login then pops up *"The password you use to log in to your computer no
longer matches that of your login keyring"*. That includes `sudo passwd
<user>` from another account and a forced change at the login screen
(which is why this repo doesn't use `passwd --expire`).

**If that prompt appears** (e.g. after an admin reset someone's password):

1. Open **Passwords and Keys** (`seahorse`; `sudo apt install seahorse`
   if it's missing).
2. Right-click **Login** in the left panel → **Change Password**.
3. Enter the old password, then the current login password twice. For an
   account that never changed its password from inside the session, the
   old password is the shared initial password from bootstrap.

**If nobody knows the old password**, the keyring can't be opened.
Move it aside and log out and back in; GNOME creates a new one with the
current password. Every secret saved in the old one (Wi-Fi, browser and
app logins) is lost.

```sh
mv ~/.local/share/keyrings ~/.local/share/keyrings.bak
```

### Connect to Tailscale

Bootstrap always installs Tailscale. To connect it in the same run, paste
an auth key at the "Tailscale auth key" prompt: bootstrap runs
`tailscale up --accept-routes` with it after setting the hostname, so the
machine joins under its new name, and the key is hidden from the output.
Press Enter instead to skip, and connect it yourself afterwards (below).
Either way, generate the key from the
[admin console](https://login.tailscale.com/admin/settings/keys) →
**Generate auth key...**, with:

- **Reusable** — off (single-use only)
- **Ephemeral** — off (the machine stays listed when offline, instead of
  being removed from your tailnet automatically)
- **Pre-approved** — on, if shown (skips manual device approval; only
  appears if device approval is enabled on your tailnet)
- **Expiration** — 90 days

If you skipped the prompt, run this on the machine itself:

```sh
sudo tailscale up --accept-routes --auth-key=tskey-auth-XXXXXXXXXXXX-XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
```

## User Avatars

Drop `<username>.png` into `inventory/group_vars/avatars/` (gitignored —
these are real photos, never committed) to give that account a login/profile
picture. Users without a file there are just skipped, no error. The `users`
role resizes it and sets it via AccountsService's own dbus call, since
GNOME's avatar picker enforces a size limit and won't take a raw photo
straight from a phone.

## User SSH Keys

The `users` role gives every user their own SSH key on each machine,
`~/.ssh/id_ed25519`, with a comment of `<username>@<hostname>` so you can
tell keys apart. It's created only when the user has none, and an
existing key is never replaced. No passphrase; add one with
`ssh-keygen -p` if wanted. New public keys are printed in the run's
output; copy them to other machines' `authorized_keys` and so on by
hand. Git uses its own key instead (see [Git SSH Keys](#git-ssh-keys)). `~/.ssh` isn't synced by Syncthing (`.stignore` ignores
`/.*`), so each machine keeps its own key.

## Git SSH Keys

The `git` role (run by `provision.yaml` and `full_update`) installs git,
sets `user.name` and `user.email` in `~/.gitconfig` for every user with
a `git:` entry in `group_vars/all.yaml` (other settings there are left
alone), and gives each of those users a second, git-only SSH key on each machine,
`~/.ssh/id_ed25519_git`, with a comment of `<username>@<hostname> (git)`.
Like the general key, it's created only when missing, never replaced,
and has no passphrase. The role also adds a block to the user's
`~/.ssh/config` so SSH uses this key for `github.com` (the servers are
listed in `git_ssh_hosts`, see `roles/git/defaults/main.yaml`).

**Each new key has to be uploaded to GitHub by hand.** The run prints
new public keys under "Show newly created git SSH public keys"; or, as
the user on that machine:

```sh
cat ~/.ssh/id_ed25519_git.pub
```

Add it in GitHub under **Settings → SSH and GPG keys → New SSH key**
(key type **Authentication Key**), with the title the run printed next to the key
(`<username>@<hostname> (git)`, the same as the key's comment).
Then check it works:

```sh
ssh -T git@github.com
```

which should answer *"Hi <github-username>! You've successfully
authenticated..."*. When a machine is retired, delete its key from
GitHub too.

## VM LAN Bridge

By default, VMs use libvirt's NAT network (`virbr0`): they can reach the
LAN and internet, but get a private address the rest of the LAN can't
reach. To give a host's VMs their own LAN IP instead, set its wired
interface in `inventory/host_vars/<hostname>.yaml` (find it with
`ip link`; Wi-Fi interfaces can't be bridged):

```yaml
virtualization_bridge_interface: enp35s0
```

The `virtualization` role then:

- writes `/etc/netplan/60-vm-bridge.yaml`, which moves that interface onto
  a bridge, `br0`. The host's own LAN IP moves to `br0` too, using the
  interface's MAC address, so the router sees the same device and gives
  it the same IP. Applying it can drop the SSH connection for a few
  seconds; the role waits for the host to come back, then checks `br0`
  has an address.
- allows forwarding within `br0` in ufw, so VM traffic isn't dropped by
  ufw's default forward policy (this matters once Docker loads
  `br_netfilter`).
- defines a libvirt network, `lan`, on top of `br0`.
- lets VMs in a user's own session (`qemu:///session`, which is where
  GNOME Boxes and virt-manager's **User session** connection keep them)
  join `br0`: it allows `br0` in `/etc/qemu/bridge.conf` and makes
  `qemu-bridge-helper` setuid root (with `dpkg-statoverride`, so package
  upgrades keep it). The helper only attaches to bridges listed in that
  file, but any local user's VMs can join `br0`.

To put a VM on the LAN, open it in **virt-manager** and, in its NIC
settings, pick:

- **Virtual network 'lan'** for VMs on the system connection
  (**QEMU/KVM**), or
- **Bridge device**, name `br0`, for VMs on **QEMU/KVM User session**
  (including VMs made in GNOME Boxes, which has no bridge option of its
  own).

The VM then gets its IP from the router like any other machine.

The role never removes the bridge. Unsetting the variable leaves it in
place; to take it out, on the machine:

```sh
sudo rm /etc/netplan/60-vm-bridge.yaml && sudo netplan apply
virsh --connect qemu:///system net-destroy lan
virsh --connect qemu:///system net-undefine lan
sudo rm /etc/qemu/bridge.conf
sudo dpkg-statoverride --remove /usr/lib/qemu/qemu-bridge-helper
sudo chmod u-s /usr/lib/qemu/qemu-bridge-helper
```

If the bridge ever leaves a machine without network, the first command,
run at its console, puts the interface back the way it was.

## Syncthing Ignore Files

Drop `<username>.stignore` into `inventory/group_vars/stignore/` to have
the `syncthing` role install it as that user's `~/.stignore`, the ignore
file for their `Home-<username>` share. It's installed **only when the
user has none yet**, and an existing one is never changed, even if it
differs: edit it on the machine. Without one, the role warns you not to
accept that user's share yet, since Syncthing's own state
(`~/.local/state/syncthing`) and every dotfile would get synced. See
`inventory.example/group_vars/stignore/` for an example.

The role doesn't create any Syncthing folders (no default `~/Sync`
either). Each user's `Home-<username>` folder is shared in from another
device and accepted by hand in that user's Syncthing GUI. When
accepting, first check `~/.stignore` is in place, then change the
suggested path (usually `~/Home-<username>`) to `~` so it syncs the home
folder itself.

## Secrets (ansible-vault)

Nothing in the repo is currently vaulted (user passwords are handled
above, without ever touching a file). If you add a secret later, encrypt
it in place with:

```sh
ansible-vault encrypt_string --vault-password-file .vault_pass 'the-secret' --name 'var_name'
```

`.vault_pass` (gitignored) holds the vault password — treat it like a
root credential. Generate one if you don't have it yet:

```sh
openssl rand -base64 32 > .vault_pass
chmod 600 .vault_pass
```

Then pass `--vault-password-file .vault_pass` (or `--ask-vault-pass` to
enter it interactively) to any `ansible-playbook` command that touches a
vaulted value.

## Run Playbooks

`provision.yaml` builds a machine (users, packages, Docker, Syncthing,
rtcwake, KVM/libvirt — the thing you mostly only need after a fresh install):

```sh
ansible-playbook playbooks/provision.yaml
```

For routine updates after that, see
[Keep Machines Up to Date](#keep-machines-up-to-date) below.

`provision.yaml`'s tasks are tagged by concern (`timezone`, `ufw`, `preferences`, `users`, `apt_packages`,
`git`, `snap_packages`, `vscodium`, `docker`, `rtcwake`, `syncthing`, `node_exporter`, `virtualization`), so you
can run a slice of it without touching the rest — e.g. to pick up a new
user you just added to `group_vars/all.yaml` without re-running everything
else:

```sh
ansible-playbook playbooks/provision.yaml --tags users
```

Or the inverse, everything except Docker:

```sh
ansible-playbook playbooks/provision.yaml --skip-tags docker
```

For anything not covered by a tag, `run_role.yaml` runs one role standalone:

```sh
ansible-playbook playbooks/run_role.yaml -e role_name=syncthing
```

Add `--vault-password-file .vault_pass` to any of these if the repo has
vaulted values again by the time you're running them (see Secrets above).

## Keep Machines Up to Date

The `full_update` role is the regular maintenance pass. Run it on whatever
schedule you like:

```sh
ansible-playbook playbooks/run_role.yaml -e role_name=full_update --limit workstations
```

It runs five existing roles in order:

| Step | Role | What it does |
| --- | --- | --- |
| 1 | `system_update` | Refreshes the apt cache and upgrades all apt packages, then runs `snap refresh` and `flatpak update` (each only if snapd/flatpak is installed). |
| 2 | `apt_packages` | Installs anything in `apt_packages_list` + `apt_packages_extra` that's missing. |
| 3 | `git` | Installs git, and creates any user's missing git SSH key (see [Git SSH Keys](#git-ssh-keys)). |
| 4 | `snap_packages` | Installs anything in `snap_packages_list` + `snap_packages_extra` that's missing. |
| 5 | `vscodium` | Installs the VSCodium snap if missing, then anything in `vscodium_extensions_list` + `vscodium_extensions_extra` that's missing, for every configured user. |

Upgrades come first so the installs run against a fresh package cache.
Steps 2-5 only add things. They never remove any, so taking a package or
extension off a list doesn't uninstall it from machines that already have it.
VSCodium updates its extensions itself.

So to roll a new package out to every machine, add it to the base list in
`roles/apt_packages/defaults/main.yaml` or
`roles/snap_packages/defaults/main.yaml` and run `full_update`. For a
single machine, add it to `apt_packages_extra` / `snap_packages_extra` in
that machine's `inventory/host_vars/<hostname>.yaml` instead, and narrow
the run with `--limit <hostname>`.

Variations:

- **Only upgrade what's installed** (skip the package lists): use
  `-e role_name=system_update`.
- **Only install missing packages** (no upgrades): run `provision.yaml`
  with `--tags apt_packages,git,snap_packages,vscodium`.
