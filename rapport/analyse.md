## 5. Résultats et analyse

### Fiabilité des mesures

La validité des indicateurs de détection et de blocage repose sur trois piliers méthodologiques rigoureux :

1. **Synchronisation temporelle NTP (Section 6 & 11.2) :**
   Avant chaque campagne de test, le décalage des horloges des quatre machines virtuelles (`p6-opnsense`, `p6-docker`, `p6-kali`, `p6-collecteur`) a été vérifié via `chronyc clients` et `chronyc tracking`. L'écart maximal relevé par rapport au collecteur (`10.99.0.10`) est inférieur à 1 ms (de l'ordre de **41 µs**), ce qui est négligeable devant les temps de détection mesurés en millisecondes.
   
2. **Collecte exhaustive et horodatage microseconde (Écart E13) :**
   Les journaux bruts ont été centralisés via rsyslog (UDP/TCP 514 avec gabarit `RSYSLOG_FileFormat`) et consolidés à partir des fichiers locaux d'OPNsense (`/var/log/filter/*.log` et `/var/log/suricata/eve-campagne-B.json`). Chaque événement est converti au format ISO-8601 UTC avec millisecondes et suffixe `Z`.
   
3. **Fenêtre de corrélation temporelle stricte :**
   La corrélation associe chaque exécution d'attaque aux événements survenus dans la fenêtre $[t_0, t_1 + 10\,\text{s}]$. Seules les alertes émanant de l'attaquant ou de relais déclarés sont retenues (corrections E08 et E09). L'essai préliminaire du 29/11 (`--n 1`, 12:55:38 $\to$ 13:00:50 UTC) a été strictement exclu par bornage temporel sur les plages officielles de `runs.csv` (13:43:41 $\to$ 14:35:12 UTC).

![NTP](captures/analyse-01-ntp.png)

*Figure 5.1 — Contrôle de synchronisation temporelle NTP avant le lancement de la campagne.*

![Journaux](captures/analyse-02-rsyslog.png)

*Figure 5.2 — Centralisation des flux de journaux (filterlog, Suricata EVE JSON, logs d'accès Nginx).*

---

### Indicateurs par scénario

Le tableau ci-dessous synthétise les résultats réels obtenus sur $N = 10$ exécutions par scénario lors des campagnes officielles (État A du 26/11 et État B du 29/11), d'après `indicateurs.csv` :

| Scénario | Description | Détection A | Détection B | Blocage A | Blocage B | TTD médian B |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **S-01** | Scan de ports SYN WAN | 0,0 % | 100,0 % | 0,0 % | 0,0 % | 1 281,5 ms |
| **S-02** | SYN flood sur frontal Web | 0,0 % | 20,0 % | 10,0 % | 0,0 % | 4 753,0 ms |
| **S-03** | Injection SQL relayée par Nginx | 0,0 % | 100,0 % | 0,0 % | 100,0 % | 13 188,0 ms |
| **S-04** | Pivot de la DMZ vers la base (`dmz-pivot` $\to$ `10.10.0.70:5432`) | 0,0 % | 100,0 % | 0,0 % | 100,0 % | 175,5 ms |
| **S-05** | Connexion directe client vers Base PostgreSQL (`10.10.0.12` $\to$ `10.10.0.70:5432`) | 0,0 % | 0,0 % | 0,0 % | 100,0 % | n/a *(bloqué L3/L4 par pf avant Suricata)* |
| **S-06** | Évasion par paquets fragmentés (*nmap -f*) | 0,0 % | 80,0 % | n/a | n/a | 7 935,0 ms |

* **Précision sur S-02 en État A (blocage à 10,0 %) :** Le critère de réussite d'un flood est une baisse de disponibilité de la sonde sous le seuil de 99 %. Sur les 10 répétitions en état A, 9 ont effectivement fait chuter la disponibilité sous 99 %, tandis qu'une itération s'est maintenue de justesse au-dessus du seuil (comptabilisée comme « bloquée », soit 1/10 = 10 %).
* **Précision sur S-05 en État B (détection à 0,0 %, blocage à 100,0 %) :** Le trafic illégitime provenant du client interne est bloqué d'emblée au niveau L3/L4 par la règle par défaut du pare-feu `pf` à la frontière inter-VLAN, avant même d'atteindre le moteur d'inspection applicative Suricata (zéro SYN-ACK relevé vers l'attaquant dans les 20 captures PCAP de S-04 et S-05).

![Détection](captures/analyse-06-detection.png)

*Figure 5.3 — Taux de détection par scénario ($N = 10$). En état A, Suricata est arrêté (0 %). En état B, la détection atteint 100 % sur S-01, S-03 et S-04, et 80 % sur S-06.*

![Blocage](captures/analyse-06-blocage.png)

*Figure 5.4 — Taux de blocage effectif par scénario ($N = 10$). Les attaques applicatives et mouvements latéraux (S-03, S-04, S-05) sont bloqués à 100 % en état B.*

---

### Coût de la protection

La mise en œuvre de l'architecture Zero Trust (micro-segmentation inter-VLAN, filtrage d'état `pf` et Suricata IPS en mode inline) introduit le bilan opérationnel suivant :

| Indicateur | État A (Sans protection) | État B-IDS (Sans blocage IPS) | État B-IPS (Protection complète) | Objectif / Seuil |
| :--- | :---: | :---: | :---: | :---: |
| **Faux positifs par heure (FP/h)** | 0,00 | — | 0,00 | $\le 1,0$ FP/h |
| **Disponibilité nominale HTTPS** | 100,00 % | — | 100,00 % | $\ge 99,0\%$ |
| **Disponibilité sous attaque (globale)** | 99,45 % | — | 94,29 % | $\ge 90,0\%$ |
| **Latence médiane HTTPS (sonde)** | 25,0 ms | — | 28,0 ms (+3,0 ms) | $< 100$ ms |
| **Latence p95 HTTPS (sonde)** | 27,0 ms | — | 33,0 ms (+6,0 ms) | $< 150$ ms |
| **Débit réseau maximal (iperf3)** | 281,4 Mbit/s | 308,5 Mbit/s | 947,2 Mbit/s* | Dégradation $< 10\%$ |

*\*Note sur le débit : mesure limitée par la carte réseau émulée en état A ; le mode IPS netmap contourne ce goulot d'étranglement, le surcoût de l'inspection n'est donc pas isolable ici (limite de la plateforme virtualisée).*

![Latence et disponibilité](captures/analyse-06-latence.png)

*Figure 5.5 — Impact sur la latence HTTPS médiane et 95e centile (gauche) et débits iperf3 mesurés (droite).*

---

### Hypothèses de la conception : confirmées ou infirmées

| Scénario | Attendu de la conception (Section 10.1) | Mesuré en laboratoire | Verdict |
| :--- | :--- | :--- | :---: |
| **S-01** | Détecté par Suricata ; les ports publics 53/80/443 restent ouverts. | Détection 100 %, TTD 1 281,5 ms ; les 3 ports publics répondent en A comme en B. | **Confirmé** |
| **S-02** | Détection systématique du SYN flood et maintien de la disponibilité du frontal. | Détection à 20 % seulement (saturation des flux) et disponibilité sous attaque tombant à 94,29 % (177 échecs sur la sonde touchant aussi `client-01` et le DNS). | **Partiellement confirmé** *(infirmé sur la détection exhaustive)* |
| **S-03** | Injection SQL bloquée par Suricata IPS sur le segment DMZ $\to$ API ; 0 produit retourné. | Détection 100 %, Blocage 100 % (drop SID 9000010 entre Nginx et API, page HTTP 504, 0 produit divulgué), TTD 13 188,0 ms. | **Confirmé** |
| **S-04** | Pivot de la DMZ vers la base (`dmz-pivot` $\to$ `10.10.0.70:5432`) bloqué et alerté. | Détection 100 %, Blocage 100 % (0 SYN-ACK vers l'attaquant sur 10/10), TTD médian 175,5 ms. | **Confirmé** |
| **S-05** | Connexion directe client vers la base bloquée par micro-segmentation VLAN. | Blocage 100 % (0 SYN-ACK vers `10.10.0.12` dans les PCAP), filtré en amont L3/L4 par `pf`. | **Confirmé** |
| **S-06** | Paquets fragmentés réassemblés et détectés par Suricata. | Détection 80 % (TTD 7 935,0 ms) sans perturbation des flux légitimes. | **Confirmé** |

---

### Panne P-01

Le scénario de panne **P-01** mesure la résilience du pare-feu OPNsense lors d'un arrêt brutal du processus Suricata en plein pic d'activité (SYN flood) d'après les relevés de `resultats/B/P-01/VERSION.txt` :

* **Comportement observé :** Le système fonctionne en mode ***fail-open*** : lorsque le moteur Suricata est arrêté, le trafic continue d'être acheminé et filtré au niveau L3/L4 par `pf` sans blocage total des interfaces.
* **Évolution de la disponibilité HTTPS mesurée par la sonde :**
  * **Avant l'incident (régime nominal) :** **100,0 %**.
  * **Pendant le flood avec IPS actif :** **52,9 %**.
  * **Pendant le flood avec IPS arrêté :** **65,7 %** (la charge d'inspection applicative disparaissant, le pare-feu `pf` seul absorbe une part plus importante du trafic légitime).
  * **Pendant le redémarrage du service Suricata :** **41,9 %** (bascule et réinitialisation des anneaux netmap).
  * **Après la fin du flood et rétablissement :** **100,0 %** (reprise immédiate et complète dès l'arrêt de l'attaque).

---

### Biais et limites des mesures

1. **Représentativité statistique ($N = 10$) :**
   Le nombre d'itérations ($N = 10$) permet de dégager des tendances fiables, mais reste sensible à la variance ponctuelle sur des attaques volumétriques comme S-02 ou sur l'évasion par fragmentation (S-06).
2. **Saturation syslog UDP pendant le flood (Écart E13) :**
   Lors des rafales de S-02 (~120 lignes/s en moyenne en état A, pics à >34 000 lignes/min), le transport UDP 514 de rsyslog peut subir des pertes de paquets. La relecture directe du journal local Suricata (`eve-campagne-B.json`) permet toutefois de préserver l'intégrité des alertes.
3. **Goulot d'étranglement de l'émulation sous VMware :**
   La virtualisation sur un hôte unique Windows partage le bus mémoire et l'émulation des cartes réseau : le passage au pilote `netmap` en mode IPS contourne la limitation de la carte émulée observée en état A (281,4 Mbit/s $\to$ 947,2 Mbit/s), rendant le coût CPU pur de l'inspection non isolable sur ce banc.

---

## Annexe D. Captures Wireshark commentées

### Fiche D.1 — Scénario S-05 : État A (26/11) contre État B (29/11)
* **Fichiers analysés :** `resultats/A/2026-11-26/pcap/A-S05-01_postgres.pcap` et `resultats/B/2026-11-29/pcap/B-S05-01_postgres.pcap`
* **Filtre d'affichage :** `ip.addr == 10.10.0.12 && tcp.port == 5432`
* **Constat en État A :** On relève exactement 2 paquets `[SYN]` émis par le client compromis (`10.10.0.12`, séquences `nc` et `psql`) immédiatement suivis de 2 paquets `[SYN, ACK]` renvoyés par la base PostgreSQL (`10.10.0.70:5432`). Les deux machines partageant le même VLAN macvlan en état A, le trafic est commuté directement dans l'hôte Docker sans traverser OPNsense.
* **Constat en État B :** Le même filtre retourne **0 paquet** vers ou depuis `10.10.0.12` (seuls les ~600 paquets légitimes de la sonde entre l'API `10.20.0.70` et la base apparaissent). La micro-segmentation inter-VLAN et la règle par défaut d'OPNsense bloquent l'accès illégitime en amont.

### Fiche D.2 — Scénario S-03 en État B (Injection SQL bloquée par Suricata IPS)
* **Fichier analysé :** `resultats/B/2026-11-29/pcap/B-S03-01_api.pcap` (segment VLAN 21 `em1` entre Nginx `10.20.0.10` et l'API `10.20.0.70:5000`)
* **Filtre d'affichage :** `tcp.port == 5000 && http.request.uri contains "OR"` (décodé en HTTP)
* **Constat :** La requête d'injection numérique `id=1 OR 1=1` relayée en clair par le reverse proxy Nginx est interceptée à la volée par le moteur Suricata IPS, qui déclenche une action `drop` (SID `9000010`). La charge utile n'atteint pas l'API métier ; côté client, Nginx retourne une erreur HTTP `504 Gateway Timeout` avec 0 produit divulgué (blocage 100 %).
