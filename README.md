# TP2 ACSW — Architectures 2-tiers et 3-tiers comparées

Université Cheikh Anta Diop de Dakar — École Supérieure Polytechnique (ESP) — Département Génie Informatique
Applications Client-Serveur et Web (ACSW) — Licence 2 Réseaux et Télécommunications — 2026-2027

Réalisé par : **Aita NIANG** (L2SRTB)

---

## 1. Objectif

Déployer **la même application de scolarité** (30 étudiants, 6 éléments constitutifs, 180 notes) selon deux architectures, puis les comparer sur quatre critères mesurables :

| Critère | Ce qui est mesuré |
|---|---|
| Déploiement d'une évolution | Nombre de fichiers et de machines à modifier pour une nouvelle règle |
| Cohérence des règles | Résultats identiques ou non selon le poste |
| Volume transféré | Données reçues par le poste client |
| Sécurité | Exposition de la base de données et des mots de passe |

| Architecture | Tier 1 (poste client) | Tier 2 | Tier 3 |
|---|---|---|---|
| **2-tiers** (client lourd) | présentation + logique métier (`client_lourd.py`) | serveur de données (MariaDB) | — |
| **3-tiers** | présentation seule (navigateur) | serveur d'application (Apache + PHP) : logique métier | serveur de données (MariaDB) |

## 2. Environnement

Le TP a été réalisé avec **VMware Workstation** (l'énoncé suppose VirtualBox). Les adresses de l'énoncé ont été remplacées :

| Machine | Adresse (énoncé) | Adresse (réalisation) | Rôle |
|---|---|---|---|
| Hôte Windows | 192.168.56.1 | **192.168.136.1** (VMnet8) | Tier 1 : `client_lourd.py`, puis navigateur |
| VM1 (Machine1, Ubuntu) | 192.168.56.11 | **192.168.136.132** | Serveur de données MariaDB |
| VM2 (Machine2, Ubuntu) | 192.168.56.12 | **192.168.136.133** | Serveur d'application Apache + PHP |

> Les adresses VMware sont attribuées par DHCP et peuvent changer. Avant chaque séance : `ip -br a` sur chaque VM.

**Prérequis**
- TP 1 terminé : MariaDB joignable sur VM1, base `scolarite` et compte `etudiant` (mot de passe `Etudiant@2026`) créés.
- Windows : Python 3 (commande `py`), puis `py -m pip install pymysql`.
- VM1 : MariaDB. VM2 : `sudo apt install apache2 php libapache2-mod-php php-mysql python3-pymysql`.

## 3. Fichiers

| Fichier | Rôle |
|---|---|
| `client_lourd.py` | Client lourd 2-tiers (connexion directe à MariaDB, port 3306) |
| `app3tiers/` | Application web PHP 3-tiers : `index.php`, `releve.php`, `classement.php`, `style.css` et `inc/` (`config.php`, `metier.php`, `gabarit.php`) |
| `utilisateurs_tp2.sql` | Crée le compte `app_scolarite` (SELECT, utilisable seulement depuis VM2) |
| `volume.sql` | Ajoute 20 000 étudiants et 120 000 notes (voir annexe : non fourni, généré) |
| `volume_annuler.sql` | Supprime les données ajoutées par `volume.sql` (matricules `VX…`) |
| `Compte_rendu_TP2_ACSW_Architectures_2-3_tiers.docx` | Compte rendu avec captures et réponses Q1 à Q16 |

## 4. Mise en place

### 4.1 Adapter les adresses

| Fichier | À modifier |
|---|---|
| `client_lourd.py` | `SERVEUR_BDD = "192.168.136.132"` |
| `app3tiers/inc/config.php` | `const BDD_HOTE = '192.168.136.132';` |
| `utilisateurs_tp2.sql` | remplacer `192.168.56.12` par `192.168.136.133` (3 occurrences) |

```bash
# Exemple sur une VM (hors config.php si le fichier est déjà dans /var/www)
sed -i 's/192\.168\.56\.11/192.168.136.132/g; s/192\.168\.56\.12/192.168.136.133/g' client_lourd.py utilisateurs_tp2.sql
```

### 4.2 Transférer le dossier `tp2` vers les VM

Sur chaque VM : `sudo apt install -y openssh-server && sudo systemctl enable --now ssh`. Puis depuis Windows (PowerShell, dans le dossier qui contient `tp2`) :

```powershell
scp -r tp2 aitaaaa@192.168.136.132:~/
scp -r tp2 aitaaaa@192.168.136.133:~/
```

### 4.3 VM1 : créer le compte de l'application

```bash
cd ~/tp2
sudo mariadb < utilisateurs_tp2.sql
sudo mariadb -e "SHOW GRANTS FOR 'app_scolarite'@'192.168.136.133';"
```

### 4.4 VM2 : déployer l'application 3-tiers

```bash
sudo apt install -y apache2 php libapache2-mod-php php-mysql python3-pymysql
sudo cp -r ~/tp2/app3tiers /var/www/html/scolarite
sudo chmod -R a+rX /var/www/html/scolarite
```

## 5. Exécution

| Partie | Manipulation | Résultat attendu (v1.0) |
|---|---|---|
| **1 — 2-tiers** | Windows : `py client_lourd.py`, options 1, 2 (`ESP260001`), 3 | ESP260001 : **11,23 / 20 VALIDÉ** ; **18 / 30** admis ; 180 lignes (4,2 Kio) |
| **2 — 3-tiers** | Navigateur : `http://192.168.136.133/scolarite/` | Mêmes résultats qu'en 2-tiers |
| | `curl.exe -i http://192.168.136.133/scolarite/inc/config.php` | `200 OK`, `Content-Length: 0` |
| | Ctrl+U sur une page | Ni SQL, ni règle de calcul, ni mot de passe |

> Sous Windows, utiliser **PowerShell** pour les commandes qui suivent (`$HOME`, `curl.exe`, `Measure-Command`, `Test-NetConnection` ne fonctionnent pas dans `cmd`).

### Partie 3 — Règle métier v1.1 (note éliminatoire < 8)

Constante `NOTE_ELIMINATOIRE = 8.0`.

- **2-tiers** : modifier `client_lourd.py` sur **VM2 uniquement** (`VERSION = "1.1"`, décision dans `releve()` et décompte dans `classement()`). Windows reste en v1.0.
- **3-tiers** : modifier `/var/www/html/scolarite/inc/metier.php` sur VM2 (`VERSION_APPLI = '1.1'`, `MIN(n.valeur)` dans les requêtes du relevé et du classement).

| Poste | Version | ESP260011 | Admis |
|---|---|---|---|
| Windows (2-tiers) | 1.0 | VALIDÉ (12,55) | 18 / 30 |
| VM2 (2-tiers) | 1.1 | NON VALIDÉ (12,55) | 16 / 30 |
| Application web (tous les postes) | 1.1 | NON VALIDÉ (12,55) | 16 / 30 |

ESP260011 a une moyenne de 12,55 mais 7,50 en Mathématiques discrètes.

### Partie 4 — Volume de données

```bash
# VM1
sudo mariadb scolarite < ~/tp2/volume.sql        # 20 030 étudiants, 120 180 notes
# ... mesures ...
sudo mariadb scolarite < ~/tp2/volume_annuler.sql   # retour à 30 étudiants, 180 notes
```

```powershell
# Windows : taille et temps de la page 3-tiers
curl.exe -s -o NUL -w "taille: %{size_download} octets, temps: %{time_total} s" http://192.168.136.133/scolarite/classement.php
# Windows : temps total de bout en bout du client lourd (option 3 puis 0)
Measure-Command { "3`n0" | py client_lourd.py | Out-Null } | Select-Object TotalMilliseconds
```

| Mesure | 2-tiers | 3-tiers |
|---|---|---|
| Données reçues par le poste | **120 180 lignes**, 2 414,9 Kio | **1 341 octets** |
| Temps | 403 ms (récupération) ; 772 ms de bout en bout | 454 ms affichés ; 461 ms de bout en bout |
| Machine qui calcule | le poste client | le SGBD (VM1) |

Rapport de volume : environ 1 840 fois moins de données en 3-tiers.

### Partie 5 — Pare-feu sur VM1

```bash
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow from 192.168.136.133 to any port 3306 proto tcp
sudo ufw deny 3306/tcp
sudo ufw enable && sudo ufw status numbered
```

L'ordre compte : la règle d'autorisation de VM2 doit précéder le refus général.

| Test (depuis Windows) | Résultat |
|---|---|
| `Test-NetConnection 192.168.136.132 -Port 3306` | `False` (avant le pare-feu : `True`) |
| `py client_lourd.py` | « Connexion impossible … timed out » |
| Application web 3-tiers | fonctionne toujours |
| Client lourd sur VM2 | se connecte encore (VM2 est autorisée) |

Retour à l'état du TP 1 : `sudo ufw disable`.

## 6. Dépannage (problèmes rencontrés)

| Symptôme | Cause et solution |
|---|---|
| `ssh: connect … port 22: Connection refused` | Serveur SSH absent : `sudo apt install -y openssh-server` sur la VM |
| `apt update` : « résolution de nom » impossible, `ping 192.168.136.2` : Host Unreachable | Réseau NAT VMware bloqué : redémarrer *VMware NAT Service* et *VMware DHCP Service* (`services.msc`), puis désactiver/activer VMnet8 (`ncpa.cpl`) |
| `ens33` en `DOWN`, « device has no carrier » | Carte débranchée côté VMware : *VM → Removable Devices → Network Adapter → Connect* |
| Navigateur : `ERR_CONNECTION_TIMED_OUT` sur VM2 | Même cause (carte réseau de VM2 coupée) ou adresse de VM2 changée |
| `py` : « n'est pas reconnu » | Python non installé : `winget install Python.Python.3.12`, puis rouvrir le terminal |
| `Get-Content`, `$HOME`, `Measure-Command` : « non reconnu » | Terminal `cmd` au lieu de PowerShell |
| Client lourd : « timed out » sur `192.168.56.11` | `SERVEUR_BDD` pas encore remplacé dans cette copie du fichier |
| `ls` / `grep` : « Permission refusée » dans `/var/www/html/scolarite` | Droits hérités de `scp` : `sudo chmod -R a+rX /var/www/html/scolarite` |
| Navigateur affiche l'ancienne version après modification de `metier.php` | Cache : Ctrl+F5 ou navigation privée ; vérifier avec `curl` sur VM2 |

## Annexe — `volume.sql` (généré)

Le fichier n'étant pas fourni, il a été généré pour la structure des tables : `etudiant(matricule, prenom, nom, filiere, email)`, `note(id, matricule, ec, valeur)` avec contrainte unique `(matricule, ec)` et `valeur` entre 0 et 20, `ec(code, intitule, credits)`.

```sql
SET autocommit = 0;
DELETE FROM note WHERE matricule LIKE 'VX%';
DELETE FROM etudiant WHERE matricule LIKE 'VX%';

DROP TABLE IF EXISTS vx_nombres;
DROP TABLE IF EXISTS vx_chiffre;
CREATE TABLE vx_chiffre (d TINYINT NOT NULL PRIMARY KEY);
INSERT INTO vx_chiffre VALUES (0),(1),(2),(3),(4),(5),(6),(7),(8),(9);
CREATE TABLE vx_nombres (n INT NOT NULL PRIMARY KEY);
INSERT INTO vx_nombres
SELECT 1 + a.d + 10*b.d + 100*c.d + 1000*e.d + 10000*f.d
FROM vx_chiffre a, vx_chiffre b, vx_chiffre c, vx_chiffre e, vx_chiffre f
WHERE f.d < 2;

INSERT INTO etudiant (matricule, prenom, nom, filiere, email)
SELECT CONCAT('VX', LPAD(n, 6, '0')), CONCAT('Prenom', n), CONCAT('Nom', n),
       IF(n % 2 = 0, 'II', 'RT'), CONCAT('vx', LPAD(n, 6, '0'), '@volume.test')
FROM vx_nombres;

INSERT INTO note (matricule, ec, valeur)
SELECT e.matricule, c.code, ROUND(4 + RAND() * 14, 2)
FROM etudiant e JOIN ec c
WHERE e.matricule LIKE 'VX%';

COMMIT;
DROP TABLE vx_nombres;
DROP TABLE vx_chiffre;
SELECT COUNT(*) AS etudiants FROM etudiant;
SELECT COUNT(*) AS notes FROM note;
```

## Conclusion

| Critère | 2-tiers | 3-tiers |
|---|---|---|
| Logiciel par poste | Python, pymysql, programme | Un navigateur |
| Nouvelle règle | À refaire sur chaque poste | 1 fichier, 1 serveur, effet immédiat |
| Cohérence | Résultats différents selon la version du poste | Identique pour tous |
| Trafic client | 2 414,9 Kio | 1 341 octets |
| Sécurité | Port 3306 ouvert aux postes, mot de passe dans le programme | Port 3306 réservé à VM2, compte SELECT seul |
