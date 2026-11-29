<div align="center">

<img src="logo.png" width="96" alt="Logo de Start">

# start.

**Un lecteur de musique léger pour Windows : paroles synchronisées, transitions façon DJ, import de tes playlists.**

[**⬇ Télécharger la dernière version**](https://github.com/4xpi/start-releases/releases/latest)

![Windows 10/11](https://img.shields.io/badge/Windows-10%20%7C%2011-0E0E10?style=flat-square)
![64 bits](https://img.shields.io/badge/64%20bits-x64-0E0E10?style=flat-square)
![Mises à jour automatiques](https://img.shields.io/badge/mises%20%C3%A0%20jour-automatiques-ff7a59?style=flat-square)
![Licence](https://img.shields.io/badge/licence-propri%C3%A9taire-555?style=flat-square)

</div>

---

> [!NOTE]
> Ce dépôt sert uniquement à **distribuer Start** et ses mises à jour. Le code source n'est pas public.

## Sommaire

- [Installation](#installation)
- [Ce que fait Start](#ce-que-fait-start)
- [Comment ça marche](#comment-ça-marche)
- [Spotify et les autres services](#spotify-et-les-autres-services)
- [Tes données et ta vie privée](#tes-données-et-ta-vie-privée)
- [Gestionnaire des tâches : ce que tu vas voir](#gestionnaire-des-tâches--ce-que-tu-vas-voir)
- [Mises à jour](#mises-à-jour)
- [Désinstallation](#désinstallation)
- [Un bug ? Une idée ?](#un-bug--une-idée-)
- [Questions fréquentes](#questions-fréquentes)
- [Licence et droits](#licence-et-droits)

---

## Installation

1. Ouvre la page [**Dernière version**](https://github.com/4xpi/start-releases/releases/latest).
2. Dans **Assets**, télécharge le fichier **`Start_x.x.x_x64-setup.exe`**.
3. Lance-le et suis l'installation. Aucun droit administrateur n'est nécessaire : Start s'installe pour ton compte Windows uniquement.
4. Au premier lancement, Start télécharge deux petits outils dont il a besoin pour lire la musique (voir [Comment ça marche](#comment-ça-marche)). Ça prend quelques secondes, une seule fois.

> [!IMPORTANT]
> **Windows peut afficher « Windows a protégé votre ordinateur ».**
> C'est normal pour une application récente qui n'est pas encore connue de Microsoft (elle n'a pas de certificat payant).
> Clique sur **Informations complémentaires**, puis sur **Exécuter quand même**.
> Pour la même raison, un antivirus peut parfois se méfier du fichier. Le seul endroit officiel pour le télécharger est cette page.

**Configuration requise :** Windows 10 ou 11 (64 bits), une connexion internet (sauf pour l'écoute hors ligne).

---

## Ce que fait Start

| | |
|---|---|
| 🎵 **Écoute** | Recherche de titres, d'artistes et d'albums, pages artiste et album, file d'attente, mode aléatoire, répétition. |
| 🎤 **Paroles** | Paroles synchronisées en plein écran, plusieurs styles (mot à mot, ligne par ligne…). |
| 🎧 **Transitions façon DJ** | Start analyse le tempo (BPM) et la tonalité de chaque titre, puis enchaîne en calant les temps. Les transitions sont personnalisables entre deux titres. |
| ✨ **Recommandations** | Mix « Pour vous » et lecture automatique qui apprennent de ce que tu écoutes, passes et aimes. |
| 📥 **Import de playlists** | Depuis Spotify, Deezer, Apple Music, YouTube ou un fichier CSV, avec synchronisation automatique. |
| 🔗 **Partage** | Envoie une playlist à un ami qui a Start, avec un code à coller ou un fichier `.start`. |
| ✈️ **Hors ligne** | Télécharge une playlist pour l'écouter sans internet. |
| 🎚️ **Effets audio** | Égaliseur avec profils, vitesse, réverbération, son spatial. |
| ⚙️ **Confort** | Lancement au démarrage de Windows, boutons dans la miniature de la barre des tâches, reprise de l'écoute là où tu l'as laissée. |

---

## Comment ça marche

Start ne contient et ne vend **aucune musique**. Il fonctionne comme un navigateur spécialisé :

1. **La recherche** interroge YouTube Music, comme le site web.
2. **Pour écouter un titre**, Start utilise deux outils libres et très répandus :
   - [**yt-dlp**](https://github.com/yt-dlp/yt-dlp) récupère le son du titre ;
   - [**Deno**](https://deno.com) aide yt-dlp à lire YouTube.

   Ils sont téléchargés une seule fois, au premier lancement, depuis leurs pages officielles, et rangés dans le dossier de Start.
3. **Le son est gardé sur ton PC** (cache d'écoute, 1 Go maximum, les plus anciens titres sont effacés automatiquement). Un titre déjà écouté repart donc instantanément, et les playlists que tu télécharges pour le hors ligne y restent.
4. **Les paroles** viennent de [LRCLIB](https://lrclib.net), une base de paroles ouverte et gratuite.
5. **Les transitions et les recommandations** sont calculées **sur ton PC**, à partir de ce que tu écoutes. Rien n'est envoyé à un serveur pour ça.

---

## Spotify et les autres services

### Importer une playlist

Colle le lien d'une playlist dans **Importer** : Start lit la liste des titres, puis retrouve chaque titre sur YouTube Music. Les playlists importées se resynchronisent toutes seules (ajouts, retraits et ordre des titres).

- **Deezer, Apple Music, YouTube** : il suffit que la playlist soit publique. Rien à configurer.
- **Spotify** : depuis 2026, Spotify ne donne la liste complète d'une playlist qu'à un compte connecté. Sans connexion, seule une partie des titres est visible.

### Connecter son compte Spotify (facultatif)

Dans **Paramètres › Services** :

1. Sur [developer.spotify.com/dashboard](https://developer.spotify.com/dashboard), crée une « app » (gratuit, 2 minutes) avec l'adresse de retour `http://127.0.0.1:8888/callback` et coche **Web API**.
2. Copie son **Client ID** dans Start.
3. Clique sur **Connecter mon compte** et accepte sur la page Spotify qui s'ouvre.

**Ce qu'il faut savoir :**

- 🔒 **Ton mot de passe Spotify n'est jamais vu par Start** : tu te connectes sur la page officielle de Spotify.
- 👁️ **L'accès est en lecture seule** : tes playlists, tes titres likés et le nom de ton compte. Start ne peut rien modifier, rien publier, rien supprimer.
- 💾 **La connexion reste sur ton PC**, dans un fichier chiffré. Tu peux la couper à tout moment avec **Déconnecter**.
- 🏠 **`127.0.0.1` désigne ton propre ordinateur**, pas un serveur sur internet. Start y attend la réponse de Spotify pendant quelques minutes, puis s'arrête.
- ⚠️ **Limites imposées par Spotify** :
  - seules **tes** playlists (et celles où tu collabores) sont lisibles en entier. Pour celle de quelqu'un d'autre, copie-la dans une nouvelle playlist à toi : dans Spotify, **Ctrl+A › clic droit › Ajouter à la playlist › Nouvelle playlist** ;
  - le compte qui crée l'app sur le site développeur doit être **Premium**.

> Start n'est ni affilié, ni approuvé, ni soutenu par Spotify, YouTube, Google, Deezer ou Apple. Ces noms sont des marques de leurs propriétaires.

---

## Tes données et ta vie privée

**Il n'y a aucun compte Start, aucune publicité, aucun traceur, aucune statistique envoyée.** Le développeur ne reçoit **rien** de ce que tu fais dans l'application.

**Ce qui est enregistré, et où (uniquement sur ton PC) :**

| Quoi | Où | Protégé |
|---|---|---|
| Playlists, titres aimés, réglages, historique, analyses (BPM, tonalité) | `%APPDATA%\app.start.player` | Chiffré avec le coffre de Windows : lisible seulement par ton compte, sur ce PC |
| Connexion Spotify (facultative) | `%APPDATA%\app.start.player\spotify.dat` | Chiffrée de la même façon |
| Sons en cache et téléchargés, outils yt-dlp et Deno | `%LOCALAPPDATA%\app.start.player` | — |

**Les seuls échanges sur internet**, et uniquement quand c'est nécessaire :

| Service | Pourquoi |
|---|---|
| YouTube Music | Recherche et écoute des titres |
| LRCLIB | Paroles |
| Spotify, Deezer, Apple Music | Seulement quand tu importes ou synchronises une playlist venant de ces services |
| GitHub | Vérification des mises à jour de Start, et téléchargement de yt-dlp et Deno |

---

## Gestionnaire des tâches : ce que tu vas voir

Pas d'inquiétude si tu vois plusieurs lignes : c'est le fonctionnement normal.

| Processus | Ce que c'est |
|---|---|
| **Start** (`Start.exe`) | L'application elle-même. |
| **Microsoft Edge WebView2** (`msedgewebview2.exe`, souvent plusieurs) | Le moteur d'affichage de Windows qu'utilise Start pour dessiner son interface. C'est un composant officiel de Microsoft, aussi utilisé par Teams, Widgets ou Outlook. Ces lignes sont regroupées sous Start. |
| **yt-dlp** (`yt-dlp.exe`) | Apparaît quelques secondes pendant le téléchargement d'un titre, puis disparaît. |
| **Deno** (`deno.exe`) | Apparaît brièvement avec yt-dlp, puis disparaît. |

Quand tu fermes Start avec la croix, **tout s'arrête** : rien ne reste en arrière-plan. Exception : si tu as activé **Lancer Start au démarrage de Windows**, Start se relancera au prochain démarrage du PC (désactivable dans **Paramètres › Lecture**).

---

## Mises à jour

Start se met à jour **tout seul**. Au lancement, puis toutes les 6 heures, il vérifie s'il existe une nouvelle version. Si oui, une notification te la propose : un clic, et Start se met à jour puis redémarre, **sans perdre** tes playlists, tes réglages ni tes téléchargements.

Chaque mise à jour est **signée numériquement** : Start refuse d'installer une version qui ne viendrait pas de son auteur.

Tu peux aussi vérifier à la main dans **Paramètres › À propos › Rechercher une mise à jour**.

---

## Désinstallation

**Paramètres Windows › Applications › Applications installées › Start › … › Désinstaller.**

Tes playlists et réglages sont conservés au cas où tu réinstallerais. Pour tout effacer définitivement, supprime aussi les dossiers `%APPDATA%\app.start.player` et `%LOCALAPPDATA%\app.start.player`.

---

## Un bug ? Une idée ?

Start est encore jeune : **il peut y avoir des bugs**. Si quelque chose ne marche pas comme prévu, ou si tu as une idée, contacte-moi sur Discord :

<div align="center">

### 💬 Discord : `4xpiii`

</div>

Pour que je puisse corriger vite, indique si possible :

- la **version** de Start (**Paramètres › À propos**) ;
- **ce que tu faisais** au moment du problème ;
- une **capture d'écran** du message d'erreur, s'il y en a un.

---

## Questions fréquentes

<details>
<summary><b>Un titre ne se lance pas ou s'arrête.</b></summary>

YouTube change parfois son fonctionnement. Va dans **Paramètres › Outils** et clique sur **Mettre à jour** pour yt-dlp, puis réessaie. Si ça continue, contacte-moi sur Discord.
</details>

<details>
<summary><b>Pourquoi l'import Spotify ne trouve qu'une partie de ma playlist ?</b></summary>

Sans compte connecté, Spotify ne donne qu'une partie de la liste. Connecte ton compte dans **Paramètres › Services** (voir [Spotify](#spotify-et-les-autres-services)).
</details>

<details>
<summary><b>La qualité du son ?</b></summary>

Start récupère la meilleure qualité proposée par YouTube Music pour chaque titre (en général Opus, environ 160 kbit/s).
</details>

<details>
<summary><b>Start prend de la place sur mon disque ?</b></summary>

Le cache d'écoute est limité à 1 Go et se vide tout seul. Les playlists téléchargées pour le hors ligne s'ajoutent à ça. Tu peux tout gérer dans **Paramètres › Cache et stockage**.
</details>

<details>
<summary><b>Est-ce que Start marche sur Mac ou Linux ?</b></summary>

Pas pour l'instant : uniquement sur Windows 10 et 11 (64 bits).
</details>

---

## Licence et droits

**© 2026 4xpi. Tous droits réservés.**

Start est un **logiciel propriétaire**, distribué gratuitement pour un **usage personnel et non commercial**. Son code source n'est pas public.

**Sans autorisation écrite de l'auteur, il est interdit de :**

- copier, modifier, adapter ou traduire Start, en tout ou en partie ;
- le décompiler, le désassembler ou chercher à en extraire le code source ;
- le redistribuer, le revendre, le louer ou le publier ailleurs (y compris sous un autre nom) ;
- réutiliser son nom, son logo ou son design.

Partager **le lien de cette page** est bien sûr autorisé et encouragé.

Le logiciel est fourni **« tel quel », sans aucune garantie**. L'auteur ne pourra être tenu responsable des dommages liés à son utilisation. Chacun reste responsable de l'usage qu'il fait des contenus écoutés et du respect des conditions des services utilisés.

Le texte complet est dans [**LICENSE.md**](LICENSE.md).

<sub>Start s'appuie sur des logiciels libres, chacun sous sa propre licence : [Tauri](https://tauri.app) (MIT / Apache-2.0), [yt-dlp](https://github.com/yt-dlp/yt-dlp) (Unlicense), [Deno](https://deno.com) (MIT), paroles par [LRCLIB](https://lrclib.net). Le contenu musical appartient à ses ayants droit.</sub>
