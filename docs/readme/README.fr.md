<p align="center"><a href="https://flashnas.tech/fr/#overview"><img src="https://flashnas.tech/media/product/banner.png" alt="FlashNAS — Small on purpose. Fast by design." width="100%"></a></p>

<p align="center"><a href="https://flashnas.tech/fr/#overview">▶ Voir la présentation de FlashNAS (1:30)</a></p>

<h1 align="center">FlashNAS Releases</h1>

FlashNAS est un logiciel de NAS pour la maison. Installez-le sur votre ordinateur et choisissez un dossier sur votre disque. Chacun peut alors y sauvegarder les photos et vidéos de son iPhone ou téléphone Android via le Wi-Fi de la maison, sans boîtier NAS ni compte cloud.

<p align="center"><strong><a href="https://github.com/flashnas-tech/flashnas-releases/releases">Releases</a></strong> &nbsp;·&nbsp; <a href="https://flashnas.tech/fr/#walkthrough">Guides illustrés</a> &nbsp;·&nbsp; <a href="#development">Compilation rapide</a> &nbsp;·&nbsp; <a href="https://flashnas.tech/fr/">Site web</a> &nbsp;·&nbsp; <a href="https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE">Mobile · AGPLv3</a> &nbsp;·&nbsp; <a href="https://github.com/flashnas-tech/flashnas-mobile/blob/main/THIRD-PARTY.md">Composants tiers</a></p>

<p align="center"><a href="../../README.md">English</a> · <a href="README.zh-Hans.md">简体中文</a> · <a href="README.zh-Hant.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.de.md">Deutsch</a> · <strong>Français</strong> · <a href="README.es.md">Español</a> · <a href="README.it.md">Italiano</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.nl.md">Nederlands</a> · <a href="README.pl.md">Polski</a> · <a href="README.sv.md">Svenska</a> · <a href="README.ru.md">Русский</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.uk.md">Українська</a></p>

> **[Compiler FlashNAS à partir des sources](https://github.com/flashnas-tech/flashnas-mobile/blob/main/client/README.md)**
>
> FlashNAS Mobile · [AGPL-3.0-only](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE) · [Licence commerciale](https://github.com/flashnas-tech/flashnas-mobile/blob/main/COMMERCIAL.md)

<p align="center"><a href="#first-photo">Votre première photo sur le disque</a> · <a href="#features">Fonctionnalités</a> · <a href="#install">Installation et mises à jour</a> · <a href="#map">Plan du dépôt</a> · <a href="#community">Communauté et retours</a></p>

<a name="first-photo"></a>

## Où va votre première photo ?

1. **Installer sur l’ordinateur** Sous Windows, choisissez x64. Sur un Mac avec puce Apple, ouvrez le DMG et glissez l’app dans Applications. Pour un nouveau système, choisissez un dossier système vide et attendez le démarrage du service. La destination des photos se choisit ensuite sur le téléphone.
2. **Scanner le bon code** Sans l’app, choisissez « QR de téléchargement » sur le Mac et scannez avec l’appareil photo du téléphone. Après installation, connectez les deux appareils au même réseau. Sur le Mac, affichez « Code de connexion ». Dans FlashNAS APP, choisissez « Scanner le code QR » et scannez ce code. Créez le premier compte administrateur et son dossier personnel ou connectez-vous.
3. **Sauvegarder un album** Dans « Moi → Sauvegarde d'album », autorisez l’accès, choisissez les albums et la destination, puis touchez « Sauvegarder maintenant ». Ouvrez ensuite l’original dans le Finder ou l’Explorateur.

<p align="center"><a href="https://flashnas.tech/media/product/finder.webp"><img src="https://flashnas.tech/media/product/finder.webp" alt="Le fichier IMG_0428.jpg et ses informations dans le Finder." width="100%"></a></p>

> **Et si je supprime une photo sur mon iPhone ?**
>
> Une fois la sauvegarde terminée, effacer une photo de l’album de l’iPhone laisse sa copie dans le dossier de sauvegarde du NAS.

[Où vont les photos ?](https://flashnas.tech/fr/#get-photo) · [Configurer le NAS](https://flashnas.tech/help/server-desktop/fr/) · [Guide mobile](https://flashnas.tech/help/mobile-client/fr/)

<a name="features"></a>

## Fonctionnalités

**Small on purpose. Fast by design.** Stockez vos fichiers sur l’ordinateur de la maison et gérez-les depuis l’app mobile sans publicité. Une application web est en développement. Vos données restent sur votre disque. FlashNAS n’exploite ni stockage cloud ni relais de fichiers, ce qui permet de se passer d’abonnement.

✓ Pris en charge · △ Sous conditions · [Fonctionnalités et téléchargements](https://flashnas.tech/fr/download/#features)

| Fonctions du serveur NAS | Windows | macOS | Linux |
| --- | :---: | :---: | :---: |
| Serveur NAS | ✓ | ✓ | ✓ |
| Réception des sauvegardes photo et vidéo | ✓ | ✓ | ✓ |
| Stockage des albums et fichiers | ✓ | ✓ | ✓ |
| Indexation en texte intégral | ✓ | ✓ | ✓ |
| Synchronisation de fichiers | ✓ | ✓ | ✓ |
| Comptes multiples et partage familial | ✓ | ✓ | ✓ |
| SMB / WebDAV | △ | ✓ | ✓ |
| Exécution des téléchargements à distance | ✓ | ✓ | ✓ |
| Vidéo en direct et enregistrement | ✓ | ✓ | ✓ |
| Accès à distance / P2P direct | △ | △ | △ |

| Fonctions de l’app | Android | iOS |
| --- | :---: | :---: |
| Sauvegarde automatique des photos et vidéos | ✓ | △ |
| Gestion des albums | ✓ | ✓ |
| Vitesse de lecture et compatibilité vidéo | ✓ | ✓ |
| Gestion des fichiers | ✓ | ✓ |
| Recherche en texte intégral | ✓ | ✓ |
| Consultation hors ligne | ✓ | ✓ |
| Synchronisation de fichiers | ✓ | △ |
| Comptes multiples et partage familial | ✓ | ✓ |
| Accès à plusieurs NAS et comptes | ✓ | ✓ |
| Lancement de téléchargements sur le NAS | ✓ | ✓ |
| Vue en direct et lecture des enregistrements | ✓ | ✓ |
| Accès à distance / P2P direct | △ | △ |

**Des photos et vidéos faciles à lire** Lisez les Motion Photos d’Android sur iPhone et les Live Photos d’iPhone sur Android. Réglez la vitesse de lecture. FlashNAS adapte la vidéo à votre appareil pour une lecture plus fluide. Un geste suffit pour transformer le dossier ouvert en album.

**△ Sauvegarde et synchronisation sur iPhone** iOS planifie les sauvegardes en arrière-plan. La synchronisation des fichiers s’interrompt en arrière-plan et reprend à la réouverture de l’app. Sur les deux plateformes, autorisez la lecture et l’écriture dans les dossiers à synchroniser.

**△ Partage de fichiers Windows** Si le partage de fichiers Windows utilise le port 445, le service SMB de FlashNAS est indisponible. WebDAV reste accessible.

<a name="remote"></a>

### △ Accès à distance · Application officielle

L’app essaie d’abord le réseau local, puis Tailcat s’il est activé. Tailcat privilégie le P2P direct et peut relayer le trafic chiffré via un serveur DERP public. Au besoin, l’app bascule automatiquement vers les autres connexions configurées. Gardez le NAS en ligne. Une fois le P2P activé par un administrateur, connectez-vous une fois au Wi-Fi de la maison ou importez un code de connexion complet de source fiable. En IPv6 direct, les deux réseaux doivent pouvoir communiquer.

**Autres connexions** Choisissez ZeroNews, ngrok ou Cloudflare Tunnel. L’offre gratuite de ngrok inclut 1 GB de trafic sortant par mois. Cloudflare Tunnel nécessite un domaine que vous gérez dans Cloudflare. Utilisez votre propre compte ou jeton. Les tarifs et conditions du prestataire s’appliquent.

[Tailcat](https://github.com/tailscale/tailcat) · [ZeroNews](https://docs.zeronews.cc/faq/subscription/plan) · [ngrok](https://ngrok.com/docs/pricing-limits/free-plan-limits/) · [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/get-started/)

### Plusieurs appareils et consultation hors ligne

Connectez plusieurs NAS et changez de compte sur chacun. Hors ligne, consultez les aperçus en cache sur le téléphone pour le compte actif. Téléchargez les originaux à l’avance.

**Rechercher dans les documents** La recherche couvre les fichiers DOCX, XLSX, PPTX, TXT et les PDF non chiffrés dont le texte est sélectionnable.

**Partage et synchronisation** Accordez à vos proches l’accès aux dossiers partagés via leurs comptes NAS. FlashNAS ne crée pas de liens publics et ne conserve pas d’historique des versions. La synchronisation fonctionne entre téléphone et NAS. La synchronisation directe entre deux NAS est actuellement indisponible.

**Choisissez un dossier sur le téléphone et un sur le NAS. Les modifications et les suppressions se synchronisent dans les deux sens.**

<details>
<summary><strong>Emplacement des photos · Condition de sauvegarde</strong></summary>

- **Et les prochaines photos ?** Activez « Sauvegarde automatique ». Le transfert démarre quand le téléphone autorise l’exécution de l’app et que les critères de Wi-Fi ou de charge sont remplis. Un ordinateur éteint ou en veille ne reçoit rien.
- Sur la page, vérifier le nombre terminé et total, ou cliquer sur "Enregistrements de sauvegarde" en haut à droite pour consulter les tâches spécifiques. Pour mettre en pause, cliquer sur "Mettre en pause", puis cliquer sur "Reprendre" après la pause.

<p align="center"><a href="https://flashnas.tech/media/product/ios-backup.webp"><img src="https://flashnas.tech/media/product/ios-backup.webp" alt="Destination · Interface en anglais" width="44%"></a> &nbsp; <a href="https://flashnas.tech/media/product/android-backup.webp"><img src="https://flashnas.tech/media/product/android-backup.webp" alt="Albums et Wi-Fi · Interface en chinois" width="44%"></a></p>

Destination · Interface en anglais · Albums et Wi-Fi · Interface en chinois

</details>

<details>
<summary><strong>Partage et transfert de fichiers</strong></summary>

- Ouvrez le dossier cible, puis sélectionnez le fichier via « Fichiers → Ajouter → Téléverser un fichier ». Vérifiez l’historique et ouvrez le fichier à destination.
- Télécharger sur le téléphone : maintenez un fichier appuyé dans la liste des fichiers pour entrer en mode sélection, cochez les fichiers nécessaires et cliquez sur "Télécharger". Une fois la téléchargement terminé sur Android, vous pouvez le trouver dans la section "Télécharger" de votre application de gestion de fichiers ; lorsque le système demande de choisir un emplacement de sauvegarde, suivez les instructions.
- Cliquez sur l'icône de transfert en haut de la page des fichiers, ou ouvrez "Moi → Enregistrements de tâche" pour consulter l'avancement et le résultat de chaque fichier. Les tâches en pause peuvent être reprises, les tâches échouées peuvent être réessayées.

</details>

<details>
<summary><strong>Partage SMB · WebDAV</strong></summary>

1. Dans le partage réseau, vérifiez que SMB est actif. Notez l’adresse de l’hôte et le nom du partage.
2. Sur Mac, appuyez sur ⌘K dans le Finder et saisissez l’adresse SMB. Sous Windows, entrez le chemin dans la barre d’adresse de l’Explorateur.
3. Connectez-vous avec votre compte NAS. Les droits de chaque personne déterminent les fichiers accessibles.

Ouvrir "Plus → Partage réseau" dans l'application mobile, trouver WebDAV et copier l'adresse complète. Assurez d'abord que le téléphone, l'ordinateur qui accède aux fichiers et le NAS sont connectés au même réseau domestique.

</details>

<details>
<summary><strong>Téléchargements à distance</strong></summary>

- Dans les téléchargements à distance du téléphone, ajoutez le lien.
- Choisissez la destination et envoyez la tâche. Quand le NAS l’accepte, vous pouvez fermer l’application. Gardez l’hôte en ligne.
- Suivez la progression, suspendez ou reprenez le transfert puis ouvrez le fichier à destination.

<p align="center"><a href="https://flashnas.tech/media/product/download-ui.webp"><img src="https://flashnas.tech/media/product/download-ui.webp" alt="Téléchargements à distance" width="60%"></a></p>

</details>

### Caméras

Regardez le direct et les enregistrements avec le son si la caméra fournit une piste audio compatible. Enregistrez en continu ou selon un planning hebdomadaire dans le dossier NAS de votre choix. Réglez la durée de conservation et la limite de stockage par caméra. Le débit et l’espace libre influent aussi sur cette durée. L’app ne propose ni interphone, ni commande PTZ, ni alerte de mouvement.

[Guide de connexion des caméras](https://flashnas.tech/fr/camera-compatibility/)

<details>
<summary><strong>Caméras</strong></summary>

- Sur le téléphone, sélectionnez la caméra, la date et l’heure. L’espace libre et le débit influent sur la durée de conservation.
- Gardez les vidéos de l’entrée dans un album dédié, à part des autres photos.

<p align="center"><a href="https://flashnas.tech/media/product/nvr-ui.webp"><img src="https://flashnas.tech/media/product/nvr-ui.webp" alt="Caméras" width="60%"></a></p>

</details>

<details>
<summary><strong>Connexion et comptes</strong></summary>

- Copiez le lien de connexion sur l'ordinateur ou obtenez-le de quelqu'un de confiance. Choisissez Coller sur l'écran de connexion du téléphone et vérifiez l'appareil affiché.
- Connectez-vous avec votre compte pour ce NAS. Si l'identité de l'appareil ne correspond pas, arrêtez-vous et vérifiez auprès du propriétaire. Ne saisissez pas votre mot de passe sur un appareil inconnu.

</details>

<a name="privacy"></a>

## Sécurité et confidentialité

Votre compte NAS suffit, sans compte cloud FlashNAS. L’assistance ne reçoit les journaux de diagnostic que si vous les envoyez.

- Après la configuration, même sans Internet ou si le site FlashNAS est indisponible, vous pouvez sauvegarder et ouvrir vos fichiers si les appareils communiquent sur le réseau local.
- Avant de libérer de la place, ouvrez l’original sur l’ordinateur. La sauvegarde laisse les photos sur le téléphone. Gardez aussi une copie indépendante des fichiers précieux.

[Confidentialité](https://flashnas.tech/fr/privacy/) · [Conditions](https://flashnas.tech/fr/terms/)

<a name="install"></a>

## Installation et mises à jour

Le programme d’installation du serveur pèse environ 16–32 MB pour Windows x64, les Mac avec puce Apple et les appareils Debian 13 ARM64 compatibles. L’app pèse environ 30 MB. Les composants requis sont téléchargés à l’installation, les autres à la demande. Gardez l’ordinateur allumé et hors veille, avec assez d’espace pour les sauvegardes et les enregistrements.

### Vérification des mises à jour

Les mises à jour Android exigent une signature compatible. Pour préserver vos données, testez votre compilation sur un appareil où FlashNAS n’est pas installé.

- **Serveur NAS** Ouvrez l'option "Plus → Mises à jour" sur l'ordinateur. Attendez que la vérification soit terminée. La page listera la version installée et les versions mises à jour disponibles. Si une mise à jour est nécessaire, attendez d'abord que les tâches de téléchargement ou de sauvegarde en cours sur le téléphone soient terminées, puis cliquez sur "Mettre à jour et redémarrer". La page affichera les progrès du téléchargement et de l'installation.
- **Android APK** Ouvrir "Moi → Paramètres → À propos" sur le téléphone, puis cliquer sur "Vérifier les mises à jour". Après avoir détecté une nouvelle version, consulter la version et les informations de mise à jour, puis cliquer sur "Télécharger la mise à jour". Attendre la fin du téléchargement.
- Si la vérification échoue, arrêtez l’installation. Pour une version installée depuis une boutique ou TestFlight, utilisez le même canal pour les mises à jour.

<a name="cost"></a>

### Serveur NAS · Essai de 30 jours · Achat unique

L’essai commence dès que l’administrateur termine la configuration. Aucun prépaiement ni prélèvement automatique. À la fin de l’essai, sans licence, vous pouvez toujours consulter, télécharger et exporter les fichiers auxquels vous avez accès. Les envois, modifications et nouvelles sauvegardes sont limités.

Chaque licence couvre un seul NAS à la fois. Vous pouvez utiliser la version achetée aussi longtemps que vous le souhaitez. Votre NAS vérifie le certificat hors ligne. Si vous le perdez, vous pouvez le récupérer par e-mail.

[Tarifs et essai](https://flashnas.tech/fr/pricing/) · [Conditions](https://flashnas.tech/fr/terms/)

<a name="why"></a>

## Pourquoi avoir créé FlashNAS ?

Nous avons créé FlashNAS pour utiliser l’ordinateur et les disques que nous avions à la maison.

Sur nos disques, il restait de la place pour les documents, les photos et les vidéos.

Installez l’application et choisissez un dossier. Continuez à utiliser votre ordinateur sans formater le disque, changer de système ni configurer de conteneur.

<p align="center"><a href="https://flashnas.tech/media/crew/first-light.mp4?v=502865fbe41d"><img src="https://flashnas.tech/media/crew/first-light.webp" alt="Voir le film" width="52%"></a><br>
<a href="https://flashnas.tech/media/crew/first-light.mp4?v=502865fbe41d">Voir le film</a> &nbsp;·&nbsp; <a href="https://flashnas.tech/fr/#walkthrough">Guides illustrés · 6</a></p>

<a name="compare"></a>

## Où conserver vos fichiers en famille ?

|  | NAS dédié | Stockage cloud | FlashNAS |
| --- | --- | --- | --- |
| Matériel | Boîtier et disques dédiés | Espace fourni par le prestataire | Votre ordinateur et votre disque |
| Installation | Configurer l’appareil | Se connecter au service | Installer l’application et choisir un dossier |
| Emplacement | Disques du NAS | Serveurs du prestataire | Dossier sur votre disque |
| Frais courants | Électricité, disques et options | Selon la formule | Électricité et disques, sans abonnement FlashNAS |

FlashNAS est conçu pour le stockage au quotidien. Gardez vos outils habituels pour gérer les machines virtuelles, les conteneurs et le RAID.

<a name="community"></a>

## Communauté et retours

Sur votre téléphone, ouvrez « Moi → Nous contacter ». Précisez quand le problème est survenu, ce que vous avez fait et le message affiché, par exemple à quelle photo la sauvegarde s’est arrêtée.

Ne publiez ni codes de connexion, ni journaux bruts, ni photos personnelles. Signalez les problèmes de sécurité en privé sur le site.

[Signaler un problème de sécurité](https://github.com/flashnas-tech/flashnas-mobile/blob/main/SECURITY.md)

<p><a href="https://flashnas.tech/fr/support/">Assistance</a> &nbsp;·&nbsp; <a href="https://www.reddit.com/user/FlashNAS/">Reddit</a> &nbsp;·&nbsp; <a href="https://www.youtube.com/@FlashNAS">YouTube</a> &nbsp;·&nbsp; <a href="https://x.com/FlashNASTech">X</a></p>

<a name="partners"></a>

### Partenariats et composants tiers

Multimédia (FFmpeg) · Synchronisation (Syncthing) · Téléchargements (Gopeed) · Caméras (go2rtc)

[Assistance](https://flashnas.tech/fr/support/) · [Logiciels libres](https://flashnas.tech/fr/licenses/) · [Composants tiers](https://github.com/flashnas-tech/flashnas-mobile/blob/main/THIRD-PARTY.md)

<a name="development"></a>

## Compiler FlashNAS à partir des sources

[FlashNAS Mobile · Android / iOS](https://github.com/flashnas-tech/flashnas-mobile/blob/main/client/README.md)

<a name="map"></a>

## Plan du dépôt

[GitHub Releases](https://github.com/flashnas-tech/flashnas-releases/releases) · [FlashNAS Mobile](https://github.com/flashnas-tech/flashnas-mobile/blob/main/README.md)

<a name="license"></a>

## FlashNAS Mobile · License · Licence

**Code FlashNAS** [GNU Affero General Public License v3.0 (AGPL-3.0-only)](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE)

Vous pouvez utiliser, modifier et distribuer le code propre à FlashNAS Mobile, y compris à des fins commerciales. En cas de distribution, fournissez le code source correspondant selon la licence. Si votre version modifiée permet des interactions par réseau, proposez clairement à tous les utilisateurs qui interagissent avec elle à distance un accès gratuit au code source correspondant.

**[Licence commerciale](https://github.com/flashnas-tech/flashnas-mobile/blob/main/COMMERCIAL.md)** L’AGPL autorise l’usage commercial. Contactez-nous si votre intégration propriétaire, préinstallation ou distribution OEM nécessite d’autres conditions.

**[Politique de marque](https://github.com/flashnas-tech/flashnas-mobile/blob/main/TRADEMARK.md)** La politique de marque régit l’utilisation du nom et du logo de FlashNAS. Les composants tiers conservent leur licence.

[Licence du code source](https://github.com/flashnas-tech/flashnas-mobile/blob/main/LICENSE) · [Composants tiers](https://github.com/flashnas-tech/flashnas-mobile/blob/main/THIRD-PARTY.md) · [Contribuer](https://github.com/flashnas-tech/flashnas-mobile/blob/main/CONTRIBUTING.md) · [Accord de contribution](https://github.com/flashnas-tech/flashnas-mobile/blob/main/CLA.md) · [Signaler un problème de sécurité](https://github.com/flashnas-tech/flashnas-mobile/blob/main/SECURITY.md)
