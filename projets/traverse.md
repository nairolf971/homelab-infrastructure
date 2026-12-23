# Traverse — Infrastructure et support d’une PME fictive

**Projet principal du portfolio · En cours**

Traverse simule le quotidien du technicien informatique d’une PME fictive de 30 salariés. L’atelier et les ventes partagent la même infrastructure, avec des droits d’accès propres à chaque équipe. Je conçois un environnement qui permet de suivre le parcours complet d’une intervention, de l’ouverture de session d’un salarié au traitement d’un incident et à la restauration d’un fichier.

## Architecture prévue

| Domaine | Technologies | Objectif |
|---|---|---|
| Réseau | VMware Workstation Pro, OPNsense | Isoler les serveurs, les postes et les invités, puis contrôler le trafic entre les zones. |
| Identités et accès | Windows Server, Active Directory, DNS, DHCP, Windows 11 | Joindre un poste au domaine, gérer les groupes et donner à chaque équipe les droits adaptés sur les partages SMB. |
| Support et supervision | Debian, GLPI, Zabbix | Inventorier le parc, traiter les tickets et détecter l’indisponibilité d’un service. |
| Exploitation et reprise | PowerShell, sauvegarde et restauration | Automatiser le démarrage des machines virtuelles dans l’ordre de leurs dépendances et tester la récupération d’un document. |

## Scénarios de validation prévus

1. **Vérifier les droits d’accès.** Depuis un poste Windows 11, ouvrir une session standard, modifier un fichier dans le partage de son équipe et constater le refus d’accès au partage de l’autre équipe.
2. **Traiter un incident de bout en bout.** Créer un ticket, simuler l’arrêt d’un service en laboratoire, vérifier l’alerte Zabbix, rétablir le service et consigner la résolution dans GLPI.
3. **Vérifier une restauration.** Restaurer un document depuis une sauvegarde, contrôler son intégrité et identifier les limites de la reprise si le PC hôte tombe en panne.

Le schéma réseau, la matrice des droits et les résultats des tests seront ajoutés à mesure de leur validation.

[Retour au portfolio](../README.md)
