# AD Attack Toolkit

Automated setup script for Active Directory penetration testing labs.  
Organizes tools by attack phase following the **HTB CPTS module order**.

Tested on **Kali Linux 2024+** and **Parrot OS Security 6+**.

---

## What it does

- Creates `~/AD-Attack/` with phase-based directory structure
- Installs tools via `pip` (venv), `gem`, `apt`, `git clone`, `wget`
- Symlinks Impacket scripts into the correct phase folders
- Generates `README.md` (quick-reference cheatsheet) and `check_tools.sh`
- Handles known conflicts automatically (see [Known Issues](#known-issues))

---

## Quick Start

```bash
git clone https://github.com/yourusername/ad-attack-toolkit
cd ad-attack-toolkit
bash setup.sh --no-move
```

After setup:

```bash
source ~/AD-Attack/.venv/bin/activate
bash ~/AD-Attack/check_tools.sh
cat ~/AD-Attack/README.md
```

---

## Options

| Flag | Description |
|------|-------------|
| *(none)* | Full setup — also looks for pre-existing tools in `$HOME` and moves them |
| `--no-move` | Skip tool relocation. **Use this on a fresh machine.** |

---

## Directory Structure

```
~/AD-Attack/
├── 00_setup/                → scope.md, target IPs, notes
├── 01_initial_recon/        → enum4linux-ng, ldapsearch, smbmap, adidnsdump, manspider
├── 02_llmnr_poisoning/      → Responder, mitm6, ntlmrelayx.py, Inveigh
├── 03_password_attacks/     → kerbrute, NetExec/nxc, DomainPasswordSpray, hashcat
├── 04_auth_enumeration/     → BloodHound.py, PowerView.ps1, windapsearch, LAPSToolkit
├── 05_kerberos_attacks/     → GetUserSPNs.py, GetNPUsers.py, getST.py, Rubeus (upload)
├── 06_acl_privesc/          → pywhisker, dacledit.py, SharpView.exe (upload)
├── 07_lateral_movement/     → evil-winrm, lsassy, pypykatz, DonPAPI, Snaffler.exe
├── 08_domain_compromise/    → secretsdump.py, ntlmrelayx.py, noPac, PKINITtools
├── 09_bleeding_edge_cves/   → PrintNightmare, PetitPotam, Coercer
├── 10_trust_attacks/        → raiseChild.py, lookupsid.py, ticketer.py
├── 11_adcs_attacks/         → certipy, gettgtpkinit.py, getnthash.py
├── loot/                    → hashes, tickets, creds, files, bloodhound (gitignored)
├── wordlists/
├── reports/
├── README.md                → generated quick-reference cheatsheet
└── check_tools.sh           → generated tool verification script
```

---

## Tools Installed

### System-wide (PATH)

| Tool | Phase | Purpose |
|------|-------|---------|
| `nxc` / `netexec` | 03 | SMB/WinRM/LDAP Swiss army knife |
| `evil-winrm` | 07 | WinRM shell with PTH support |
| `hashcat` | 03 | Offline hash cracking |
| `certipy` | 11 | ADCS enumeration & exploitation |
| `mitm6` | 02 | IPv6 MITM for NTLM relay |
| `coercer` | 09 | Unified NTLM coercion framework |
| `lsassy` | 07 | Remote LSASS dump via SMB |
| `pypykatz` | 07 | Pure-Python mimikatz (parse dumps) |
| `smbmap` | 01 | SMB share enumeration |
| `gpp-decrypt` | 08 | Decrypt MS14-025 GPP passwords |

### Python venv (`~/AD-Attack/.venv`)

`impacket`, `bloodhound`, `ldapdomaindump`, `adidnsdump`, `MAN-SPIDER`, `certipy-ad`, `netexec`, `lsassy`, `pypykatz`, `mitm6`

### Cloned repos

`Responder`, `Inveigh`, `enum4linux-ng`, `BloodHound.py`, `windapsearch`, `LAPSToolkit`, `pywhisker`, `DonPAPI`, `noPac`, `PKINITtools`, `PrintNightmare`, `PetitPotam`, `DomainPasswordSpray`

### Downloaded binaries

`kerbrute` (Linux amd64), `PowerView.ps1`, `SharpView.exe`, `Snaffler.exe`

---

## Windows Upload Kit

These tools run **on the target** — upload them via SMB/WinRM when needed:

```
Rubeus.exe              Kerberos attacks
SharpView.exe           PowerView C# port
Snaffler.exe            Credential file hunter
PowerView.ps1           AD enumeration
Inveigh.ps1             LLMNR/NBT-NS poisoning from Windows
DomainPasswordSpray.ps1 Password spraying from Windows
LAPSToolkit.ps1         LAPS password enumeration
mimikatz.exe            Credential extraction
```

---

## Known Issues

All of these are handled automatically by `setup.sh`:

**`coercer` vs `impacket` version conflict**  
Coercer requires `impacket 0.10` but the shared venv uses `0.13+`.  
Fix: Coercer is installed via `pipx` into its own isolated venv — zero conflict.

**`MAN-SPIDER` wrong PyPI name**  
The correct package name is `MAN-SPIDER`, not `manspider`.  
Fix: Script uses the correct name, with source-clone fallback.

**`ntlmrelayx.py` missing from Phase 2 folder**  
Fix: Symlinked into both `02_llmnr_poisoning/` and `08_domain_compromise/`.

**`/usr/local/bin` symlinks need `sudo`**  
Fix: All symlink creation goes through `sudo ln -sf`.

---

## BloodHound CE (GUI)

Requires Docker:

```bash
docker run -p 8080:8080 specterops/bloodhound:latest
# Upload: ~/AD-Attack/loot/bloodhound/*.zip
```

---

## MITRE ATT&CK Coverage

| Phase | Techniques |
|-------|------------|
| Initial Recon | T1087, T1069, T1018 |
| LLMNR Poisoning | T1557.001 |
| Password Attacks | T1110.003, T1558.004 (AS-REP) |
| Kerberoasting | T1558.003 |
| Lateral Movement | T1550.002 (PTH), T1021.006 (WinRM) |
| DCSync | T1003.006 |
| Golden Ticket | T1558.001 |
| ADCS | T1649 |

---

## Requirements

- Kali Linux 2024+ or Parrot OS Security 6+
- `python3`, `python3-venv`, `pip3`, `git`, `wget`, `gem`, `sudo`
- Internet access for cloning and downloading

---

## License

MIT — use freely, contribute back if you fix something.

---

## Contributing

PRs welcome. If a tool URL breaks or a new technique becomes relevant, open an issue or send a PR against `setup.sh`.
