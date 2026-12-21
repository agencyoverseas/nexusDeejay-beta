# nexusDeejay Bêta

**nexusDeejay by NexusAI Agency** prépare tes sets à côté de Serato DJ Pro. Il analyse tes morceaux (BPM, entrée et sortie de la batterie, break, drop, énergie) et te propose des cue points et des boucles. Tu valides chaque cue sur la waveform avant qu'il soit écrit.

Version bêta gratuite, sans clé de licence. Merci de tester !

## Télécharger

Page de la dernière version : **https://github.com/agencyoverseas/nexusDeejay-beta/releases/latest**

| Ton ordinateur | Fichier à prendre |
| --- | --- |
| Windows 10 ou 11 (64 bits) | `nexusDeejay-Beta_..._Windows-x64-setup.exe` |
| Mac Apple Silicon (M1, M2, M3, M4…) | `nexusDeejay-Beta_..._Mac-Apple-Silicon.dmg` |
| Mac Intel | `nexusDeejay-Beta_..._Mac-Intel.dmg` |

Pour savoir quel Mac tu as : menu Pomme > « À propos de ce Mac ». « Puce Apple M… » = Apple Silicon, « Processeur Intel » = Intel.

## Comment installer

### Windows

1. Télécharge le fichier `.exe` et double-clique dessus.
2. Windows affiche « Windows a protégé votre ordinateur » (SmartScreen). C'est normal : la bêta n'est pas encore signée par un certificat payant.
   Clique sur **Informations complémentaires**, puis sur **Exécuter quand même**.
3. Suis l'installateur (pas besoin de droits administrateur). nexusDeejay s'ouvre ensuite tout seul.

### Mac

1. Télécharge le fichier `.dmg` qui correspond à ton Mac et ouvre-le.
2. Glisse **nexusDeejay Bêta** dans le dossier **Applications**.
3. La première fois, macOS refuse de l'ouvrir (app non signée par Apple). Deux façons de passer :
   - dans Applications, **clic droit** (ou Ctrl + clic) sur nexusDeejay Bêta > **Ouvrir**, puis **Ouvrir** dans la fenêtre qui s'affiche ;
   - ou : **Réglages Système > Confidentialité et sécurité**, tout en bas, à côté de « nexusDeejay Bêta a été bloqué », clique sur **Ouvrir quand même**.
4. Ensuite, elle s'ouvre normalement.

Sur Mac, le **mode précis** (séparation de la batterie) marche sur les Mac Apple Silicon avec macOS 14 ou plus récent. Sur les Mac Intel, il n'est pas disponible (PyTorch ne fournit plus de version pour Intel) : l'analyse rapide fonctionne normalement.

## Premier lancement

Un assistant de deux minutes te demande :

1. ton dossier **_Serato_** (trouvé tout seul la plupart du temps) ;
2. un **dossier de test** : copie dedans 5 à 10 morceaux (des copies, pas tes originaux). Au départ, l'app n'écrit que là ;
3. les **dossiers surveillés** où arrivent tes nouveaux sons (facultatif) ;
4. démarrage avec l'ordinateur et mini-fenêtre.

Puis une visite guidée te montre chaque onglet (relançable depuis l'onglet **Aide**).

## Ce que l'app ne fait jamais

- Elle ne supprime aucun fichier audio.
- Elle n'écrit rien dans le dossier `_Serato_` pendant que Serato tourne.
- Elle ne touche ni à tes propres cues ni à tes crates.
- Les tags Serato sont sauvegardés avant chaque écriture ; le bouton **Restaurer…** les remet à l'identique.
- Écrire dans ta vraie bibliothèque est une option que tu actives toi-même (Réglages), avec un avertissement.

## Mises à jour

- **Windows** : l'app vérifie toute seule et propose « Installer » dans le bandeau en haut.
- **Mac** : télécharge la nouvelle version sur cette page et remplace l'ancienne dans Applications (tes réglages sont gardés).

La bêta s'arrête 60 jours après la date de fabrication de ta version ; chaque mise à jour prolonge l'essai.

## Un problème, une idée ?

Dans l'app : onglet **Aide > Envoyer un retour**. Le message part avec la version, ton système, ta version de Serato et les dernières erreurs, jamais ta musique ni tes données perso.

Ou par e-mail : hello@nexusai-agency.fr

## Licences

Code source de nexusDeejay non publié. Composants tiers : voir [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md). Les sources de FFmpeg (LGPL) et la recette de compilation sont jointes à chaque version. Le code source du moteur (qui utilise mutagen, GPL) est fourni sur simple demande à hello@nexusai-agency.fr.

Serato et Serato DJ Pro sont des marques de Serato Limited. nexusDeejay est un outil indépendant, ni affilié ni approuvé par Serato.

---

Produced by NexusAI Agency · © 2026
