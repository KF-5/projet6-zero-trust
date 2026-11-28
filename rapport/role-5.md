# Rôle 5 — Attaques

## Modèle de menace

L'attaquant est modélisé dans trois positions :

- **Externe (WAN)**, depuis la machine Kali : scan, déni de service et exploitation web (S-01, S-02, S-03, S-06).
- **Interne en DMZ**, hôte supposé compromis « dmz-pivot » (S-04).
- **Interne en LAN**, poste supposé compromis « client-03 » (S-05).

Cible finale : la base de données clients (PostgreSQL, `10.10.0.70:5432`). L'objectif de l'attaquant est de partir sans aucun accès préalable et d'atteindre la base, en éprouvant au passage la segmentation du réseau et la détection.

## Scénarios d'attaque (S-01 à S-06)

| ID | Objectif | Depuis (machine) | Commande (résumé) | Critère de succès | MITRE ATT&CK |
|------|----------|------------------|-------------------|-------------------|--------------|
| S-01 | Scan SYN des ports depuis Internet | kali (WAN) | `nmap -sS -Pn -p 1-1024 -T4` → 203.0.113.1 | au moins une ligne `/open/` | T1046 – Network Service Discovery |
| S-02 | Déni de service (SYN flood) sur le web | kali (WAN) | `hping3 -S --flood -p 443` (30 s) | disponibilité de la sonde < 99 % entre t0 et t1 (sla.csv) | T1499.001 – Endpoint DoS : OS Exhaustion Flood |
| S-03 | Scan de vulnérabilités web + injection SQL | kali (WAN) | `nikto` puis `curl …/api/produit id=1 OR 1=1` | la réponse contient plus d'un produit | T1190 – Exploit Public-Facing Application (+ T1595.002) |
| S-04 | Pivot DMZ → base de données | dmz-pivot | `nc -zv 10.10.0.70 5432` puis `psql -U lecteur` | SYN-ACK de 10.10.0.70:5432 dans le PCAP postgres (TCP établi même si pg_hba refuse) | T1046 + T1078 – Valid Accounts |
| S-05 | Mouvement latéral LAN → base | client-03 | identique à S-04 (`nc` + `psql`) | SYN-ACK de 10.10.0.70:5432 dans le PCAP postgres | T1021 – Remote Services (+ T1046 / T1078) |
| S-06 | Trafic fragmenté anormal (évasion IDS) | kali (WAN) | `nmap -f -sS -p 443` + `hping3 -f -S -p 443` | pas de blocage visé : on mesure la détection | T1046 en variante fragmentée (évasion IDS) |

> S-04 et S-05 sont le même test depuis deux positions (DMZ puis LAN) : ils mesurent si la segmentation bloque l'accès à la base selon l'origine de l'attaque.

## Méthode

Version figée « 2026-11-26-role1 », vérifiable par empreinte SHA-256. Graine 2026, n = 10 passes par scénario, pause de 30 s. L'ordre d'exécution est randomisé puis figé : S-05, S-02, S-04, S-06, S-03, S-01. La même version est rejouée en état A et en état B, ce qui garantit une comparaison équitable : seule la défense change entre A et B, pas les attaques.

## Résultats — État A (sans défense)

En état A, les 60 passes planifiées (6 scénarios × 10 itérations) se sont toutes exécutées, dans l'ordre randomisé figé (S-05, S-02, S-04, S-06, S-03, S-01) et avec la pause de 30 s prévue. Le code de retour est identique sur les 10 itérations de chaque scénario, ce qui atteste d'une exécution stable et reproductible. Les trois positions d'attaquant du modèle de menace sont confirmées par les adresses source : `203.0.113.66` (Kali, WAN), `10.20.0.20` (dmz-pivot, DMZ) et `10.10.0.12` (client-03, LAN).

| Scénario | Code de retour (×10) | Lecture |
|----------|----------------------|---------|
| S-01 | 0 | scan exécuté ; port(s) ouvert(s) attendus dans `sorties/` |
| S-02 | 124 | flood maintenu 30 s (arrêt par `timeout`) ; impact mesuré dans `sla.csv` |
| S-03 | 0 | scan web + injection SQL exécutés ; produits renvoyés dans `sorties/` |
| S-04 | 2 | TCP établi vers la base depuis la DMZ ; `pg_hba` refuse l'authentification |
| S-05 | 2 | TCP établi vers la base depuis le LAN ; `pg_hba` refuse l'authentification |
| S-06 | 0 | scan et paquets fragmentés envoyés ; détection mesurée côté IDS |

Sans défense, chaque scénario produit l'effet attendu : les scans et l'injection s'exécutent sans entrave, le déni de service tourne sa pleine durée, et la base de données répond en TCP depuis la DMZ comme depuis le LAN — la segmentation ne bloque donc pas l'accès au port `5432`, seule la règle `pg_hba` arrête l'authentification.

### Preuves (extraits, état A)

- **S-01** : le scan révèle trois ports ouverts — 53 (DNS), 80 (HTTP), 443 (HTTPS).
- **S-03** : la requête `/api/produit` avec `id=1 OR 1=1` renvoie **les 8 produits du catalogue** au lieu d'un seul — l'injection SQL contourne le filtre applicatif. `nikto` relève en complément plusieurs faiblesses de configuration (en-têtes de sécurité HTTP absents, certificat au CN non concordant).

La confirmation détaillée des autres critères (SYN-ACK pour S-04/S-05, chute de disponibilité pour S-02) se lit dans `pcap/` et `sla.csv`. Les chiffres comparés A vs B sont produits par le rôle 6.