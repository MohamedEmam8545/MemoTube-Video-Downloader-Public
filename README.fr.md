<div align="center">

[العربية](README.md) · [English](README.en.md) · **Français**

# 🎬 MemoTube

### Téléchargeur de vidéo et audio pour Android — recherche rapide, téléchargements intelligents, lecteur intégré

[![Release](https://img.shields.io/github/v/release/MohamedEmam8545/MemoTube-Video-Downloader-Public?label=Release&color=F43F5E)](../../releases/latest)
[![Downloads](https://img.shields.io/github/downloads/MohamedEmam8545/MemoTube-Video-Downloader-Public/total?color=0EA5E9)](../../releases)
![Platform](https://img.shields.io/badge/Android-7.0%2B-3DDC84?logo=android&logoColor=white)
![ABI](https://img.shields.io/badge/ABI-arm64--v8a-8B5CF6)
![Languages](https://img.shields.io/badge/Languages-AR%20%7C%20EN%20%7C%20FR-F59E0B)
[![License](https://img.shields.io/badge/License-MIT-22C55E)](LICENSE)

**Conçu et développé par Mohamed Emam**

[⬇️ Télécharger la dernière version](../../releases/latest) · [🐞 Signaler un problème](../../issues)

</div>

---

## ✨ À propos

**MemoTube** est une application Android gratuite pour rechercher et télécharger des vidéos et de l’audio depuis **YouTube, Facebook, Instagram, TikTok, X, Reddit, Pinterest, Twitch, Dailymotion, Vimeo, Snapchat, SoundCloud** et plus de 1000 autres sites pris en charge par yt-dlp, ainsi que les **statuts WhatsApp**.

> ⚠️ **Avertissement :** ne téléchargez que ce que vous avez le droit de télécharger et respectez les conditions de chaque plateforme et le droit d’auteur. Vous êtes responsable de votre usage.

---

## 📸 Captures d’écran

<table>
<tr>
<td align="center"><img src="docs/screenshots/home.jpg" width="220"><br><sub>🏠 الشاشة الرئيسية</sub></td>
<td align="center"><img src="docs/screenshots/search.jpg" width="220"><br><sub>🔎 البحث في YouTube</sub></td>
<td align="center"><img src="docs/screenshots/soundcloud.jpg" width="220"><br><sub>🎵 البحث في SoundCloud</sub></td>
</tr>
<tr>
<td align="center"><img src="docs/screenshots/lists.jpg" width="220"><br><sub>📃 نتائج القوائم</sub></td>
<td align="center"><img src="docs/screenshots/playlist.jpg" width="220"><br><sub>☑️ اختيار ملفات القائمة</sub></td>
<td align="center"><img src="docs/screenshots/quality.jpg" width="220"><br><sub>🎚️ اختيار الجودة</sub></td>
</tr>
<tr>
<td align="center"><img src="docs/screenshots/google.jpg" width="220"><br><sub>🌐 بحث Google لكل المنصات</sub></td>
<td align="center"><img src="docs/screenshots/browse.jpg" width="220"><br><sub>📘 نتائج فيديو داخل المتصفح</sub></td>
<td align="center"><img src="docs/screenshots/youtube.jpg" width="220"><br><sub>▶️ تبويب YouTube</sub></td>
</tr>
<tr>
<td align="center"><img src="docs/screenshots/favorites.jpg" width="220"><br><sub>⭐ المفضلة</sub></td>
<td align="center"><img src="docs/screenshots/platforms.jpg" width="220"><br><sub>🧩 المنصات المدعومة</sub></td>
<td align="center"><img src="docs/screenshots/settings.jpg" width="220"><br><sub>⚙️ الإعدادات</sub></td>
</tr>
</table>

---

## 🚀 Fonctionnalités

### 🔎 Recherche
- Recherche directe sur **YouTube** et **SoundCloud**, un onglet **Listes** pour les playlists, et la **date de publication** sur chaque résultat.
- Recherche **Google** avec filtres par plateforme (TikTok, Facebook, Instagram, X…) sur les résultats vidéo.
- L’onglet **YouTube** affiche d’abord le contenu égyptien, puis arabe, puis international.
- **Afficher plus** charge d’autres résultats sans ralentir l’écran.
- Les liens sont détectés dans le presse-papiers à l’ouverture, et vous pouvez télécharger depuis n’importe quelle application via **Partager**.

### ⬇️ Téléchargement
- Qualités : **M4A, MP3 (128/192/320) et MP4 de 144p à 1080p**, avec des tailles approximatives avant le téléchargement.
- **✂️ Téléchargement partiel :** choisissez un début et une fin.
- **Pause et reprise** par fichier ou par playlist ; les tâches survivent à la fermeture de l’application.
- Étapes claires : **préparation du lien → téléchargement (progression et vitesse réelles) → finalisation**.
- Téléchargement multi-connexions (**aria2c**) quand il est pris en charge, pochette et tags MP3 automatiques.
- Après la fin : format, taille réelle et qualité, et une ligne **⏱** avec la durée de chaque étape.
- **Publications photo TikTok :** conversion en vidéo (photos + son) _(expérimental)_.

### 📃 Playlists
- Téléchargez une playlist entière ou des éléments choisis, enregistrés avec numérotation.
- **Anti-doublons :** ignore ce qui a déjà été téléchargé, même après effacement de l’historique.
- **🔄 Chercher du nouveau** et **🔔 S’abonner :** notification quand de nouvelles vidéos apparaissent.
- **▶ Tout lire**, ou touchez un élément pour le lire.
- **📤 Partager** ou **🗑 supprimer** n’importe quel fichier téléchargé depuis l’application.

### ▶️ Lecteur intégré
- **Audio :** barre de progression, précédent/suivant, aléatoire et répétition, **lecture en arrière-plan** avec commandes dans la notification.
- **Vidéo (style MX Player) :** gestes pour avancer, le volume et la luminosité, double appui pour sauter 10 s, verrouillage de l’écran, zoom.
- **Vitesse** 0,5x–2x, **🎧 audio seul** depuis n’importe quelle vidéo, et **image dans l’image** automatique : une nouvelle vidéo lancée pendant la fenêtre flottante s’y lit au lieu d’ouvrir un second lecteur.
- **Pause automatique** lors d’un appel ou quand une autre application joue du son ; reprenez quand vous voulez.

### 🗂️ Organisation et réglages
- Enregistrement dans `Download/MemoTube/Sound` et `Download/MemoTube/Video` (ou un dossier de votre choix).
- **Statuts WhatsApp** (normal et Business) : enregistrer et regarder.
- Favoris avec catégories modifiables ; supprimez une entrée ou tout l’historique.
- Thèmes **MemoTube 1**, **MemoTube 2** et **Black**, modes sombre et clair.
- Interface en **arabe, anglais et français**, choisie au premier lancement.
- Deux profils prêts à l’emploi : **Recommandé** et **Par défaut**.
- Diagnostics : test du moteur et test du flux direct.

---

## 📲 Installation et mise à jour

1. Téléchargez `MemoTube-vXXXX.apk` depuis [**Releases**](../../releases/latest).
2. Autorisez **« Installer des applications inconnues »** pour l’application utilisée (navigateur ou gestionnaire de fichiers).
3. Installez. Pour mettre à jour, installez la nouvelle version **par-dessus** l’ancienne ; rien n’est perdu.

**Mise à jour intégrée :** l’application vérifie toutes les 24 h s’il existe une nouvelle version et affiche les notes avec un bouton **Mettre à jour**, ou manuellement via **Paramètres → À propos → Vérifier les mises à jour**.

**Prérequis :** Android 7.0+ et un processeur **arm64** (la plupart des téléphones depuis 2017).

---

## 🧭 Guide rapide

| Je veux… | Faire |
|---|---|
| Télécharger depuis un lien | Copiez-le et ouvrez l’application (détection auto), collez-le dans la barre de recherche, ou partagez le lien vers MemoTube |
| Télécharger via la recherche | Saisissez dans **Recherche**, choisissez un résultat puis une qualité |
| Télécharger seulement un extrait | Dans la liste des qualités, touchez **✂️ Télécharger un extrait** |
| Télécharger une playlist entière | Onglet **Listes** → choisissez → cochez les vidéos → télécharger |
| Voir les nouveautés d’une playlist | Dans **Lecture**, touchez **🔄 Chercher du nouveau** ou **🔔 S’abonner** |
| Contenu privé | Connectez-vous depuis l’onglet **Navigation**, puis téléchargez ; l’application utilise votre session |
| Statuts WhatsApp | **Plus → Statuts WhatsApp**, puis accordez l’accès au dossier |

---

## 🔐 Autorisations

| Autorisation | Pourquoi |
|---|---|
| Internet | Recherche, téléchargement, mises à jour |
| Notifications | Progression, lecteur en arrière-plan, alertes d’abonnement |
| Service de premier plan | Continuer à télécharger/lire quand vous quittez l’application |
| Wake lock | Éviter l’arrêt écran éteint |
| Installer des paquets | Ouvrir l’installateur d’une mise à jour téléchargée |

L’application **ne demande pas l’accès au stockage** ; les fichiers sont enregistrés via Android dans le dossier Téléchargements. Vos données et votre historique ne sont envoyés à aucun serveur qui nous appartienne.

---

## ❓ FAQ

**Pourquoi YouTube démarre-t-il plus lentement que Facebook ?**
YouTube impose une vérification supplémentaire pour les téléchargements directs ; l’application utilise donc un moteur d’extraction plus lourd. Le lien est préparé pendant que vous choisissez la qualité, mais le démarrage peut prendre plusieurs dizaines de secondes.

**« Confirmez que vous n’êtes pas un robot » s’affiche.**
Connectez-vous une fois à la plateforme depuis l’onglet **Navigation**, puis réessayez. Essayez aussi **Paramètres → Moteur de téléchargement → Mettre à jour le moteur**.

**TikTok n’a téléchargé que l’audio.**
La publication est de type **photos**, pas une vidéo. Choisissez « Convertir en vidéo » quand c’est proposé.

**Les téléchargements ne fonctionnent plus après un moment.**
Mettez à jour le moteur dans les paramètres. Si le problème persiste, envoyez le rapport du **test du moteur**.

**La traduction française est-elle complète ?**
Elle couvre les écrans principaux, les réglages et les messages ; quelques rares textes peuvent rester en anglais.

---

## 🛠️ Compiler depuis les sources

```bash
git clone https://github.com/MohamedEmam8545/MemoTube-Video-Downloader-Public
cd MemoTube-Video-Downloader-Public
unzip MemoTubeDownloader-Project*.zip
cd MemoTubeDownloader
gradle assembleDebug        # résultat : app/build/outputs/apk/debug/app-debug.apk
```

**Technologies :** Kotlin · youtubedl-android 0.18 · FFmpeg · aria2c · JDK 17 · Gradle 8.7.

**Publication automatique :** l’envoi d’un fichier de projet avec un `versionCode` supérieur déclenche la compilation par GitHub Actions et la publication dans **Releases**. La signature provient de **GitHub Secrets** (`KEYSTORE_B64`, `KS_PASS`).

---

## 🔒 Sécurité
- Seuls les liens `http/https` sans espaces sont transmis au moteur.
- Pas de sauvegarde des données de l’application ; la version n’est pas débogable.
- Les fichiers de connexion temporaires sont supprimés au lancement suivant.
- Les liens de mise à jour ne sont acceptés que depuis les releases de ce dépôt, en https.
- La clé de signature n’est pas stockée dans le dépôt.

---

## 📝 Remarques connues
- **YouTube démarre plus lentement** que les autres plateformes (plusieurs dizaines de secondes) à cause d’une vérification supplémentaire qu’il impose.
- **Le français** couvre les écrans principaux, les réglages et les messages ; quelques rares textes restent en anglais.
- **La conversion photo → vidéo TikTok** est expérimentale et peut échouer selon la publication.
- **Les abonnements aux playlists** vérifient les nouveautés à l’ouverture de l’application (toutes les 6 h au plus), pas en arrière-plan.
- **Les sous-titres** ne sont pas encore pris en charge.
- Seuls les appareils **arm64** sont pris en charge.

---

## 🙏 Remerciements
Construit sur des projets open source : [yt-dlp](https://github.com/yt-dlp/yt-dlp) · [FFmpeg](https://ffmpeg.org) · [aria2](https://aria2.github.io) · [youtubedl-android](https://github.com/yausername/youtubedl-android).

MemoTube est indépendant et n’est affilié à aucune des plateformes citées ; leurs noms et logos appartiennent à leurs propriétaires.

## 📄 Licence
Publié sous [licence MIT](LICENSE).

## 📬 Contact
Développeur : [**Mohamed Emam**](https://github.com/MohamedEmam8545) — ouvrez une [Issue](../../issues) pour signaler un problème ou proposer une fonctionnalité.

<div align="center">

Fait avec ❤️ · © MemoTube 2027

</div>
