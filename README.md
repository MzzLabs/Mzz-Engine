# Mzz Engine — Mzz Vice 1.1 et historique Lite 1

> **Version courante documentée : Mzz Vice 1.1.** Un snapshot à arbre identique des sources du candidat `7c2b5f7` et sa documentation sont disponibles sur la branche [`publish/vice-1.1-documentation`](https://github.com/MzzLabs/Mzz-Engine/tree/publish/vice-1.1-documentation). Projet expérimental d’optimisation pour RTX 3060 et CPU 6 cœurs/12 threads, avec la Ryzen 5 5500 comme référence. Build Release et contrôles hors jeu vérifiés ; validation en jeu en cours. Aucune release 1.1 n’est publiée.
>
> [README Vice 1.1](https://github.com/MzzLabs/Mzz-Engine/blob/publish/vice-1.1-documentation/README.md) · [Fonctionnalités et validation](https://github.com/MzzLabs/Mzz-Engine/blob/publish/vice-1.1-documentation/docs/MZZ-VICE-1.1.md) · [Crédits](https://github.com/MzzLabs/Mzz-Engine/blob/publish/vice-1.1-documentation/ATTRIBUTION.md)
>
> **Les sections ci-dessous décrivent Lite 1 sur VODKA 0.9.0 et sont conservées pour l’historique. Elles ne décrivent pas Vice 1.1.**

**Document historique : Lite 1 sur VODKA v0.9.0 pour Windows x64, maintenu par MzzLabs.** Base `e71f45a`, licence [GPL-3.0-or-later](LICENSE).

**Ce que Mzz apporte à VODKA.** Quand tu roules vite en ville, le jeu doit parfois attendre que des données soient chargées. Lite 1 peut donner la priorité à certaines lectures que le jeu attend déjà et réduire temporairement le travail que le processeur prépare à l’avance. Si la carte graphique a assez de mémoire libre, le moteur peut aussi garder davantage de textures pour les réutiliser quand tu fais demi-tour. Le but est de voir les routes se détailler plus tôt et de limiter les saccades sans baisser la qualité graphique. Nos compteurs mesurent combien de temps les lectures attendent avant de commencer et combien de textures sont réutilisées.

[Voir les 17 fichiers modifiés par Mzz](https://github.com/MzzLabs/Mzz-Engine/compare/cbef6b02dff3a589afb0fdd5fae0fe517b199168...5820335c515f7cdc3f86886b9063e676ced02d18) · [Guide de mesure](docs/MZZ-STREAMING.md) · [Documentation VODKA](README.vodka.md) · [Crédits et provenance](ATTRIBUTION.md)

## État de Lite 1

Le moteur a été compilé en Release et essayé en jeu sur une configuration à 6 cœurs et 12 threads, avec 24 Gio de RAM, une RTX 3060 de 12 Go et un SSD NVMe. Le profil de travail vise le rendu Series S en 1080p avec ray tracing matériel. **Les retards de détail en conduite restent reproductibles.** Aucun gain moyen de FPS, de latence ou de stabilité n’est garanti.

Le dépôt publie les sources du moteur. Le dossier `launcher/` provient de la distribution amont. L’application VI Mzz Launcher est maintenue séparément. Le jeu, les sauvegardes, les caches, les mesures privées et les logiciels propriétaires à installer séparément ne sont pas inclus.

## Ce que Mzz change

| Domaine | Comportement de Lite 1 | Garde-fou |
| --- | --- | --- |
| [Lectures prioritaires](crates/larp-hle/src/modules/dstorage.rs) | Quand le jeu attend déjà un statut temps réel, une file de 33 à 48 lectures restantes peut bénéficier d’un passage après 100 ms. Pour 49 à 64 lectures, le seuil est 250 ms. | Les fins courtes gardent la priorité. Un passage étendu épuise le quota de dérogations. L’ordre interne et les limites de mémoire temporaire restent applicables. |
| [Travail CPU](crates/larp-gpu/src/list/thin.rs) | Sur 12 threads logiques, la politique adaptative peut réduire le travail spéculatif de traduction de commandes d’un puis deux emplacements quand les lectures s’accumulent. | Elle nécessite le marquage précoce des priorités. Le mode historique Stream Yield garde sa propre politique. Aucun cœur supplémentaire n’est réservé. |
| [Textures réutilisables](crates/larp-gpu/src/mips/lite_budget.rs) | Le profil à 768 Mio commence à 512 Mio et progresse par paliers en fonction du budget graphique. Un profil à 512 Mio reste à plafond fixe. | Repli immédiat en cas de pression. Le gestionnaire de mémoire peut libérer davantage de ressources. |
| [Mesures](crates/larp-hle/src/modules/dstorage/queue_wait.rs) | Temps avant prise en charge, âge des statuts, taille des files, activité, promotions et volumes par format. [Côté GPU](crates/larp-gpu/src/host/lite_stats.rs), suivi des réutilisations, évictions et refus. | Compteurs agrégés. Ils ne donnent pas l’identité de la texture affichée. |
| [Frame Generation](crates/larp-hle/src/settings.rs) | Le profil Mzz démarre sans génération d’images et permet de l’activer pendant la session via F10 si le fournisseur est disponible. | Respect des réglages imposés au lancement. Le prochain démarrage revient sur OFF en mode session. |
| [Profil NVIDIA](crates/larp-gpu/src/nvprofile.rs) | Quand le réglage de mémoire des shaders est appliqué, la valeur minimale de 1 Gio respecte les valeurs déjà supérieures. | Ce réglage est distinct du plafond des textures réutilisables. |

L’ordonnanceur de base, la traduction graphique, les caches, le rendu et la gestion du budget vidéo viennent de VODKA et de ses contributeurs. Le détail des apports est consultable dans le [diff de Lite 1](https://github.com/MzzLabs/Mzz-Engine/commit/5820335c515f7cdc3f86886b9063e676ced02d18).

## Compiler le moteur

Utiliser Windows x64, Visual Studio Build Tools avec la charge C++ et le SDK Windows, puis Rust via rustup. Suivre les [prérequis du projet amont](README.vodka.md) et la [chaîne Rust du dépôt](rust-toolchain.toml). Depuis la racine dans PowerShell, exécuter les commandes suivantes.

```powershell
$features = 'stream-metrics,lite-tail,lite-cpu,lite-mips,lite-session-fg'
cargo check --locked -p larp --features $features
cargo test --locked -p larp-hle --lib --features 'stream-metrics,lite-tail,lite-session-fg' -- dstorage:: settings::
cargo test --locked -p larp-gpu --lib --features 'stream-metrics,lite-cpu,lite-mips' -- lite_
cargo build --release --locked -p larp --bin vodka --features $features
.\target\release\vodka.exe --version
```

Le nom du binaire reste `vodka.exe`. Le moteur seul ne constitue pas un paquet d’installation. Conserver les dépendances compatibles de la version de base. Les options de compilation ci-dessus sont nécessaires pour reproduire les politiques Lite. Une compilation standard peut les omettre.

## Tester sans fausser le résultat

Commencer avec le [profil de référence à 512 Mio](docs/MZZ-STREAMING.md), conserver les mêmes distances de rendu et comparer des passages à chaud. Mesurer les images natives séparément de la génération d’images. Une route encore floue, un monde à l’arrêt et une image présentée tard sont trois observations différentes. Le guide indique quoi relever pour chacune.

Les correctifs expérimentaux restent hors de cette référence tant qu’ils n’ont pas été comparés en jeu. Les résultats d’un signalement du fork ne doivent pas être attribués à VODKA officiel sans reproduction sur sa version d’origine.
