BIZARREMENT LOGIQUE STUDIO — VERSION WEB INSTALLABLE

CONTENU
- Application web responsive (PWA)
- Générateur de trame de script
- Import de 1 à 6 images
- Enregistrement micro ou import voix
- Import de musique
- Aperçu vertical 9:16
- Export vidéo WebM depuis le navigateur

INSTALLATION SUR ANDROID
1. Décompresser le dossier.
2. Héberger le contenu sur un site HTTPS (par exemple GitHub Pages ou Netlify).
   Une PWA ne peut pas être installée depuis un dossier local ordinaire.
3. Ouvrir l'adresse HTTPS dans Chrome Android.
4. Menu ⋮ > Installer l'application / Ajouter à l'écran d'accueil.
5. Ouvrir Bizarrement Logique Studio depuis l'écran d'accueil.

UTILISATION
1. Saisir une question et appuyer sur « Générer un script ».
2. Importer les images.
3. Enregistrer ou importer la voix.
4. Ajouter éventuellement une musique libre de droits.
5. Appuyer sur « Générer ma vidéo », puis télécharger le fichier.

LIMITES HONNÊTES DE CETTE PREMIÈRE VERSION
- Le générateur de script utilise une trame éditoriale locale, pas une IA distante.
- Les sous-titres visibles sont une animation du texte du script, répartie sur la durée.
  Il n'y a pas encore de transcription automatique synchronisée avec les mots réellement prononcés.
- L'export est WebM, car c'est le format d'enregistrement pris en charge de façon courante
  par les navigateurs Android. Une conversion MP4 sera ajoutée dans une version ultérieure.
- Les fichiers sont traités dans le navigateur ; aucune vidéo n'est envoyée à un serveur.
- L'export vidéo peut demander beaucoup de mémoire et de batterie sur un téléphone ancien.

Pour obtenir un APK natif, il faudra ensuite emballer cette application dans un projet Android
(Trusted Web Activity ou WebView) et la signer. Ce ZIP n'est pas un APK.
