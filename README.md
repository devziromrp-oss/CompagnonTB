# Compagnon Terrain Builder

Outil Windows qui accompagne **Terrain Builder** (Arma 3) pour les mappeurs : sélection précise des objets superposés,
aperçu 3D, affichage de plusieurs `mission.sqm` sur la carte, comparaison mission / carte, et export du WRP et des routes
sans Terrain Builder (en essai).

Il travaille **en lecture seule** : il ne modifie jamais ton projet Terrain Builder.

## Télécharger

➡️ **[Télécharger la dernière version](../../releases/latest)** puis lance **`CompagnonTB-win-Setup.exe`**.

- Installation dans ton profil Windows, sans droits administrateur.
- Ensuite, le Compagnon **se met à jour tout seul** : il te prévient quand une nouvelle version est disponible
  (bouton « Mises à jour » en haut à droite). Pas besoin de compte GitHub.
- Tes réglages et tes exports sont conservés à chaque mise à jour.

Windows peut afficher « Windows a protégé votre ordinateur » si l'installateur n'est pas signé :
clique **Informations complémentaires**, puis **Exécuter quand même**.

## Versions

| Canal | Pour qui | Où |
|---|---|---|
| Stable | tout le monde (par défaut) | Releases normales |
| Beta | volontaires, versions de test | Releases marquées *Pre-release* |

Le canal se choisit dans la fenêtre « Mises à jour » de l'application.

## Vérifier un téléchargement

Chaque version contient `SHA256SUMS.txt`. Dans PowerShell :

```powershell
Get-FileHash .\CompagnonTB-win-Setup.exe -Algorithm SHA256
```

La valeur doit être identique à celle du fichier. L'application vérifie elle-même chaque mise à jour avant de l'installer.

## Licence

© devziromrp-oss. Tous droits réservés. Logiciel propriétaire : ce dépôt ne contient que les fichiers d'installation.
Aucune licence de réutilisation, de modification ou de redistribution n'est accordée.
