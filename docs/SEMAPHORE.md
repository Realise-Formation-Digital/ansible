# Configurare Semaphore UI per questa repo

Guida operativa completa. Il README rimanda qui.

- [0. Prerequisiti](#0-prerequisiti)
- [1. Preparazione fuori Semaphore](#1-preparazione-fuori-semaphore)
- [1b. Modello account](#1b-modello-account)
- [2. Repository](#2-repository)
- [3. Key Store](#3-key-store)
- [4. Environments](#4-environments)
- [5. Inventories](#5-inventories)
- [6. Templates](#6-templates)
- [7. Schedules](#7-schedules)
- [8. Notifiche](#8-notifiche)
- [9. Dipendenze Galaxy](#9-dipendenze-galaxy)
- [10. Sequenza del primo avvio](#10-sequenza-del-primo-avvio)
- [11. Troubleshooting](#11-troubleshooting)

---

## 0. Prerequisiti

**Controlla la versione di Semaphore prima di iniziare**: `Settings → About`, oppure
`GET /api/info`. Determina due cose che cambiano la configurazione:

| Cosa | Da | Se più vecchio |
|---|---|---|
| Sezione **Secrets** per Environment (segreti cifrati a riposo) | 2.10 | esistono solo *Extra Variables* / *Environment Variables*, **in chiaro nel DB** e visibili in UI a ogni membro del progetto |
| Campo `timezone` sugli schedule | recente | lo schedule gira nel TZ del **server** |

**Runner**: serve `ansible-core >= 2.15` (`ansible.builtin.deb822_repository`).
Verificalo con un template usa-e-getta che lancia `ansible --version`.

**`sshpass`**: obbligatorio nell'immagine del runner per il tipo di key
*Login with password*, usato dal bootstrap. Verificalo **prima** con un template
usa-e-getta `which sshpass`. Senza, Ansible fallisce con
`to use the 'ssh' connection type with passwords, you must install the sshpass program`.

---

## 1. Preparazione fuori Semaphore

Da fare **prima** di configurare qualsiasi cosa.

1. **Password UniFi.** Crea un admin locale dedicato `ansible-svc` (la console è quella nel tuo Environment) con password
   nuova e forte, e cambia la password dell'utente `admin`. La vecchia password
   era committata in chiaro nella history git.

2. **Coppia SSH dell'account di servizio:**
   ```bash
   ssh-keygen -t ed25519 -f ~/.ssh/ansible_svc -C ansible@semaphore
   ```
   Chiave **privata** → Key Store `ansible-ssh-key`.
   Chiave **pubblica** → `automation_ssh_public_key` in
   `inventory/group_vars/all/main.yml`.

3. **Chiave dell'account umano.** Metti la chiave pubblica **completa** in
   `admin_ssh_public_keys`. Il preflight rifiuta chiavi troncate o placeholder.

4. **Hash della nuova password di `realise`:**
   ```bash
   # pkg 'whois' su Debian/Ubuntu, 'brew install whois' su macOS
   mkpasswd -m sha-512 -S "$(openssl rand -base64 12 | tr -dc './A-Za-z0-9' | head -c 16)"
   ```
   Il risultato `$6$...` va in `ADMIN_PASSWORD_HASH` (§4).

Regola generale: **chiave pubblica nel repo, chiave privata e hash password nel
Key Store / Environment.** Nessun segreto nel repo — non c'è più alcun vault.

---

## 1b. Modello account

| Account | Ruolo | Password | SSH | sudo |
|---|---|---|---|---|
| `ansible` | servizio, esegue tutti i playbook di questa repo | **bloccata** (`!`) | solo chiave (Key Store) | `NOPASSWD: ALL` |
| `realise` | umano, accesso interattivo e console Proxmox | ruotata dal valore di fabbrica | solo chiave | gruppo `sudo`, **con** password |
| `root` | — | bloccata | `PermitRootLogin no` | — |

Le due asimmetrie sono volute:

- Il servizio ha `NOPASSWD` perché un run non-interattivo non può digitare nulla,
  ma con la **password bloccata** quel `NOPASSWD` è raggiungibile solo da chi
  possiede la chiave privata nel Key Store.
- L'umano ha sudo **con** password, così una chiave SSH rubata non dà root da sola.
  La password serve a sudo e alla console Proxmox, non a SSH
  (`PasswordAuthentication no` resta attivo).

Il drop-in sshd aggiunge anche `AllowUsers ansible realise`: nessun altro account
può entrare via SSH.

### Sequenza del bootstrap

```
1. connessione: realise / password di fabbrica
2. preflight: valida chiavi e sorgente password
3. crea 'ansible': chiave, password bloccata, sudoers NOPASSWD
4. installa le chiavi di realise
5. ruota la password di realise
6. interlock: entrambi gli account gestiti hanno una chiave valida?
7. hardening sshd: PasswordAuthentication no + AllowUsers
```

Dal punto 7 in poi la macchina è raggiungibile **solo** con le chiavi.
`first-installation` e `updates` girano come `ansible`.

> **La password di fabbrica è identica su tutta la flotta**, quindi è una
> credenziale unica che apre tutte le macchine. Bootstrappa **ogni** host prima
> di considerarlo in produzione, e **cancella** la entry `bootstrap-factory` dal
> Key Store quando l'ultimo host è fatto.

L'account precedente `maintenance` è stato rinominato in `ansible`. La rimozione
del vecchio è opt-in: `users_remove_legacy_maintenance: true` per un run di
cleanup, dopo che il nuovo account è verificato funzionante.

---

## 2. Repository

`Project Settings → Repositories → New`. Branch: `main`.

- HTTPS pubblico → Access Key `None`.
- SSH → serve una deploy key dedicata nel Key Store, **diversa** da
  `ansible-ssh-key`.

Nota operativa: Semaphore mantiene un clone in cache. Dopo un rewrite di history
(`git filter-repo`) va **cancellata e ri-aggiunta** la repository, altrimenti il
fetch non fa fast-forward.

---

## 3. Key Store

| Nome | Tipo | Contenuto | Note |
|---|---|---|---|
| `ansible-ssh-key` | SSH Key | chiave privata di `~/.ssh/ansible_svc` | Username: `ansible` |
| `bootstrap-factory` | Login with password | username `realise`, password di fabbrica | Richiede `sshpass` nel runner. **Cancellare** a flotta bootstrappata |

Il campo **Username** della entry viene passato da Semaphore come `--user`,
quindi **sovrascrive** `remote_user` di `ansible.cfg`. È il meccanismo che fa
funzionare il bootstrap senza toccare l'inventory.

Da cancellare:

- `vault-password` — non serve più, non esiste più alcun file vault.
- `maintenance-ssh-key` — rimpiazzata da `ansible-ssh-key`.

---

## 4. Environments

Quattro oggetti. L'UI presenta tre campi distinti, che finiscono in posti diversi:

| Campo UI | Cosa ci va | Come arriva ad Ansible |
|---|---|---|
| Environment Variables | `ANSIBLE_*`, `ADMIN_PASSWORD_HASH`, `PYTHONUNBUFFERED` | variabili d'ambiente del processo, lette con `lookup('env', ...)` |
| Extra Variables | default di comportamento (`reboot_allowed`, `batch`) | `--extra-vars`, **precedenza massima** |
| Secrets (>= 2.10, tipo `var`) | `unifi_password` e affini | `--extra-vars`, cifrato a riposo |

### `ansible-runtime` — da allegare a **ogni** template

Environment Variables:

```json
{
  "ANSIBLE_CONFIG": "ansible.cfg",
  "ANSIBLE_ROLES_PATH": "./roles",
  "ANSIBLE_FORCE_COLOR": "False",
  "PYTHONUNBUFFERED": "1"
}
```

**`ANSIBLE_CONFIG` non è opzionale.** Ansible **ignora silenziosamente** un
`ansible.cfg` trovato in una cwd world-writable, e Semaphore lavora in
`/tmp/semaphore/project_N/repository_N_template_N`. Se scatta, si perdono
`remote_user`, `roles_path` (→ `ERROR! the role 'update' was not found`),
`force_handlers` e `ssh_args` in un colpo solo, con solo un warning nel log.
`ANSIBLE_CONFIG` bypassa il check; `ANSIBLE_ROLES_PATH` è la cintura di sicurezza.

Diagnosi: template usa-e-getta con `stat -c %A .` (l'ultima terna non deve
contenere `w`), e verifica che la prima riga del log del run dica
`config file = .../ansible.cfg`.

Non impostare `ANSIBLE_INVENTORY`: Semaphore passa `-i <file>` dall'oggetto
Inventory e quello deve vincere.

### `homelab-secrets`

Environment Variables:

```json
{
  "ADMIN_PASSWORD_HASH": "$6$<salt>$<86-char-hash>"
}
```

Secrets (tipo `var`), o Extra Variables se la versione non ha Secrets:

```json
{
  "unifi_host": "<unifi-console-ip>",
  "unifi_username": "ansible-svc",
  "unifi_password": "<password-ruotata>",
  "unifi_sites": [
    { "name": "Viguet",     "id": "default" },
    { "name": "Boissonnas", "id": "<site-slug>" },
    { "name": "Marziano",   "id": "<site-slug>" }
  ]
}
```

Serve solo ai template che girano il ruolo `users` (bootstrap,
first-installation) e a UniFi. I template `Update` non ne hanno bisogno: passano
`preflight_check_admin_password: false`.

### `no-reboot` e `reboot-window`

Solo Extra Variables, sopra a `ansible-runtime`:

```json
// no-reboot
{ "reboot_allowed": false, "batch": 1, "update_max_fail_percentage": 20 }

// reboot-window
{ "reboot_allowed": true, "batch": 1, "update_max_fail_percentage": 0,
  "update_reboot_window_start_hour": 4, "update_reboot_window_end_hour": 6 }
```

La finestra di reboot è valutata sull'ora **locale dell'host target**
(`ansible_date_time`), indipendente dal TZ del server Semaphore.

### Cosa va dove

| Classe di valore | Dove | Perché |
|---|---|---|
| `ANSIBLE_*`, `PYTHONUNBUFFERED`, proxy | Environment → env vars | specifico del runner, non deve stare in git |
| Default di comportamento (`reboot_allowed`, `batch`, fail %) | Environment → extra vars | cambia per template/schedule; è così che uno schedule "risponde" a una survey |
| Porte, liste pacchetti, regole ufw, versione Portainer | `roles/*/defaults/main.yml` | revisionabile, versionato, identico ovunque |
| Hostname/IP, `ansible_user` | `inventory/hosts.yml` | topologia in git |
| Chiavi SSH **pubbliche** | `inventory/group_vars/all/main.yml` | non sono segreti, e così il check anti-placeholder è revisionabile in PR |
| Password UniFi, hash password admin | Environment → Secrets / env vars | segreti |
| Chiave SSH **privata**, password di fabbrica | **solo** Key Store | mai in un Environment: quei valori sono leggibili dai membri del progetto |

---

## 5. Inventories

| Nome | Tipo | Path |
|---|---|---|
| `hosts` | **File** | `inventory/hosts.yml` |
| `localhost` | **File** | `inventory/localhost.yml` |

**Usa sempre il tipo File.** Con File, `inventory_dir` è `inventory/`, che è
esattamente il motivo per cui `group_vars/` deve stare lì. Con un inventory
*static/inline* Semaphore materializza un file temporaneo nella root della repo,
quindi le vars si caricherebbero da un path diverso: **il comportamento cambia in
silenzio col tipo di inventory**, ed è il tipo di bug peggiore.

---

## 6. Templates

| Template | Playbook | Inventory | Environment | Survey vars | CLI args | Key | Schedule |
|---|---|---|---|---|---|---|---|
| Preflight check | `first-installation/main.yml` | hosts | `ansible-runtime` + `homelab-secrets` | `target` | `["--tags","preflight","--check"]` | `ansible-ssh-key` | — |
| **Bootstrap** | `bootstrap/main.yml` | hosts | `ansible-runtime` + `homelab-secrets` | `target` (required) | `[]` | **`bootstrap-factory`** | mai |
| First Installation | `first-installation/main.yml` | hosts | `ansible-runtime` + `homelab-secrets` | `target` (required), `batch` | `[]`, override on | `ansible-ssh-key` | mai |
| Update — manual | `updates/main.yml` | hosts | `ansible-runtime` | `target`, `reboot_allowed` | `[]`, override on | `ansible-ssh-key` | — |
| Update — weekly | `updates/main.yml` | hosts | `ansible-runtime` + `no-reboot` | — | `["--limit","vms"]` | `ansible-ssh-key` | `0 3 * * 2` |
| Update — monthly+reboot | `updates/main.yml` | hosts | `ansible-runtime` + `reboot-window` | — | `["--limit","vms"]` | `ansible-ssh-key` | `0 4 1 * *` |
| UniFi Reboot | `unifi/reboot.yml` | localhost | `ansible-runtime` + `homelab-secrets` | `unifi_confirm` (required, default vuoto), `unifi_site_filter` | `[]` | nessuna | mai |

Per ogni template: nome, playbook, inventory, environment, repository, SSH key,
`Extra CLI Arguments` (formato: array JSON come stringa, es.
`["--limit","vms","--diff"]`), flag `Allow CLI args in Task`,
`Suppress success alerts`.

### Survey variables

```json
[
  { "name": "target", "title": "Target hosts / group",
    "description": "Ansible pattern: all | vms | test | vms:!test",
    "type": "", "required": false, "default_value": "all" },

  { "name": "batch", "title": "Hosts in parallel",
    "type": "int", "required": false, "default_value": "1" },

  { "name": "reboot_allowed", "title": "Reboot allowed",
    "type": "enum", "required": true, "default_value": "false",
    "values": [ { "name": "No", "value": "false" }, { "name": "Yes", "value": "true" } ] }
]
```

UniFi:

```json
[
  { "name": "unifi_confirm", "title": "Confirm switch reboot",
    "type": "enum", "required": true, "default_value": "false",
    "values": [ { "name": "No", "value": "false" }, { "name": "Yes", "value": "true" } ] },
  { "name": "unifi_site_filter", "title": "Single site (blank = all sites)",
    "type": "", "required": false, "default_value": "" }
]
```

Tre trappole:

1. Semaphore **non ha un tipo boolean**. Si usa `enum` con valori stringa
   `"true"`/`"false"`, e i valori arrivano ad Ansible come **stringhe** — ecco
   perché ogni gate nel repo usa `| bool`. `type: "int"` arriva come numero JSON.
2. Un campo survey lasciato vuoto arriva come `""`, che è *defined*. Serve
   `| default('all', true)` col secondo argomento, non `| default('all')`.
3. **`--tags` non può venire da una survey var** — è un flag CLI, non una
   variabile. Va nei `Extra CLI Arguments` del template, oppure l'operatore lo
   digita con *Allow CLI args in Task*.

Le survey vars finiscono in `--extra-vars`, cioè **precedenza massima**: non
chiamare mai una survey var come un segreto (`unifi_password`, …), la
sovrascriverebbe.

### Tag disponibili

`preflight` (`always`, non aggirabile) · `patch` / `update` · `docker` ·
`packages` · `security` · `users` · `harden`

Esempi: `["--tags","docker,packages","--limit","test"]` per un fix mirato senza
apt upgrade; `["--skip-tags","harden"]` per un run che tocca gli account ma non
sshd.

---

## 7. Schedules

| Template | Cron | Rails |
|---|---|---|
| Update — weekly | `0 3 * * 2` | `batch: 1`, `reboot_allowed=false`, `--limit vms`, fail max 20% |
| Update — monthly+reboot | `0 4 1 * *` | `batch: 1`, `reboot_allowed=true`, finestra 04–06, fail max 0% |
| Bootstrap / First Installation / UniFi | **mai** | manuali. UniFi fallisce per design senza conferma |

Formato cron a **5 campi**. Alcune build accettano anche 6 campi (secondi per
primi) e i descrittori `@every 1h` / `@daily`. Verifica il TZ del server una volta
con uno schedule di test `@every 1h`.

> **Uno schedule non presenta la survey**, e se ne persista le risposte dipende
> dalla versione. Per questo ogni default nel repo è sicuro con zero extra vars:
> `reboot_allowed` è `false`. La variante "reboot permesso" si ottiene dando a
> quel template l'Environment `reboot-window`, **mai** contando sullo schedule.

Rails lato playbook, già nel repo:

- `batch` (→ `serial`) — non riavvia tutta la flotta insieme.
- `max_fail_percentage: 20` su `updates` — un host morto non ferma la flotta.
- `any_errors_fatal: true` su `first-installation` — meglio fermarsi che
  consegnare un host provisionato a metà.
- `force_handlers = True` in `ansible.cfg` — il reload di sshd avviene anche se un
  task successivo fallisce, o se `--tags` pota il play.

---

## 8. Notifiche

Lato server, `config.json`:

```json
{
  "web_host": "https://semaphore.lan",
  "slack_alert": true,
  "slack_url": "https://hooks.slack.com/services/T000/B000/XXXX"
}
```

`web_host` è **obbligatorio**, altrimenti il link nell'alert punta a `localhost`.
I nomi delle env var equivalenti (`SEMAPHORE_SLACK_URL`, `SEMAPHORE_WEB_HOST`, …)
cambiano tra versioni: usa `config.json`.

Per template: `alert: true`, e `suppress_success_alerts: true` sui due schedulati
(solo i fallimenti ti svegliano).

La sezione **Integrations** di Semaphore è per webhook **inbound** che lanciano
template — non è alerting.

### Perché i log restano leggibili

`no_log` è applicato **solo** al singolo task che porta il segreto, mai a un play
o un block interi. Un task fallito sotto `no_log` stampa soltanto
*"the output has been hidden due to the fact that 'no_log: true' was specified"* →
l'alert Slack arriva vuoto. Nel repo il messaggio diagnostico sta sempre in un
`assert` successivo, non suppresso — vedi `unifi/reboot.yml` e
`roles/preflight/tasks/main.yml`.

---

## 9. Dipendenze Galaxy

Semaphore installa le dipendenze sondando **path fissi dentro la repo**:

| Path | Comando |
|---|---|
| `roles/requirements.yml` | `ansible-galaxy role install -r ... -p roles --force` |
| `collections/requirements.yml` | `ansible-galaxy collection install -r ... --force` |

**Il `requirements.yml` nella root non viene mai installato da Semaphore.** Per
questo la repo ha `collections/requirements.yml`, che è il file consumato; quello
in root resta per i run da CLI e per la doc. **Tieni i due in sync.**

**Non creare `roles/requirements.yml`**: Semaphore lo installa con
`-p roles --force`, cioè dentro la directory che contiene i ruoli di primo livello
di questa repo. Una collisione di nomi sovrascriverebbe codice.

Belt-and-braces: pre-installa le tre collection nell'immagine del runner e
puntaci `ANSIBLE_COLLECTIONS_PATH`. Così la disponibilità non dipende da internet
a runtime.

---

## 10. Sequenza del primo avvio

1. Verifica `sshpass` e `ansible --version` nel runner (§0).
2. **Preflight check** con `homelab-secrets` allegato: valida chiavi, OS e hash
   password. Da rilanciare dopo ogni merge — è il check più utile che hai.
3. **Bootstrap** su una VM fresca, key `bootstrap-factory`. L'assert deve fallire
   rumorosamente se lo username della key è `ansible`.
4. Verifica manuale da un secondo terminale, **prima** di considerare l'host in
   produzione:
   ```bash
   ssh -i ~/.ssh/ansible_svc ansible@<host> \
     'sudo sshd -T | grep -E "^(passwordauthentication|permitrootlogin|allowusers)"'
   ssh -i ~/.ssh/ansible_svc ansible@<host> 'sudo passwd -S ansible realise root'
   #   ansible: L (locked)   realise: P (password set)   root: L (locked)
   ```
5. **First Installation** con `["--check","--diff"]` nei CLI args, poi per davvero.
6. Ri-run di First Installation → `changed=0` (idempotenza).
7. **UniFi Reboot** con `unifi_confirm=false` → deve fallire con
   *"Refusing to reboot"*. Nel log: nessuna password, e censura `no_log` sul task
   di login.
8. Un run con `users_remove_legacy_maintenance: true` per rimuovere il vecchio
   account `maintenance`.
9. Attiva gli **schedule**.
10. Attiva gli **alert** per ultimi, così un template rotto non spamma Slack.
11. A flotta completata: **cancella `bootstrap-factory`** dal Key Store.

---

## 11. Troubleshooting

| Sintomo nel log | Causa | Fix |
|---|---|---|
| `ERROR! the role 'update' was not found` | `ansible.cfg` ignorato (cwd world-writable) | `ANSIBLE_CONFIG` + `ANSIBLE_ROLES_PATH` nell'Environment (§4) |
| `'admin_user' is undefined` / `'unifi_host' is undefined` | `group_vars/` nel posto sbagliato, o Environment non allegato | §5, §4 |
| `Host key verification failed` | verifica host key con runner non-interattivo | `ssh_args ... StrictHostKeyChecking=accept-new` in `ansible.cfg` (già presente) |
| `to use the 'ssh' connection type with passwords, you must install the sshpass program` | `sshpass` assente nel runner | installarlo nell'immagine (§0) |
| `Permission denied (publickey)` al primo run su host nuovo | template sbagliato: `ansible` non esiste ancora | usa il template Bootstrap con `bootstrap-factory` |
| `Bootstrap must NOT run as 'ansible'` | key sbagliata sul template Bootstrap | key `bootstrap-factory`, username `realise` |
| `Set exactly ONE of ADMIN_PASSWORD_HASH or ADMIN_PASSWORD` | Environment `homelab-secrets` non allegato, o entrambe impostate | §4 |
| `ADMIN_PASSWORD_HASH is not a SHA-512 crypt string` | hash generato male o troncato copiandolo | rigenera con `mkpasswd -m sha-512 -S <salt>` |
| Il task admin risulta `changed` a **ogni** run | percorso plaintext senza `ADMIN_PASSWORD_SALT` fisso → salt casuale ogni volta | fornisci l'hash, o un salt fisso |
| `Placeholder or truncated SSH key rejected` | chiave incompleta in `main.yml` | metti la chiave pubblica completa |
| `Refusing to set 'PasswordAuthentication no': no valid SSH key on disk for '...'` | interlock: uno dei due account gestiti non ha chiavi | correggi la chiave e ri-lancia |
| `The admin password on disk is not the managed hash` | rotazione non applicata | controlla `ADMIN_PASSWORD_HASH` e che il run non sia in `--check` |
| `Failed to import the required Python library (Docker SDK for Python)` | `python3-docker` assente sul target | già installato dal ruolo `docker`; ri-lancia `--tags docker` |
| `Could not import python modules: debian.deb822` | `python3-debian` assente sul target | idem |
| Run verde ma zero host toccati | pattern `target`/`--limit` che non matcha nulla: Ansible esce **rc 0** con `skipping: no hosts matched` | controlla il `PLAY RECAP` |
| Alert Slack vuoto | `no_log` su play/block invece che sul singolo task | §8 |
| Reboot switch "riuscito" ma nulla si riavvia | l'API UniFi risponde HTTP 200 con `meta.rc: error` | già coperto dai `failed_when` in `unifi/tasks/reboot_site.yml` |
