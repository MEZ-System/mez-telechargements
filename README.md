# MEZ Studio et MEZ SimECU, version d'essai

*[English below](#english)*

MEZ Studio sert à régler un calculateur moteur : cartographies, richesse, turbo, stratégies, lecture des logs. MEZ SimECU est un moteur virtuel. Ensemble, ils permettent de créer une carto, de l'envoyer, de rouler et de la corriger **sans voiture ni calculateur**.

> **Version d'essai, moteur virtuel seulement.** L'envoi vers un vrai calculateur est fermé. Rien n'est encore validé sur un vrai calculateur ni sur un vrai moteur. Ne recopiez pas ces réglages dans une voiture. Logiciel inachevé, proposé pour la durée des essais et non conforme au règlement (UE) 2024/2847.

![MEZ Studio, table de remplissage](images/studio-cartographies.jpg)

| MEZ SimECU, le moteur virtuel | AutoTune dans MEZ Studio |
|---|---|
| ![MEZ SimECU, conduite du moteur virtuel](images/simecu-simuler.jpg) | ![AutoTune en direct avec le moteur virtuel](images/studio-autotune-direct.jpg) |

## Télécharger

Il faut un PC sous Windows 10 ou 11, 64 bits. Aucun compte n'est nécessaire.

1. Ouvrez la [dernière version](https://github.com/mez-system/mez-telechargements/releases/latest).
2. Téléchargez les deux fichiers `MEZ_Studio_Setup_….exe` et `MEZ_SimECU_Setup_….exe`.
3. Lancez-les l'un après l'autre.

### Windows affiche un avertissement

Les installateurs n'ont pas encore de certificat de signature. Windows peut donc afficher « Windows a protégé votre ordinateur ».

1. Vérifiez que le fichier vient bien de cette page.
2. Cliquez sur **Informations complémentaires**, puis sur **Exécuter quand même**.

Si Windows 11 bloque le fichier sans proposer ce choix, le « Contrôle intelligent des applications » est actif. Ne le désactivez pas pour nous : essayez sur un autre PC, ou attendez une version signée.

Pour contrôler un fichier, comparez son empreinte à celle de `SHA256SUMS.txt`, dans la même version. Dans PowerShell : `Get-FileHash .\nom-du-fichier.exe`

## Premier essai, environ 30 minutes

**Pour regarder d'abord :** dans Studio, page « Rouler au plus vite », cliquez sur **Ouvrir l'exemple**. Il contient un moteur virtuel, sa carto et un roulage.

**Pour essayer vous-même :**

1. Ouvrez SimECU, puis Studio, et connectez Studio au moteur virtuel.
2. Dans Studio, suivez « Rouler au plus vite » : choisissez votre moteur, créez la carto de départ et envoyez-la.
3. Dans SimECU, conduisez. Enregistrez un log dans Studio, puis essayez AutoTune.

Les tutoriels sont dans le menu Démarrer, dossiers « MEZ Studio » et « MEZ SimECU ».

## Donner votre avis

Dites-nous ce qui bloque, ce qui manque et ce qui n'est pas clair.

- **Avec un compte GitHub** : [écrire un retour](https://github.com/mez-system/mez-telechargements/issues/new/choose). Il est public.
- **Sans compte** : [formulaire du site](https://mez-system.fr/idees.html), ou e-mail à mezecu.contact@gmail.com. Votre message reste privé.

Pour un problème sur une carto, ouvrez dans Studio **Aide › Demander de l'aide** et envoyez le fichier `.mezaide` à mezecu.contact@gmail.com. Ne le publiez pas. Il contient votre carto, vos réglages et, si vous le choisissez, un log. Studio ne l'envoie jamais tout seul.

## Vos données

Les logiciels n'envoient ni vos projets, ni vos logs, ni statistiques. Le détail est dans les [conditions d'essai](CONDITIONS-ESSAI.txt).

## Éditeur

MEZ est édité par un particulier, à titre non professionnel. Site : [mez-system.fr](https://mez-system.fr). Éditeur : [mentions légales](https://mez-system.fr/mentions-legales.html).

Page hébergée par GitHub, Inc., 88 Colin P. Kelly Jr. Street, San Francisco, CA 94107, États-Unis.

---

## English

MEZ Studio tunes an engine ECU: maps, fuelling, boost, strategies and log review. MEZ SimECU is a virtual engine. Together they let you build a map, send it, drive and correct it **without a car or an ECU**.

> **Trial version, virtual engine only.** Sending to a real ECU is disabled. Nothing has been validated on a real ECU or engine yet. Do not copy these settings into a car. Unfinished software, offered for the testing period only and not compliant with Regulation (EU) 2024/2847.

**Download.** You need 64-bit Windows 10 or 11. Get both `.exe` files from the [latest release](https://github.com/mez-system/mez-telechargements/releases/latest) and run them. The installers are in French; the apps can be switched to English on the Help page.

**Windows warning.** The installers are not code-signed yet. If you see "Windows protected your PC", check that the file came from this page, then choose **More info** and **Run anyway**. If Smart App Control blocks the file, do not turn it off for us: use another PC or wait for a signed version.

**Feedback.** [Open an issue](https://github.com/mez-system/mez-telechargements/issues/new/choose) (public), or write to mezecu.contact@gmail.com (private). MEZ is run by a private individual, on a non-professional basis: [mez-system.fr](https://mez-system.fr).
