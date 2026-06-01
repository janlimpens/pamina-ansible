# Ansible Playbook — Pamina Mail Server

Reproduzierbares Setup für Postfix, Dovecot, Vestige und Pamina-Agent-Daemon.

## Voraussetzungen

- Ansible >= 2.14 auf dem Steuerrechner
- Debian 13 Server (frisch oder bestehend)
- SSH-Key für Root-Zugriff

## Quick Start

```bash
# 1. Secrets vorbereiten
cp group_vars/all/vault.yml.example group_vars/all/vault.yml
# → vault.yml editieren: API-Key, Passwörter, Dovecot-Hashes eintragen
ansible-vault encrypt group_vars/all/vault.yml

# 2. Inventory anpassen (falls nicht 77.42.126.165)
vim inventory.ini

# 3. Playbook ausführen
ansible-playbook -i inventory.ini setup.yml --ask-vault-pass
```

## Passwörter für Dovecot generieren

```bash
# Auf einer Maschine mit installiertem Dovecot:
doveadm pw -s SHA512-CRYPT -p "mein-passwort"
# → {SHA512-CRYPT}... in vault.yml eintragen
```

## Struktur

```
ansible/
├── ansible.cfg
├── inventory.ini              # Server-IP + Domain-Variablen
├── setup.yml                  # Main Playbook
├── group_vars/all/
│   ├── vars.yml               # Alle Variablen (nicht geheim)
│   ├── vault.yml.example      # Template für Secrets
│   └── vault.yml              # Secrets (encrypted, nie committen!)
└── roles/
    ├── common/                # Firewall, User, Verzeichnisse
    ├── postfix/               # LMTP → Dovecot
    ├── dovecot/               # IMAP + Auth (passwd-file)
    ├── vestige/               # Vestige MCP Memory Server
    └── pamina/                # Agent-Daemon (git clone + systemd)
```

## Was wird installiert

| Komponente | Konfiguration |
|-----------|--------------|
| **Postfix** | LMTP zu Dovecot, SASL via Dovecot, Virtual Mailbox |
| **Dovecot 2.4** | passwd-file Auth, SHA512-CRYPT, `mail_driver = maildir` |
| **Vestige** | MCP Server auf Port 3928, systemd Service |
| **Pamina Daemon** | Git-Clone, npm install, systemd Service mit VESTIGE_TOKEN |

## Idempotenz

Das Playbook kann beliebig oft ausgeführt werden — alle Tasks sind idempotent.
Bei erneutem Run werden nur geänderte Komponenten neu gestartet.

## Auf bestehendem Server

Das Playbook überschreibt die Dovecot/Postfix-Konfiguration.
Bestehende Mails bleiben erhalten.
