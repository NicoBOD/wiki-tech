---
title: "Défi du jour 1"
date: 2026-11-30
author: Nicolas BODAINE
tags:
  - cybersecurite
  - gestion-des-incidents
  - travaux-pratiques
difficulty: intermédiaire
os: Debian 13.7
status: publié
---

# 5. Défi du jour 1

!!! abstract "Résumé"
    Un défi de synthèse, sans pas-à-pas, qui mobilise tout ce qui a été vu depuis le début de la journée : préparer, détecter, analyser et qualifier un incident, seul face au lab.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Durée estimée | 45 min |
| Version décrite | MITRE ATT&CK Enterprise v20.1, paquet `audit` 1:4.0.2-2+deb13u1 |
| Place dans le parcours | Partie 5 sur 13 du parcours [Gestion des incidents et des crises](index.md) — jour 1 |
| Dernière mise à jour | 2026-12-01 |

## 1. La mise en situation

Une alerte de supervision (fictive, pour ce défi) signale une activité réseau inhabituelle sur `incidents-cible` depuis le début de la soirée. Aucune autre information n'est fournie : c'est à vous de mener l'investigation, comme un analyste qui prend son poste et découvre cette alerte.

Partir de l'état `01-attaque-simulee`. Si cet état est indisponible, utiliser les extraits des [parties 3](03-detecter-journaux-indicateurs.md#3-retrouver-les-traces-de-lintrusion) et [4](04-analyser-qualifier-incident.md#3-reconstituer-la-chronologie-avec-auditd).

1. Relever les services joignables dans le relevé réseau.
2. Relever dans `auth.log` les événements qui justifient d'examiner le compte `support`.
3. Reconstituer la suite des faits avec les événements d'audit.
4. Associer aux comportements observés une tactique et un identifiant MITRE ATT&CK.
5. Qualifier la gravité et renseigner la fiche d'incident. Pour chaque fait, citer la source qui l'établit.

Conserver l'état `01-attaque-simulee` pour commencer le confinement au jour 2.

??? success "Corrigé : déroulé attendu et points de contrôle"
    Le déroulé attendu reprend exactement la logique des parties 3 et 4 :

    1. **État de départ**. Les traces proviennent de l'état de fin de la partie 3.
    2. **Reconnaissance**. Le relevé montre les ports de SSH et HTTP ouverts. L'action de découverte des services correspond à **T1046**.
    3. **Accès initial**. La succession de refus et d'un succès est compatible avec **T1110.001** (Password Guessing, tactique Credential Access). L'usage du compte local compromis relève de **T1078.003** (Local Accounts).
    4. **Traces dans `auth.log`** : rafale de `Failed password for support`, puis `Accepted password for support`, avec l'adresse IP de `incidents-attaquante`.
    5. **Persistance éventuelle** : la modification de la table cron apparaît dans `ausearch --input /var/log/audit/audit.log -k cron_modif -i` (ne pas oublier `--input`, voir le piège de la partie 4) et dans `crontab -l -u support` — technique **T1053.003**.
    6. **Qualification** : la combinaison de l'accès non autorisé, de la tâche planifiée et de l'accès au fichier justifie une gravité **élevée** dans la grille de la partie 4.
    7. **Fiche d'incident** : doit contenir au minimum l'identifiant, l'horodatage, les systèmes concernés, la description, les indicateurs de compromission (adresse IP source, compte compromis, techniques ATT&CK), la gravité justifiée, et un statut.

    Un point souvent manqué : la **justification** de la gravité (pourquoi ce niveau et pas un autre) est aussi importante que le niveau choisi lui-même — une fiche d'incident sert à ce qu'une autre personne comprenne la décision sans avoir mené l'investigation elle-même.

## Ressources

- [Journaux et indicateurs du dossier](03-detecter-journaux-indicateurs.md)
- [Fiche et chronologie de l'incident](04-analyser-qualifier-incident.md)

Partie précédente : [4. Analyser et qualifier un incident](04-analyser-qualifier-incident.md) · Partie suivante : [6. Contenir et éradiquer](06-contenir-et-eradiquer.md)
