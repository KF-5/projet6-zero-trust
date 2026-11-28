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

En état A, aucune défense n'est active. [À COMPLÉTER depuis runs.csv : taux de réussite par scénario — attendu 10/10 pour chacun — et éventuellement temps moyen.]

Les chiffres comparés A vs B (détection, alertes, écart de disponibilité) sont produits par le rôle 6 après la campagne B.