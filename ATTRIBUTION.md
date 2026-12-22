# Provenance et crédits

**Mzz Engine · Vodka 0.9.0 Lite 1** est un fork indépendant de [VODKA par skuza et ses contributeurs](https://github.com/skuza-oss/vodka). MzzLabs maintient les adaptations Lite. Les essais locaux et modifications du fork n’impliquent aucune validation du projet amont.

## Base reproductible

- [Version 0.9.0](https://github.com/skuza-oss/vodka/releases/tag/v0.9.0), [révision e71f45a](https://github.com/skuza-oss/vodka/tree/e71f45ab581e2a6e4562e3dd4413ee72a29add5b). Le [point d’import](https://github.com/MzzLabs/Mzz-Engine/commit/cbef6b02dff3a589afb0fdd5fae0fe517b199168) conserve les sources, les scripts de compilation, les shaders, le workspace et les licences. Les automatisations du dépôt amont et ses instructions d’agents sont exclues.
- [Modifications de Lite 1](https://github.com/MzzLabs/Mzz-Engine/commit/5820335c515f7cdc3f86886b9063e676ced02d18). Le README original est conservé dans [README.vodka.md](README.vodka.md), notamment les crédits détaillés à larp, Darner et aux autres projets dont VODKA intègre les contributions. Voir aussi le [journal amont](CHANGELOG.md).
- [GPL-3.0-or-later](LICENSE). Les composants tiers conservent leurs licences et avis respectifs.

## Discussions qui ont guidé le diagnostic

| Source | Apport à la démarche |
| --- | --- |
| [#3857, réponse de bmarcnhii1-max](https://github.com/skuza-oss/vodka/issues/3857#issuecomment-7831738150) | Distinguer les attentes de traduction de commandes des lectures, mesurer l’âge, la profondeur des files et les promotions. |
| [#3857, précision de skuza-oss](https://github.com/skuza-oss/vodka/issues/3857#issuecomment-7892293990) | Séparer les arrêts du monde et le détail tardif. Observer à distance fixe. |
| [#1896](https://github.com/skuza-oss/vodka/issues/1896) et [#5345](https://github.com/skuza-oss/vodka/issues/5345) | Suivre les signalements de conduite et de chargement dans leur contexte matériel. |
| [#4993](https://github.com/skuza-oss/vodka/issues/4993) | Distinguer les anciens coûts d’écriture de cache des retards persistants sur 0.9.0. |
| [PR #3861](https://github.com/skuza-oss/vodka/pull/3861) et [PR #5365](https://github.com/skuza-oss/vodka/pull/5365) | Pistes de comparaison sur la priorité des lecteurs et les attentes liées aux allocations graphiques. |

Ces références documentent les idées étudiées. Elles ne constituent ni une liste de PR fusionnées par MzzLabs ni une attribution des changements amont à notre fork.
