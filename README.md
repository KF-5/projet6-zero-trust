# Projet 6 — Zero Trust (GL3, INSAT)

Laboratoire qui compare deux états d'un même réseau d'entreprise simulé :
l'état A (périmétrique, PME classique) et l'état B (Zero Trust : segmentation fine, IDS/IPS).

- Guide de réalisation (étapes par rôle, contrats de données) : https://claude.ai/artifact/WHAkpWWUrYCnk2EVWdEZSY
- Écarts entre la conception et la réalisation : `ECARTS.md`
- Rôles et responsabilités : `docs/roles.md`
- Réseaux, VM et cartes réseau : `docs/interfaces.md`

## Sommaire

1. [Déployer et exécuter la solution, étape par étape](#déployer-et-exécuter-la-solution-étape-par-étape)
2. [Branches, conventions, tags, arborescence](#branches)
3. [Copier le dépôt dans les VM](#copier-le-dépôt-dans-les-vm-elles-nont-pas-internet)
4. [Lancer une campagne](#lancer-une-campagne)

Aucun mot de passe ni aucune clé privée ne figure dans ce dépôt. Chaque mot de passe se choisit pendant l'installation et reste chez la personne qui l'a choisi.

---

# Déployer et exécuter la solution, étape par étape

## Vue d'ensemble

Tout le laboratoire tient sur **un seul PC Windows**, dans VMware Workstation Pro. Il comprend 4 machines virtuelles reliées par 3 réseaux virtuels, sans aucun lien avec le réseau réel :

| VM | Système | Rôle dans le laboratoire | Adresse d'administration (MGMT) |
|---|---|---|---|
| `p6-opnsense` | OPNsense 26.7 | Pare-feu, NAT, VLAN, IDS/IPS Suricata | 10.99.0.1 |
| `p6-collecteur` | Debian 13 | Horloge commune (NTP), réception des journaux (syslog), orchestrateur des campagnes | 10.99.0.10 |
| `p6-docker` | Debian 13 + Docker | Les services de l'entreprise (10 conteneurs) | 10.99.0.20 |
| `p6-kali` | Kali Linux 2026.3 | L'attaquant externe | 10.99.0.66 |

| Réseau VMware | Type | Plage | Usage |
|---|---|---|---|
| `p6-wan` | Segment LAN | 203.0.113.0/24 | « Internet » simulé (WAN d'OPNsense, Kali, client externe) |
| `p6-trunk` | Segment LAN | VLAN 802.1Q | Réseaux internes : état A = VLAN 10 (LAN) et 20 (DMZ) ; état B = VLAN 11, 12, 13, 21, 22, 23 |
| `VMnet9` | Hôte uniquement, **sans DHCP** | 10.99.0.0/24 | Administration (MGMT) ; Windows = 10.99.0.2 |

Le détail des cartes réseau est dans `docs/interfaces.md`, et les écarts avec la conception dans `ECARTS.md`.

Durée indicative d'un déploiement complet : une journée (installation des systèmes comprise).

## Étape 0 — Prérequis

| Élément | Minimum |
|---|---|
| PC hôte | Windows 10 ou 11 Pro 64 bits, processeur avec virtualisation (VT-x) activée dans le BIOS |
| Mémoire | 16 Go (les 4 VM utilisent 7,5 Go) |
| Disque | 120 Go libres |
| Logiciel | **VMware Workstation Pro** (gratuit) |
| Images ISO | `OPNsense-26.7-dvd-amd64.iso`, `debian-13.x-amd64-netinst.iso`, `kali-linux-2026.3-installer-amd64.iso` |
| Côté Windows | OpenSSH client (inclus dans Windows), Git |

Règles de sécurité valables pour toutes les VM : **jamais de carte en mode Pont**, dossiers partagés, glisser-déposer et copier-coller désactivés, pas d'USB ni de son. La carte NAT de chaque VM ne sert qu'aux installations : elle est ensuite **débranchée** et décochée « Se connecter à la mise sous tension ».

## Étape 1 — Préparer Windows et les réseaux VMware

1. Installer VMware Workstation Pro.
2. **Édition › Éditeur de réseau virtuel** : ajouter `VMnet9`, type **Hôte uniquement**, sous-réseau `10.99.0.0/24`, **DHCP décoché**. Donner à la carte Windows « VMware Network Adapter VMnet9 » l'adresse fixe `10.99.0.2/24`, sans passerelle.
3. Les segments `p6-wan` et `p6-trunk` se créent à l'étape 2, dans les paramètres d'une VM (Carte réseau › **Segments LAN…** › Ajouter).
4. Protéger Windows : profil réseau Wi-Fi en **Public**, et règle du pare-feu Windows qui bloque tout le trafic entrant venant du labo :
   ```powershell
   New-NetFirewallRule -DisplayName "P6 - bloquer le labo vers Windows" -Direction Inbound -RemoteAddress 10.99.0.0/24 -Action Block
   ```

## Étape 2 — Créer les 4 VM

| VM | vCPU | RAM | Disque | Cartes réseau, dans l'ordre |
|---|---|---|---|---|
| `p6-opnsense` | 2 | 3 Go | 20 Go | 1 `p6-wan` · 2 `p6-trunk` · 3 `VMnet9` · 4 NAT (temporaire) |
| `p6-docker` | 2 | 2,5 Go | 30 Go | 1 `VMnet9` · 2 `p6-trunk` · 3 `p6-wan` · 4 NAT (temporaire) |
| `p6-collecteur` | 1 | 1 Go | 20 Go | 1 `VMnet9` · 2 NAT (temporaire) |
| `p6-kali` | 1 | 1,5 Go | 25 Go | 1 `p6-wan` · 2 `VMnet9` · 3 NAT (temporaire) |

Noms des cartes obtenus dans les systèmes : OPNsense `em0` WAN, `em1` trunk, `em2` MGMT, `em3` NAT ; Debian `ens32`, `ens33`, `ens34`, `ens35` dans l'ordre du tableau ; Kali `eth0` WAN, `eth1` MGMT, `eth2` NAT. En cas de doute, comparer les adresses MAC (paramètres de la VM › Avancé).

## Étape 3 — Installer et configurer OPNsense (état A)

1. Installer OPNsense depuis l'ISO, puis éjecter l'ISO.
2. Console › **1 Assign interfaces** : WAN = `em0`, LAN = `em2` (renommée ensuite MGMT). Console › **2 Set interface IP** : MGMT `10.99.0.1/24`, sans DHCP.
3. Depuis Windows, ouvrir `https://10.99.0.1` (certificat auto-signé), terminer l'assistant (nom `fw-p6.p6.lab`, fuseau Africa/Tunis).
4. **Deux façons de terminer la configuration :**
   - **Rapide :** System › Configuration › Backups › **Restore**, fichier `opnsense/config-etat-A.xml` du dépôt (s'il est présent), puis redémarrage ; reprendre ensuite le mot de passe root.
   - **À la main** (référence : guide, rôle 2, étapes 1 à 5) :
     - Interfaces › Settings : décocher CRC, TSO, LRO, VLAN Hardware Filtering ;
     - WAN `em0` : `203.0.113.1/24`, sans passerelle amont, « Block private » et « Block bogon » **décochés** ;
     - Interfaces › Devices › VLAN sur `em1` : VLAN 10 → LAN `10.10.0.1/24`, VLAN 20 → DMZ `10.20.0.1/24` ;
     - Firewall › Aliases : `CLIENT_EXT` 203.0.113.10, `POSTGRES` 10.10.0.70, `PORT_PGSQL` 5432, `PORT_IPERF3` 5201, `ADMINS` 10.99.0.2 + 10.99.0.10 ;
     - Firewall › NAT › Destination NAT, **« Firewall rule » = Pass** (écart E36) : FA1 TCP 80 et 443 → 10.20.0.10, FA2 TCP/UDP 53 → 10.20.0.40 ; FA6 iperf3 (CLIENT_EXT → 10.20.0.10:5201) créée **désactivée** ;
     - Firewall › Rules : FA3 (DMZ → POSTGRES:5432), FA4 (LAN → tout, journalisé), « Admin du pare-feu » (MGMT, ADMINS → This Firewall, TCP 22 et 443, **port source any**) ; désactiver les règles « Default allow LAN » de MGMT et la règle **anti-lockout** (écart E37) ; tout le reste est bloqué et journalisé par défaut (FA5) ;
     - Services › Network Time : serveur `10.99.0.10` uniquement ;
     - System › Settings › Logging › Remote : `10.99.0.10`, UDP 514, toutes les applications.
5. Ne pas donner le mot de passe root : créer un compte par membre (System › Access › Users) avec les seuls privilèges utiles.

Dépannage : si l'accès web est perdu après une erreur de règle, console › **8 Shell** › `pfctl -d`, corriger, Apply, puis `pfctl -e`.

## Étape 4 — Installer le collecteur (p6-collecteur)

1. Installer Debian 13 : nom `collecteur`, domaine `p6.lab`, **pas de mot de passe root** (utilisateur `karim` avec sudo), seulement « serveur SSH » et « utilitaires usuels ». Carte NAT branchée pendant l'installation.
2. Adresse MGMT permanente, dans `/etc/network/interfaces.d/p6-mgmt` :
   ```
   auto ens32
   iface ens32 inet static
       address 10.99.0.10/24
   ```
3. Depuis Windows, copier puis lancer les scripts (dossier `plateforme/labo/` du dépôt) :
   ```powershell
   scp plateforme\labo\collecteur\*.sh plateforme\labo\commun\restreindre-ssh.sh karim@10.99.0.10:~/
   ssh -t karim@10.99.0.10 "sudo bash setup-collecteur.sh && sudo bash restreindre-ssh.sh && sudo bash restreindre-syslog.sh"
   ```
   - `setup-collecteur.sh` : serveur NTP (chrony) pour 10.99.0.0/24 et réception syslog UDP 514 dans `/var/log/p6/<adresse>.log` ;
   - `restreindre-ssh.sh` : SSH accepté seulement depuis 10.99.0.2 et 10.99.0.10 (table nftables `inet p6_ssh`) ;
   - `restreindre-syslog.sh` : syslog accepté seulement depuis OPNsense et p6-docker (écart E44).
4. Vérifier : `chronyc clients` et la présence de `/var/log/p6/10.99.0.1.log`. Débrancher la carte NAT.

## Étape 5 — Installer l'hôte Docker et les services (p6-docker, état A)

1. Installer Debian 13 comme à l'étape 4 (nom `docker-p6`). Configuration réseau dans `/etc/network/interfaces.d/p6-lab` : `ens32` statique `10.99.0.20/24` sans passerelle ; `ens33` et `ens34` en `manual` avec `up ip link set dev $IFACE up` (parents des réseaux macvlan, sans adresse).
2. Avec la carte NAT branchée : `sudo apt install docker.io docker-compose tcpdump` puis `sudo usermod -aG docker karim`.
3. Heure commune : fichier `/etc/systemd/timesyncd.conf.d/p6.conf` contenant `[Time]`, `NTP=10.99.0.10`, `FallbackNTP=` (vide), puis `sudo systemctl restart systemd-timesyncd`.
4. Déployer les services de l'état A :
   ```powershell
   scp -r plateforme\labo\docker\p6-etat-a plateforme\labo\commun\restreindre-ssh.sh karim@10.99.0.20:~/
   ssh -t karim@10.99.0.20 "cd ~/p6-etat-a && sudo bash setup.sh"
   ```
   `setup.sh` crée les réseaux macvlan `p6_lan` (VLAN 10), `p6_dmz` (VLAN 20), `p6_wan`, génère les mots de passe dans `.env` (droits 600, jamais versionné) et démarre les 10 conteneurs :

   | Zone | Conteneurs |
   |---|---|
   | DMZ 10.20.0.0/24 | nginx .10 (HTTP/HTTPS, + iperf3), dmz-pivot .20, bind9 .40, api .70 |
   | LAN 10.10.0.0/24 | client-01 .10, client-03 .12, postgres .70, admin .100 |
   | WAN | client-ext 203.0.113.10 |

5. Débrancher la carte NAT, puis `sudo bash restreindre-ssh.sh`.
6. Installer l'outil de capture (`capture/capture.sh`) et la sonde SLA (`sonde/sonde.sh`, installée en `/usr/local/sbin/p6-sonde`) comme décrit dans `sonde/README.md`.
7. **Test de validation :** `ssh -t karim@10.99.0.20 "cd ~/p6-etat-a && sudo bash tests.sh"` → attendu **12/12 conformes**.

## Étape 6 — Installer l'attaquant (p6-kali)

1. Installer Kali **sans bureau** (décocher Xfce et « default », garder « top10 »), utilisateur `karim`.
2. Copier et lancer le script de configuration :
   ```powershell
   scp plateforme\labo\kali\*.sh plateforme\labo\commun\restreindre-ssh.sh karim@10.99.0.66:~/
   ssh -t karim@10.99.0.66 "sudo bash setup-kali.sh && sudo bash restreindre-ssh.sh"
   ```
   `setup-kali.sh` règle `eth0` = 203.0.113.66/24 (passerelle 203.0.113.1), `eth1` = 10.99.0.66/24 (MGMT, sans passerelle), installe les outils (nmap, hping3, nikto, curl, psql…) et l'heure sur le collecteur.
3. Débrancher la carte NAT (`eth2`).
4. **Test de cloisonnement :** `ssh -t karim@10.99.0.66 "sudo bash tests-cloisonnement.sh"` → attendu **19/19** (Kali n'atteint ni la box, ni Internet, ni Windows, ni MGMT ; seuls FA1 et FA2 passent).

## Étape 7 — Donner à l'orchestrateur l'accès aux VM

Les campagnes sont pilotées depuis le collecteur, sur le compte `karim` (écarts E35 et E40) :

1. Sur le collecteur : `ssh-keygen -t ed25519 -f ~/.ssh/orchestrateur -N ""` (clé sans phrase secrète, réservée aux scripts).
2. Ajouter la clé publique à `~karim/.ssh/authorized_keys` sur p6-docker et p6-kali, et un fichier `/etc/sudoers.d/p6-orchestrateur` qui autorise **seulement** les commandes utiles (docker, `p6-sonde`, `capture.sh`, tcpdump, nmap, hping3…) ; vérifier avec `sudo visudo -c`.
3. OPNsense : System › Settings › Administration › Secure Shell activé **sur MGMT seulement**, connexion par clé uniquement, clé publique du collecteur autorisée.
4. Dans `~/.ssh/config` du collecteur, les alias `p6-docker` (10.99.0.20), `p6-kali` (10.99.0.66) et `opnsense` (10.99.0.1) avec `IdentityFile ~/.ssh/orchestrateur`.
5. Vérifier : `ssh -o BatchMode=yes p6-docker true`, idem pour `p6-kali` et `opnsense`, puis relancer les tests 12/12 et 19/19.
6. Copier le dépôt dans `/opt/projet6` du collecteur et de p6-docker : voir la section « Copier le dépôt dans les VM » plus bas.

## Étape 8 — Figer l'état A

Prendre un instantané VMware nommé **`etat-A`** des 4 VM (VM › Instantané › Prendre un instantané), et poser le tag Git `etat-A`. C'est le point de retour de toutes les mesures de l'état A.

## Étape 9 — (Facultatif) Ouvrir l'accès à distance à l'équipe

Sur le PC hôte, en administrateur : `plateforme\labo\acces\installer-ssh-windows.ps1` (serveur OpenSSH Windows, compte `p6labo` réservé aux tunnels, clé uniquement), puis Tailscale (un compte par membre, partage de la seule machine hôte) et `ajouter-cle.ps1 "<clé publique>"` pour chaque membre. Le panneau de contrôle des VM s'installe avec `plateforme\labo\panneau\installer-panneau.ps1` (écoute sur 127.0.0.1:8080, accessible par le tunnel). Détails : écart E33 dans `ECARTS.md`.

## Étape 10 — Installer Suricata (IDS puis IPS)

Sur OPNsense (référence : guide, rôle 3, et `docs/decision-ips.md`) :

1. Copier les fichiers de `ids/opnsense/` dans OPNsense : `p6-local.rules` et le seuil (`p6-threshold-ids.config`, puis `p6-threshold-ips.config`) dans `/usr/local/etc/suricata/p6/`, et `p6-local.yaml` dans `/usr/local/etc/suricata/conf.d/`.
2. Services › Intrusion Detection › Administration : Enabled, interfaces **WAN** et **TRUNK**, `HOME_NET` = réseaux internes du labo ; d'abord **Capture mode = PCAP live (IDS)** pour vérifier que chaque scénario est détecté, puis **Netmap (IPS)** (validé sur les cartes `em` sous VMware).
3. Vérifier que le trafic légitime passe toujours : sonde SLA (`sonde/README.md`), disponibilité ≥ 99 %.

## Étape 11 — Lancer la campagne d'attaques de l'état A

Depuis le collecteur, avec la version figée de l'orchestrateur et des scénarios (empreintes dans `campagne/VERSION-CAMPAGNE.md`) : voir la section **« Lancer une campagne »** plus bas. Les résultats arrivent dans `resultats/A/<date>/` (`runs.csv`, `sla.csv`, sorties, captures).

## Étape 12 — Basculer vers l'état B (Zero Trust)

À faire après un instantané `avant-etat-B` des 4 VM.

1. **Politique** (rôle 2) : sur un PC avec Python, générer les règles et les tests de l'état B à partir de `politique/flows.csv`, `segments.csv` et `hosts.csv` :
   ```
   python3 politique/c2.py --etat B
   ```
   Le résultat lisible est `politique/regles-B.md` ; les tests attendus sont `politique/tests-B.csv`.
2. **OPNsense** : désactiver les VLAN 10 et 20 (IPv4 = None), créer sur `em1` les six segments de l'état B :

   | VLAN | Segment | Passerelle |
   |---|---|---|
   | 11 | LAN-USERS | 10.10.0.1/26 |
   | 12 | LAN-DB | 10.10.0.65/27 |
   | 13 | LAN-ADMIN | 10.10.0.97/27 |
   | 21 | DMZ-WEB | 10.20.0.1/27 |
   | 22 | DMZ-DNS | 10.20.0.33/27 |
   | 23 | DMZ-APP | 10.20.0.65/27 |

   puis saisir les règles F01 à F99 de `regles-B.md` (F01/F02 = redirections NAT en **Pass**, comme en état A ; F09 iperf3 désactivée ; FA3 et FA4 désactivées). Ne jamais toucher à l'interface MGMT (`em2`). Pour finir : `ssh opnsense 'pfctl -F states'`.
3. **Services** (rôle 4) : sur p6-docker, arrêter l'état A (`docker compose -p p6 down`, **sans** `-v` pour garder la base), créer les six réseaux macvlan (`ens33.11` à `ens33.23`) et relancer les mêmes conteneurs, aux mêmes adresses, avec le fichier Compose de l'état B (`~/p6-etat-b/docker-compose.etat-b.yml`).
4. **Test de validation de l'état B :** sur p6-docker, en root, depuis `/opt/projet6` :
   ```
   ./politique/test_flux.sh politique/tests-B.csv politique/hosts.csv
   ```
   Attendu : **42/42**. Puis instantané **`etat-B`** des 4 VM et tag Git `etat-B`.
5. Lancer la **campagne B** exactement comme la campagne A (même version figée, même graine, même n), en remplaçant `A` par `B`, puis la panne **P-01** (arrêt de Suricata pendant l'attaque, 5 exécutions).

## Étape 13 — Analyser les résultats (rôle 6)

Sur le collecteur (dépendances : `sudo apt install python3-pandas python3-yaml python3-matplotlib tshark`), depuis `/opt/projet6` :

```
python3 analyse/parse.py --etat A --date <date de la campagne A>     # → events.csv de l'état A
python3 analyse/parse.py --etat B --date <date de la campagne B>     # → events.csv de l'état B
python3 analyse/correle.py resultats/A/<date> resultats/B/<date>      # → resultats/synthese/indicateurs.csv, globaux.csv…
python3 analyse/graphes.py                                            # → resultats/synthese/*.png
```

Les indicateurs (taux de détection et de blocage par scénario, temps de détection, faux positifs par heure, disponibilité, latence, débit) et les graphiques A contre B sont dans `resultats/synthese/` ; leur interprétation est dans `rapport/analyse.md`.

## Étape 14 — Revenir à un état

- **État A ou état B** : VMware › VM › Instantané › restaurer `etat-A` ou `etat-B` sur les 4 VM (ou `vmrun -T ws revertToSnapshot <fichier .vmx> etat-A`), puis vérifier : `tests.sh` 12/12 et `tests-cloisonnement.sh` 19/19 en A, `test_flux` 42/42 en B.
- Après une suspension du PC, vérifier que **p6-opnsense** tourne aussi, et que les horloges sont synchronisées (`chronyc tracking` sur le collecteur, écart < 1 s).

## Étape 15 — La plateforme graphique P6 Explorer

Application ASP.NET Core MVC (.NET 8) qui rejoue graphiquement chaque commande de chaque rôle, les états A et B, et les résultats réels des campagnes (`resultats/synthese/`). Installation et lancement : **`app/README.md`** (prérequis : SDK .NET 8, SQL Server LocalDB ; lancement : `dotnet run --project app/P6Explorer.Web`).

---

## Branches

Une branche par rôle, fusion dans `main` par le rôle 1 après un test (test_flux ou exécution à blanc) :

| Rôle | Branche |
|---|---|
| 1 Chef de projet · plateforme | `role-1-plateforme` |
| 2 Pare-feu et segmentation | `role-2-parefeu` |
| 3 IDS/IPS et trafic légitime | `role-3-ids` |
| 4 Services applicatifs | `role-4-services` |
| 5 Validation et attaques | `role-5-attaques` |
| 6 Observabilité et analyse | `role-6-analyse` |

## Conventions

- Message de commit : `[rôle N] verbe + objet`, par exemple `[rôle 2] Ajoute F04 à flows.csv`.
- Un fichier a un seul propriétaire (page Contrats du guide) : `flows.csv` appartient au rôle 2, les autres proposent par message.
- Jamais de mot de passe ni de clé privée dans le dépôt : `.env` n'est pas versionné, un modèle `.env.exemple` l'est.
- Les captures (`*.pcap`) ne sont pas versionnées : elles sont archivées à part, en zip daté.

## Tags

- `etat-A`, `etat-B` : configurations figées (même contenu que les instantanés VMware du même nom).
- `campagne-A`, `campagne-B` : résultats archivés.
- `remise` : version rendue le 30 novembre 2026.

## Arborescence

| Dossier | Contenu | Rôle |
|---|---|---|
| `conception/uml` | diagrammes PlantUML du rapport de conception | 1 |
| `plateforme` | scripts de l'hôte et des VM (setup, filtre SSH, tests de cloisonnement) | 1 |
| `opnsense` | `config-etat-A.xml`, `config-etat-B.xml` | 2 |
| `politique` | `flows.csv`, moteur C2, `test_flux` | 2 |
| `ids` | règles locales Suricata, seuils | 3 |
| `sonde` | trafic légitime et sonde SLA (C8) | 3 |
| `services` | `docker-compose.yml`, nginx, API, bind9, PostgreSQL | 4 |
| `capture` | outil de capture C10 | 4 |
| `campagne` | `scenarios.yaml`, orchestrateur C6 | 5 |
| `analyse` | parseurs C9, corrélation C11, indicateurs | 6 |
| `resultats` | `A/`, `B/`, `synthese/` | 5, 6 |
| `rapport` | une section par rôle (`rapport/<role>.md`) | tous |
| `docs` | documents de travail communs | tous |

## Copier le dépôt dans les VM (elles n'ont pas Internet)

Depuis Windows, sur le PC du labo (SSH n'accepte que Windows 10.99.0.2 et le collecteur 10.99.0.10) :

```powershell
git bundle create projet6.bundle --all
scp projet6.bundle karim@10.99.0.10:~/
scp projet6.bundle karim@10.99.0.20:~/
```

Puis sur chaque VM : première fois
`sudo install -d -o karim -g karim /opt/projet6 && git clone ~/projet6.bundle /opt/projet6`,
les fois suivantes `cd /opt/projet6 && git pull ~/projet6.bundle main`.

## Lancer une campagne

**Prérequis**
- Être sur le compte `karim` du collecteur (seul compte avec la clé `~/.ssh/orchestrateur` et les alias `p6-docker` / `p6-kali`).
- État cible sain : en A, snapshot `etat-A` restauré, cartes NAT débranchées, `tests-cloisonnement.sh` = 19/19.
- Horloges synchronisées (`chronyc tracking`, offset < 1 s).

**Commande (exemple en état A)**

    cd /opt/projet6
    ssh p6-docker 'sudo -n p6-sonde start'
    python3 campagne/orchestrateur.py --etat A --dossier resultats/A/AAAA-MM-JJ
    ssh p6-docker 'sudo -n p6-sonde stop /srv/sla/A'
    scp p6-docker:/srv/sla/A/sla.csv resultats/A/AAAA-MM-JJ/

Pour l'état B : rejouer à l'identique en remplaçant `A` par `B` (même graine 2026, même n = 10).

**Où sont les résultats**

`resultats/<état>/AAAA-MM-JJ/` contient `runs.csv` (en-tête + 60 passes), `sorties/`, `pcap/` (≥ 60 captures) et `sla.csv`.

**Vérifier les empreintes (mêmes attaques en A et B)**

    sha256sum campagne/scenarios.json campagne/orchestrateur.py

Les empreintes doivent être identiques entre la campagne A et la campagne B.