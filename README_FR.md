# Assistant d’installation de ChatGPT pour Chrome

**Langues :** [English](README.md) | [Русский](README_RU.md) | [Deutsch](README_DE.md) | [Español](README_ES.md) | [Français](README_FR.md) | [简体中文](README_ZH.md)

Un utilitaire simple pour Windows qui peut aider à installer l’extension officielle ChatGPT dans Google Chrome lorsque la procédure d’installation habituelle ne fonctionne pas.

## Fonctionnement

L’utilitaire utilise une entrée du Registre Windows pour enregistrer l’extension officielle ChatGPT pour Chrome via le mécanisme d’installation externe des extensions Chrome.

Le fichier `.reg` fourni ajoute la valeur chaîne `update_url`, dont la valeur est `https://clients2.google.com/service/update2/crx`, sous la clé :

`HKEY_CURRENT_USER\Software\Google\Chrome\Extensions\hehggadaopoacecdllhhajmbjkdcmajg`

Il ne contient aucune extension modifiée ou reconditionnée.

## Prérequis

- Windows
- Google Chrome
- Connexion Internet

## Versions testées

- Système d’exploitation : Windows 11
- Navigateur : Google Chrome
- Résultat : Installation et tests réussis par l’auteur du projet.

## Installation

1. [Téléchargez la dernière archive ZIP](https://github.com/umt1917/chatgpt-chrome-install-helper/releases/latest/download/ChatGPT_Chrome_install_helper.zip).
2. Extrayez l’archive.
3. Examinez le fichier `.reg` avant de l’exécuter.
4. Exécutez le fichier du Registre et approuvez la demande de confirmation de Windows.
5. Redémarrez Google Chrome si nécessaire.
6. Vérifiez si l’extension officielle ChatGPT apparaît dans Chrome.

Le comportement de l’installation peut varier selon les stratégies de Chrome et de Windows.

## Sécurité

- Le fichier du Registre ajoute la valeur chaîne `update_url` (`https://clients2.google.com/service/update2/crx`) sous la clé :
  `HKEY_CURRENT_USER\Software\Google\Chrome\Extensions\hehggadaopoacecdllhhajmbjkdcmajg`
- Examinez toujours le fichier `.reg` avant de l’exécuter.
- L’extension est obtenue via le mécanisme de mise à jour des extensions de Google.
- N’exécutez jamais de fichiers modifiés provenant de sources non fiables.
- Consultez [SECURITY.md](SECURITY.md) pour obtenir des conseils supplémentaires sur les précautions à prendre.

## Avertissement

Il s’agit d’un projet communautaire non officiel. Il n’est ni affilié à OpenAI ou Google, ni approuvé ou soutenu par ces entreprises.

Utilisez-le à vos propres risques. L’auteur n’est pas responsable des problèmes causés par la modification du Registre Windows.

## Licence

Licence MIT. Voir [LICENSE](LICENSE).
