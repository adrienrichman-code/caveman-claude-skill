# Passation — session du 19/12/2026

Session cloud Claude Code sur le dépôt `adrienrichman-code/caveman-claude-skill`. Le travail couvre deux sujets sans rapport entre eux : le **design sonore de motion design** (l'essentiel de la session) et le **skill caveman** (le contenu du dépôt).

---

## 1. Les objectifs

1. **Écouter des sons.** Installer earshot (https://github.com/Leonxlnx/earshot) et le rendre disponible dans chaque session cloud.
2. **Analyser 4 vidéos de motion design.** Pour chaque son (bruitage, voix, effet), donner sa matière, sa durée, son niveau et le geste à l'image sur lequel il tombe, puis tout résumer dans une planche.
3. **En faire une référence.** Les 4 vidéos sont des exemples dont on s'inspire, pas notre travail. Il fallait corriger les défauts de la première planche et en sortir une planche de référence pour les prochains projets.
4. **Exporter cette référence en PDF.**
5. **Vérifier que le skill caveman fonctionne**, le corriger, puis le fusionner dans `master`.

---

## 2. Où en es-tu ?

| Objectif | État |
|---|---|
| earshot dans chaque session | ✅ Fait. Le script de démarrage de l'environnement « Default » l'installe (venv `/opt/earshot`, commit `7a7f7c5`, CPU seulement). |
| Planche d'analyse des 4 vidéos | ✅ Publiée : « Planche son — 4 vidéos motion design », https://claude.ai/artifact/Udmcm6rdxGEaHXUxFygfsH |
| Planche de référence | ✅ Publiée, mais ⚠️ **pas encore validée à l'oreille** : « Référence son — motion design », https://claude.ai/artifact/FAZxLixcskBU7rPyPjAXYY |
| PDF de la référence | ✅ Généré (16 pages, A4 paysage) et envoyé. Il ne contient aucun verdict (0 sur 37). |
| Skill caveman | ✅ Corrigé et fusionné dans `master` (PR #1, commit `27a7d36`). |

**Contenu de la planche de référence :**
- 8 règles d'or.
- 10 gestes, chacun avec le son conseillé et des exemples à écouter : Apparition, Clic / tap, Transformation, Coupe / transition, Mouvement / caméra, Arrivée et pose, Texte, Progression / validation, Énumération, Signature de marque.
- Une bibliothèque de 105 sons, chacun avec un extrait audio.
- Les niveaux de mix comparés aux cibles.
- 6 choses à ne pas reprendre.

**Rôles des 105 sons :**
- 64 **modèles** (confiance haute),
- 37 **à valider** (confiance moyenne ou basse),
- 4 **contre-exemples** : `v2_05`, `v2_06`, `v4_19`, `v4_22`.

**Verdicts :** ils s'enregistrent sur la planche dans `data/shared/verdicts`. Seuls les éditeurs peuvent en donner. Au 19/12 à 11 h 28 UTC, il n'y en a **aucun**.

---

## 3. Les fichiers en cours

### Durables
| Quoi | Où |
|---|---|
| Planche d'analyse | Artifact `dfc903f5-dfc4-45cb-a09b-ef820b8c9254`. Sources : `events`, `voice`, `beds`, `videos`. |
| Planche de référence | Artifact `72b5f1a2-1737-4455-a8e2-5c9f73601b25`. Sources : `sons`, `videos`, `voix`, `fonds`, `cibles` (Sample), `verdicts` (lignes enregistrées). Elle contient aussi les 105 extraits `.mp4` (AAC) et les 105 vignettes `.jpg`. |
| Code de tous les scripts d'analyse et recette d'installation | Joints à la source « Sons » de la planche de référence (panneau Sources, métadonnées) : `build_reference.py`, `make_clips.py`, `build_dataset.py`, `select_events.py`, `strips.py`, `transcribe.py`, `voice_stats.py`, et la recette bash. |
| Skill caveman | `master` : `.claude/skills/caveman/SKILL.md` et `README.md`. |
| Notes de mémoire Claude Code (ce dépôt) | `project_sound_board.md` (les deux planches, données, outillage) et `project_earshot_listening.md`. |
| Environnement cloud « Default » | Le script de démarrage installe earshot. Les hôtes Hugging Face et PyTorch sont autorisés pour les modèles. |

### Éphémères : perdus quand le conteneur de cette session sera récupéré
Tous dans `/tmp/claude-0/s/535637508921/scratchpad/` :
| Dossier | Contenu | Récupérable ailleurs ? |
|---|---|---|
| `videos/` (182 Mo) | Les 4 vidéos sources, les pistes voix et sans voix séparées, les chronologies earshot, les transcriptions, les vignettes | ❌ Non. Les vidéos originales sont chez toi ; tout le reste se recalcule. |
| `clips/` | Les 105 extraits | ✅ Oui, dans l'artifact |
| `data/` | Les jeux de données et la table des fichiers téléversés | ✅ Oui, dans l'artifact |
| `tools/` | Les scripts d'analyse | ✅ Oui, joints à la source « Sons » |
| `harness/` | Le banc de test local des pages et les **scripts de génération du PDF** (`build2.py`, `build_pdf.py`, `pdf.js`) | ❌ **Non** |
| `page/`, `page2/` | Les sources HTML des deux planches | ✅ Oui, dans chaque artifact (`files/index.html`) |
| `pdf/` | `reference-son-motion-design.pdf` | ⚠️ Seulement la copie qui t'a été envoyée |
| `whisper-venv/` (377 Mo), `sep-venv/` (1,5 Go) | Transcription (faster-whisper 1.2.1) et séparation de la voix (audio-separator 0.49.1) | ⚠️ Non installés, mais la recette est jointe à la planche |

---

## 4. Ce que tu as changé

**Environnement cloud « Default »**
- Ajout d'un script de démarrage qui installe earshot, version CPU, figée au commit relu, sans jamais bloquer le démarrage de la session.

**Artifacts créés**
- Planche d'analyse : 105 sons, voix off phrase par phrase, fonds et trous de niveau, chronologie par vidéo.
- Planche de référence. Elle corrige trois défauts de la première :
  - Pas d'audio → 105 extraits écoutables.
  - Annotations non validées → rôles, plus des verdicts partagés.
  - Comptes non comparables entre vidéos → nombre de sons par 10 s, avec une mise en garde.

**Dépôt `caveman-claude-skill`** (PR #1, fusionnée)
- `SKILL.md` déplacé de la racine vers `.claude/skills/caveman/SKILL.md`. À la racine, Claude Code ne le chargeait jamais.
- Promesse « ~75 % » remplacée par la mesure : −38 % de tokens de sortie avec les règles d'origine, −62 % avec les nouvelles (2 essais, 1 question).
- Ajout de règles et de déclencheurs en français ; retrait du déclencheur « be brief ».
- Compression de la structure ajoutée (une seule solution, pas de récap).
- Niveaux wenyan marqués expérimentaux, et exemples corrigés.
- Pause du mode caveman pour les analyses stratégiques.
- README réécrit : installation et tableau de mesure.

**Mémoire Claude Code**
- Notes `project_sound_board.md` et `project_earshot_listening.md` créées puis mises à jour.

---

## 5. Ce qui a raté

**Erreurs rencontrées puis corrigées**
- PyTorch installé d'abord en version CUDA (inutile ici, très lourde), puis remplacé par la version CPU.
- Lecture audio directe des vidéos en échec, contournée en décodant avec ffmpeg.
- Séparation de la voix de V3 ratée avec le modèle Kim_Vocal_2, refaite avec Roformer.
- Whisper a inventé une phrase sur V2 (qui n'a pas de voix) : supprimée.
- Les extraits `.mp3` ont été refusés au téléversement et réencodés en AAC `.mp4`.
- Le banc de test a planté à cause d'un `</script>` dans les données intégrées.
- Une règle d'or (« seuls signature et validation durent plus longtemps ») était démentie par les données. Corrigée avant publication.
- Le premier exemple de la fiche « Clic / tap » était un whoosh. Le tri a été corrigé.
- La bibliothèque débordait en largeur : colonnes resserrées.

**Ce qui n'est pas vérifié ou pas fait**
- **Les deux planches n'ont jamais été vues en conditions réelles.** Personne ne les avait ouvertes pendant la session, donc aucun rapport de contrôle n'existe. Elles ont été testées uniquement sur un banc local qui imite le tableau de bord. **La lecture audio dans l'artifact réel n'est pas vérifiée.**
- **Les 37 sons « à valider » n'ont aucun verdict.** Tant que ce n'est pas fait, la référence reste la lecture de Claude, pas la tienne.
- **Les cibles de mix (−14 LUFS intégrés, −1 dBTP) sont de mémoire**, non vérifiées sur une source.
- **Un modèle contredit une règle :** `v4_05`, un ding sur une transformation de titre, alors que la règle 4 réserve les notes à la validation, à la fin et à la marque.
- **Les outils lourds ne s'installent pas automatiquement.** Séparation de la voix et transcription (~2 Go) ont été laissées hors du script de démarrage pour ne pas ralentir chaque session.
- **Le gain du skill caveman repose sur une seule question** (2 essais par version). C'est une tendance, pas une mesure publiable.
- **Les extraits ne sont pas des sons utilisables tels quels.** Ils contiennent la musique ou l'ambiance d'origine et sont normalisés. Il faudra des sons propres d'une banque de sons.

---

## 6. La suite

Par priorité :

1. **Valider les 37 sons** dans la bibliothèque de la planche de référence (filtre Rôle = « à valider », ~15 min), et trancher le cas `v4_05`. Sans ça, la référence n'est pas la tienne.
2. **Ouvrir la planche de référence une fois** dans le navigateur. Vérifier que les extraits se lancent. S'ils ne se lancent pas, la page affiche « La lecture n'a pas démarré… » : le signaler.
3. **Confirmer les deux cibles de mix** sur une source officielle (recommandations des plateformes visées), puis mettre à jour le fichier « Sample — cibles de mix ».
4. **Régénérer le PDF après les verdicts.** Les scripts de génération ne survivent pas à cette session. Soit les reconstruire (une page Playwright qui imite le tableau de bord, puis `page.pdf`, A4 paysage), soit utiliser Partager → Exporter → PDF depuis la planche.
5. **Mettre la référence à l'épreuve sur ta prochaine vidéo.** L'habiller avec les règles, puis l'analyser avec la même méthode (recette jointe à la source « Sons ») et comparer son mix et sa grammaire geste → son à la planche.
6. **Skill caveman :** le mesurer sur 5 à 10 questions variées avant de le présenter à d'autres. Supprimer la branche `claude/dreamy-knuth-dylg4z` si tu veux un dépôt propre.
