# Ma Boîte à Histoires 🌙

Une application de **conteuse audio** pour transformer une vieille tablette Android en boîte à histoires pour enfants. Elle est entièrement personnalisable et fonctionne **sans Internet** une fois installée.

## Ce qu'elle sait faire

- **Univers** : des dossiers avec image et couleur (Animaux, Dodo, Princesses…).
- **Histoires simples** : on touche une carte, l'histoire démarre.
- **Histoires à choix** : l'enfant fait d'abord ses choix, par exemple le héros puis le lieu, et l'histoire correspondante est ensuite racontée en entier, sans interruption.
- **Sons** : vos fichiers audio (MP3, M4A, WAV…) ou un **texte lu par la voix de la tablette**.
- **Pour les petits qui ne lisent pas encore** : un toucher fait entendre le nom du choix, un deuxième toucher le valide.
- **Volume maximum**, **minuterie de sommeil**, **écran noir automatique** 2 secondes après le début de l'histoire (un toucher le rallume 2 secondes, le temps de mettre en pause ; désactivable dans Réglages).
- **Espace parents** protégé par une multiplication.
- **Sauvegarde** en un fichier `.histoires`, pour préparer les histoires sur l'ordinateur puis les transférer sur la tablette.

## Installation sur la tablette

L'application doit être ouverte **depuis une adresse web** (https://…) et non comme un simple fichier : c'est ce qui permet à Chrome de garder vos histoires et de l'installer comme une vraie appli. Mettre le dossier en ligne gratuitement prend 5 minutes, une seule fois.

### Étape 1 : mettre le dossier en ligne (GitHub Pages, gratuit)

1. Créez un compte gratuit sur https://github.com.
2. Cliquez sur **New repository**, nommez-le par exemple `histoires`, cochez **Public**, puis **Create repository**.
3. Cliquez sur **uploading an existing file** et glissez-y **tous les fichiers de ce dossier** : `index.html`, `manifest.json`, `sw.js`, `icon-192.png` et `icon-512.png`. Validez avec **Commit changes**.
4. Allez dans **Settings → Pages**. Sous « Branch », choisissez **main** puis **Save**.
5. Une minute plus tard, votre adresse s'affiche, par exemple `https://votre-nom.github.io/histoires/`.

> 🔒 Seule l'application (le code) est en ligne. **Vos histoires, images et sons restent uniquement sur la tablette** : ils ne sont jamais envoyés sur Internet.

### Étape 2 : l'installer sur la tablette

1. Sur la tablette, ouvrez **Google Chrome** (mettez-le à jour via le Play Store si possible) et allez à votre adresse.
2. Menu **⋮** → **Installer l'application** (ou **Ajouter à l'écran d'accueil**).
3. Une icône 🌙 « Histoires » apparaît. Elle s'ouvre en plein écran et marche ensuite sans Wi-Fi.

### Étape 3 : réglages Android conseillés

- **Voix française** : Paramètres → Langue et saisie (ou Gestion générale) → Synthèse vocale → moteur **Google** → installer les données vocales **Français**.
- **Épinglage d'écran**, pour que les enfants ne sortent pas de l'appli : Paramètres → Sécurité → Épinglage d'écran.
- Pensez à désactiver les notifications et à couper le Wi-Fi si vous voulez une tablette « boîte à histoires » pure.

## Ajouter des histoires

1. Sur l'accueil, touchez le petit **engrenage** en haut à droite, puis répondez à la multiplication.
2. **+ Nouvel univers**, puis **+ Nouvelle histoire** dans l'univers.
3. Choisissez un **fichier audio** ou écrivez un **texte**. Pour une histoire à choix, touchez **+ Ajouter un choix** : le passage devient une **question** courte (« Choisis ton héros ! »), et chaque choix contient soit une autre question, soit l'**histoire complète** racontée en entier. Le bouton **📋 Dupliquer** copie un choix avec tout son contenu, pratique pour reposer la même question dans chaque branche.
4. Pour aller vite : **🎵 Ajouter plusieurs MP3 d'un coup** crée une histoire par fichier.

**Images** : en plus des emojis, **🎨 Illustrations** propose 15 dessins faits pour l'appli (chiot secouriste, camion de pompiers, dragon, licorne, fusée, château, dinosaure…). **📷 Choisir une image** permet d'utiliser n'importe quelle image du téléphone. Par exemple le logo d'un dessin animé préféré, enregistré depuis Google Images (appui long sur l'image → Télécharger). Les images restent uniquement sur la tablette. Une fois ajoutée, une image se retrouve dans **🖼️ Mes images**, pour la réutiliser sur n'importe quel univers, histoire ou choix, sans la rechercher à nouveau.

**Astuce voix** : enregistrez-vous (ou les grands-parents !) avec l'application Enregistreur du téléphone, puis importez le fichier dans un passage.

## 🎶 Ambiance sonore et voix

- **Ambiance de fond** : pendant l'histoire, un bruitage ou une petite musique joue doucement sous la voix : boîte à musique, vagues, forêt et oiseaux, pluie, nuit et grillons. Les sons sont fabriqués par la tablette elle-même : pas de fichier, et ça marche hors ligne. Pour chaque histoire, l'ambiance se règle dans **Modifier → Ambiance sonore**. En mode **Automatique**, elle est choisie d'après les mots de l'histoire (mer, forêt, nuit…) ; les histoires en fichier audio n'en ont pas, car le fichier contient souvent déjà sa musique. Le volume se règle dans **Réglages → Ambiance de fond**, où on peut aussi la couper.
- **Voix au hasard** : par défaut, chaque histoire est lue par une voix tirée au sort, féminine ou masculine, et la même voix est gardée jusqu'à la fin. La tablette reconnaît les voix d'après leur nom. S'il n'y a qu'une voix de femme, elle la rend plus grave pour imiter une voix d'homme. Pour une vraie voix d'homme, installez-en une dans les paramètres de synthèse vocale d'Android (Paramètres → Synthèse vocale → Google → Français : écoutez les voix proposées et téléchargez-en une masculine). On peut revenir à une voix unique dans **Réglages → Choix de la voix**.
- **✨ Réécrire avec l'IA** : dans une histoire (**Modifier**), cochez seulement les versions ratées, dites ce qu'il faut corriger et choisissez la durée. Relisez, puis complétez les voix. La case « À savoir sur l'univers » aide l'IA à rester fidèle à une série.
- **🎙️ Voix expressive (Gemini)** : la voix de synthèse d'Android est plate. Pour une vraie voix de conteur, ouvrez une histoire (**Modifier**), écrite par l'IA ou par vous. En bas de page, dans **🔊 Voix de lecture**, choisissez **🎙️ Voix IA expressive**, puis touchez **Enregistrer les voix**. Pour revenir à la voix de la tablette, choisissez **🗣️ Voix de la tablette** : les enregistrements sont gardés, mais ne sont plus utilisés. Gemini lit chaque passage avec intonation, grâce à votre clé. L'enregistrement est gardé sur la tablette et se rejoue même hors ligne. Il fait aussi partie des sauvegardes. Chaque passage compte pour une demande à Gemini, et l'offre gratuite en limite le nombre par jour : si la limite est atteinte, les passages déjà faits sont gardés, et vous pourrez compléter le lendemain avec le même bouton. Si vous modifiez un texte, retouchez le bouton : seuls les passages changés sont refaits. Les deux voix Gemini, la « façon de raconter », l'option « les deux voix » et le **modèle de voix** se règlent dans **Réglages → Voix expressive**. Quatre modèles sont proposés (3.8 Flash, 3.8 Flash Lite, 3.1 Flash, 2.5 Flash), et chacun a sa propre limite gratuite. Quand la limite du jour est atteinte sur l'un, l'appli continue automatiquement avec le suivant (option à décocher si vous préférez une voix parfaitement identique d'un passage à l'autre). Vos limites réelles sont visibles sur aistudio.google.com/rate-limit. Les noms des choix, lus quand l'enfant touche une image, restent dits par la voix de la tablette. Comptez environ 9 Mo pour 3 minutes d'histoire.
- **Bloquer ses deux voix** : dans **Réglages → Voix**, écoutez avec « ▶ Voix féminine » et « ▶ Voix masculine », puis choisissez dans les listes **👩 Voix féminine** et **👨 Voix masculine** les deux voix qui parlent le mieux. Le tirage au sort se fait ensuite uniquement entre ces deux voix. Évitez les voix fr-CA, fr-BE ou fr-CH si leur accent ne vous plaît pas.
- **Prononciation des mots difficiles** : dans la même rubrique, écrivez une ligne par mot, `mot écrit = comment le dire`, par exemple `pokeball = pokéball` ou `Pikachu = Pikatchou`. Le pluriel est compris tout seul, et le texte affiché ne change pas. Le bouton « ▶ Écouter ces mots » permet de vérifier. L'IA est aussi priée d'écrire les noms étrangers à la française.

## ✨ Créer une histoire avec l'IA

Dans l'espace parents, onglet **Histoires** → **Créer une histoire avec l'IA**. Il suffit de remplir 4 étapes, par exemple :

1. **Thème** : Pokémon
2. **Héros** : Pikachu
3. **Lieu** : au bord de la mer
4. **Objet** : une Master Ball

**Pour laisser l'enfant choisir**, mettez plusieurs réponses séparées par des virgules, par exemple Héros : `Pikachu, Salamèche` et Lieu : `au bord de la mer, dans la forêt`. Au moment d'écouter, l'enfant choisit d'abord le héros, puis le lieu, et l'histoire correspondante est racontée en entier. L'IA écrit une version complète par combinaison, ici 4. Une seule réponse signifie que l'élément est imposé. La limite est de 8 combinaisons.

Choisissez ensuite la durée de chaque histoire (2, 5 ou 10 minutes ; elle est raccourcie automatiquement s'il y a beaucoup de versions) et l'ambiance (douce pour le coucher, aventure, drôle, magique). Vous pouvez aussi faire apparaître les prénoms de vos filles. L'IA (Google Gemini ou Claude, au choix dans les Réglages) écrit tous les passages et les noms des choix, avec un emoji pour chaque carte. L'histoire s'ouvre dans l'éditeur : **relisez-la et écoutez-la avant de l'enregistrer**. Elle est lue par la voix de la tablette et s'écoute ensuite **hors ligne**.

### Mise en route avec Gemini (gratuit, par défaut)

1. Sur **https://aistudio.google.com**, cliquez sur **Get API key** et copiez votre clé (elle commence par `AIza`).
2. Collez-la dans l'appli : **Réglages → Création d'histoires par l'IA → Clé API Gemini**.
3. Le modèle proposé est `gemini-3.8-flash`, disponible dans l'offre gratuite. Si Google le renomme un jour, changez simplement le nom dans le champ « Modèle Gemini ».

À savoir sur l'offre gratuite :
- **Quota limité** : le nombre de demandes par jour est plafonné. Une ou deux histoires par jour devraient passer, mais vérifiez vos limites sur https://aistudio.google.com/rate-limit. Le quota se remet à zéro chaque nuit.
- **Confidentialité** : avec l'offre gratuite, Google peut utiliser vos demandes pour améliorer ses produits. Évitez donc d'y mettre des informations personnelles, par exemple les prénoms de vos filles.

### Mise en route avec Claude (payant)

Dans **Réglages**, choisissez **Claude**. Créez un compte sur **https://platform.claude.com** (distinct de claude.ai), ajoutez un peu de crédit (Billing), créez une clé (API Keys) et collez-la. Une histoire coûte environ 5 à 15 centimes. Fixez une limite de dépenses dans la Console (Limits).

Dans les deux cas, la clé reste uniquement sur la tablette et n'est jamais incluse dans les fichiers de sauvegarde. Les détails que vous saisissez (thème, héros…) sont envoyés au service choisi pour écrire l'histoire.

## ☁️ Synchroniser les appareils

Les histoires peuvent passer toutes seules d'un appareil à l'autre, par un dépôt GitHub **privé** (différent de celui du site, qui est public).

1. Créez un dépôt **Private** sur https://github.com/new (par exemple `mes-histoires`).
2. Créez une clé sur https://github.com/settings/personal-access-tokens/new : **Only select repositories** → ce dépôt seulement, puis **Permissions → Contents → Read and write**.
3. Dans l'appli : **Sauvegarde → Synchronisation**, entrez `mon-compte/mes-histoires` et la clé, puis **Relier cet appareil**. Recommencez sur chaque appareil, ou importez-y un « fichier de liaison », à supprimer ensuite.

L'échange se fait à l'ouverture, après chaque changement et toutes les 10 minutes. Si une histoire est modifiée des deux côtés, la version la plus récente gagne. Les clés d'IA ne sont jamais synchronisées. Les voix WAV sont converties en MP3 par [lamejs](https://github.com/shijinyu/lamejs) (LGPL-3.0, issu de [LAME](https://lame.sourceforge.net)).

## Préparer sur l'ordinateur et transférer

Ouvrez la même adresse sur l'ordinateur, créez vos histoires confortablement, puis **Sauvegarde → Exporter**. Copiez le fichier `.histoires` sur la tablette (câble USB, Google Drive…) et faites **Sauvegarde → Importer** dans l'appli de la tablette.

Faites aussi une sauvegarde de temps en temps : si vous effacez les données de Chrome, les histoires sont effacées avec.

## Mettre à jour l'application

Remplacez `index.html` sur GitHub par la nouvelle version. La tablette la récupère à la prochaine ouverture avec Internet, et vos histoires sont conservées.
