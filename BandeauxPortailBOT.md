# BandeauxPortailsBOT.js

![Développeur](https://img.shields.io/badge/Développeur-Bahati11-blue)
![License](https://img.shields.io/badge/License-MIT-green)

![Screenshot_20260205-100416](https://github.com/user-attachments/assets/4c7c837c-2277-4dac-997a-ed4c5106120d) 

[BandeauxPortailsBOT.js](https://github.com/bahati11-web/SaviBot/blob/main/JavaScript/BandeauxPortailsBOT.js) est un script JavaScript pour ajouter des portails sur les pages d'une catégorie avec son Bot, à partir d'un Dashboard sur le wiki.

## Fonctionnalités
> **Détection intelligente** des portails existants :  
> `{{Portail Param}}`, `{{portail Param}}`, `{{portail|Param1|Param2}}`

> **Transformation automatique** en format standard :  
> `{{Portail|Param1|Param2}}`

> **Gestion des doublons** et casse ignorée

> **Ajout automatique** du portail au-dessus de la première catégorie si aucun portail n’est présent

> **Pause configurable** entre chaque modification

> **Pause / Reprise** et possibilité d’arrêt en temps réel

> **Journaux en direct** pour suivre le traitement

## Installation
### Sur Vikidia
> Copiez `importScript('Utilisateur :SaviBot/JS/BandeauxPortailsBOT.js');` dans le common.js de votre Bot.
### Sur un autre wiki 
 > Copiez `mw.loader.load('/index.php?title=Utilisateur:SaviBot/JS/BandeauxPortailsBOT.js&action=raw&ctype=text/javascript');` dans le common.js de votre Bot.

## Utilisation
Pour lancer le dashboard ouvrez `Special:Blankpage/BandeauxPortailsBOT`

### Paramètres

| **Paramètre** | **Description** | **Exemple** |
|---------------|-----------------|-------------|
| Catégorie     | Catégorie dont les pages seront traitées | `Histoire` |
| Portail       | Portail à ajouter | `France` |
| Pause (ms)    | Pause entre chaque modification en millisecondes | `55000` si vous n’avez pas le droit `bot` |

---
## Aperçu
![Screenshot_20260205-100456](https://github.com/user-attachments/assets/f044c70d-ae03-4881-9084-ff39ff0be23f)

## Notes importantes
- Plus la pause est longue, plus vous évitez de surcharger le serveur.  
- Aucun doublon ne sera ajouté, la casse est ignorée.  
- ⚠️ Le script effectue des modifications réelles, utilisez-le avec prudence.

[Poser des questions](mailto:saviplus.fr@gmail.com)