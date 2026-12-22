HORSLIGNE — projet Android prêt à ouvrir dans Android Studio

Ce dossier contient l'application Android qui embarque le lecteur Horsligne.
Les fichiers audio sont choisis depuis le sélecteur Android et conservés dans le stockage local du navigateur intégré (WebView), pour une écoute hors connexion sur ce téléphone.

CONSTRUIRE L'APK
1. Sur un ordinateur, installe Android Studio (version récente) avec Android SDK 35.
2. Décompresse Horsligne-Android-Projet.zip.
3. Dans Android Studio : File > Open, puis sélectionne le dossier HorsligneAndroid.
4. Accepte la synchronisation Gradle et l'installation des composants SDK demandés.
5. Ouvre Build > Build Bundle(s) / APK(s) > Build APK(s).
6. Android Studio crée l'APK dans app/build/outputs/apk/debug/app-debug.apk.
7. Transfère cet APK sur ton téléphone Samsung et ouvre-le pour l'installer. Android peut demander d'autoriser l'installation depuis cette source.

À SAVOIR
- Ce paquet est le projet source, pas encore un APK compilé.
- La compilation nécessite Android Studio, Gradle et le SDK Android, qui ne sont pas présents dans l'environnement de création.
- Ne désinstalle pas l'application et ne vide pas ses données si tu veux garder la bibliothèque musicale.
