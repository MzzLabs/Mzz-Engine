# Mzz Engine 0.0.3

Mzz Engine adapte un runtime Windows x64 à notre usage. Notre base de référence est **Larp More Better v0.6.3**, révision moteur `e605cbdbc8c0eeaef2b1f1047eb7ba71c81792c5`. Nous partons de sa traduction native des shaders et de son rendu D3D12 pour améliorer la fluidité, le chargement du monde et la fidélité visuelle sur les configurations que nous testons. [Projet et notes de version amont](https://git.gtahub.st/larp-more-better/larp-more-better/releases/tag/v0.6.3)

## Ce que Mzz a livré dans la 0.0.3

Le paquet Stable utilise le renderer x64 officiel de Larp More Better 0.6.3, vérifié par SHA-256. Les contributions propres à Mzz portent sur les règles de traduction des ombres, la reconstruction du paquet, le lancement et les profils. Les corrections internes livrées avec Larp More Better restent créditées au projet amont.

| Chantier | Travail livré |
| --- | --- |
| Ombres locales | Un fichier de règles Mzz sélectionne le mode d’onde `Default` pour neuf signatures de shaders dans le traducteur natif. Un essai isolé a produit un DXIL différent pour chacune de ces signatures. Des carrés restent visibles dans certaines scènes et cinématiques. [Règles d’ombres](mzz/mzz-local-shadows-063.json) |
| Lancement | Le même runtime fonctionne en ligne de commande et depuis VI Mzz Launcher. Le manifeste identifie le renderer et ses dépendances et permet au launcher de démarrer une copie vérifiée de l’exécutable. Le contrat natif transmet le choix de l’écran et la demande d’arrêt normal. [Manifeste](mzz/VI%20Mzz%20Engine.json) |
| Caches et données | Les chemins des données utilisateur et du cache `cache-v06` se configurent séparément. La configuration testée place le runtime et ses caches actifs sur le NVMe. La réutilisation dépend de la compatibilité des données avec la chaîne de traduction. [Guide d’installation et de lancement](MZZ-ENGINE.md) |
| Construction | Le script vérifie les archives amont, le renderer, ses 20 dépendances déclarées et le fichier de règles d’ombres. Il restaure aussi les 36 fichiers de compilation vérifiés nécessaires au contrôle des sources. Le paquet a été assemblé et `cargo check --locked -p larp` a réussi. [Script de reconstruction](mzz/package.py) |
| Profils | Stable utilise le 1080p et le DLSS Équilibré avec la génération d’images désactivée. Le second profil permet de comparer le FSR ×2 avec la même mise à l’échelle. [Stable](mzz/mzz-003-stable.ini) · [Stable avec FSR ×2](mzz/mzz-003-stable-fsr2x.ini) |

Les premières versions de Mzz ont servi à tester le streaming, l’ordonnancement des workers et la persistance des diagnostics sur une base VODKA. Elles restent dans l’historique. La 0.0.3 établit notre référence sur Larp More Better.

## Prochaines améliorations

- **Fluidité native et streaming.** Les mesures de la 0.0.3 montrent davantage de créations de textures et de temps de préparation CPU dans les passages chargés sous 20 FPS. La cause reste à isoler entre la création des ressources, leur transfert et les attentes GPU.
- **Ordonnancement CPU et GPU.** La branche de travail 0.0.4 ajoute une analyse locale des journaux et un essai du chevauchement de la préparation CPU et de l’exécution GPU. Les tests hors jeu ont réussi. La comparaison en conduite reste à faire, avec la génération d’images désactivée et une densité de circulation et de PNJ identique. [Essai 0.0.4](https://github.com/MzzLabs/Mzz-Engine/pull/2)
- **Fidélité visuelle et réactivité.** Nous voulons identifier les causes des blocs d’ombre résiduels et des retards de chargement ou d’interaction avant de modifier les shaders, les réglages graphiques ou les workers.

Notre cible de qualification est un rendu d’au moins 20 FPS sans génération d’images sur les trajets chargés, avec des temps d’image réguliers et un monde qui se charge correctement. Les gains sont évalués à profil et parcours comparables.

## Installer ou reconstruire

Le [guide du runtime](MZZ-ENGINE.md) décrit la reconstruction du paquet, la restauration des entrées de compilation et le lancement autonome. L’utilisateur fournit ses fichiers de jeu et conserve localement ses sauvegardes et ses caches.

Le projet conserve la licence GPL-3.0-or-later et les crédits des auteurs amont. [Licence](LICENSE) · [Composants tiers](packaging/frontier-launcher/THIRD-PARTY.txt) · [Documentation d’origine de Larp More Better](https://git.gtahub.st/larp-more-better/larp-more-better/src/tag/v0.6.3/README.md)
