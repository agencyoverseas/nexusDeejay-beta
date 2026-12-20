# Licences des composants tiers

Composants tiers de nexusDeejay (by NexusAI Agency). Mis à jour à chaque dépendance ajoutée.

## Projets de référence (logique reprise ou réécrite)

- serato_tools — MIT — bvandrc
- serato-sync (logique réécrite) — MIT — Wendel Lemos
- serato-connect (logique réécrite) — MIT — Chris Le
- serato-to-cue (principe) — licence à vérifier

## Embarqués dans l'app (phase 1)

- Tauri et ses plugins (tauri, tauri-plugin-shell) — MIT ou Apache-2.0 — The Tauri Programme within The Commons Conservancy
- React, React DOM — MIT — Meta Platforms
- lucide-react (icônes) — ISC — Lucide Contributors
- Bibliothèque standard Python (dans le moteur) — PSF License — Python Software Foundation
- Chargeur PyInstaller (dans le moteur) — GPL-2.0 avec exception pour le chargeur : autorise la distribution d'un programme fabriqué avec PyInstaller sous n'importe quelle licence — PyInstaller Development Team

## Embarqués dans le moteur (phase 2)

- serato-tools 7.1.0 (utilisé comme dépendance : bibliothèque, crates, tags Serato) — MIT — bvandrc — https://github.com/bvandrc/serato-tools
- mutagen 1.48.1 (lecture et écriture des tags audio) — GPL-2.0 ou ultérieure — Michael Urman, Christoph Reiter et contributeurs (projet Quod Libet) — https://github.com/quodlibet/mutagen
  Remarque : depuis la bêta du 20/12/2026, l'app est distribuée à des testeurs. Le moteur embarque mutagen (GPL) : son code source est fourni sur simple demande à hello@nexusai-agency.fr (offre écrite valable 3 ans, rappelée dans l'onglet À propos). Pour une version commerciale fermée, mutagen devra être remplacé (voir docs/A_VERIFIER.md).
- tqdm 4.70.2 (dépendance de serato-tools) — MPL-2.0 et MIT — tqdm developers — https://github.com/tqdm/tqdm
- colorama 0.4.6 (dépendance de tqdm sous Windows) — BSD-3-Clause — Jonathan Hartley — https://github.com/tartley/colorama
- SQLite (via le module sqlite3 de Python) — domaine public

## Version d'essai (analyse, mode automatique, mini-fenêtre)

- numpy 2.5.5 (calcul de l'analyse) — BSD-3-Clause (et 0BSD, MIT, Zlib, CC0-1.0 pour des parties incluses) — NumPy Developers — https://numpy.org
- scipy 1.18.1 (filtres, rééchantillonnage) — BSD-3-Clause — SciPy Developers — https://scipy.org
- Plugins Tauri dialog, notification, autostart — MIT ou Apache-2.0 — The Tauri Programme within The Commons Conservancy
- @tauri-apps/plugin-dialog (interface) — MIT ou Apache-2.0 — The Tauri Programme within The Commons Conservancy
- FFmpeg 9.1 (décodeur audio minimal `nexus-ffmpeg`, recette `scripts/build_ffmpeg.sh`, compilé sans composant GPL ni « nonfree », vérifié par la recette) — LGPL-2.1 ou ultérieure — FFmpeg developers — https://ffmpeg.org
  Remarque : programme séparé, lancé par le moteur ; ses sources et la recette de compilation sont publiées avec chaque version (exigence LGPL).

### Séparateur de batterie du mode précis (`nexus-separator`, programme séparé)

- Demucs 4.1.0 (modèle hdemucs_mmi) — MIT — Alexandre Défossez / Meta Platforms — https://github.com/adefossez/demucs
- Poids du modèle hdemucs_mmi (téléchargés depuis https://huggingface.co/adefossez/Demucs-hdemucs_mmi) — MIT (licence du projet Demucs)
- PyTorch 2.16.0 (CPU) — BSD-3-Clause (avec des parties Apache-2.0, BSD-2-Clause, BSL-1.0, ISC, MIT, Zlib) — PyTorch contributors — https://pytorch.org
- julius 0.2.8, einops 0.8.2, PyYAML 6.0.5 — MIT
- huggingface_hub 2.8.0 — Apache-2.0
- lameenc 1.9.0 (importé par Demucs, jamais utilisé par le séparateur) — LGPL-3.0 ou ultérieure, module chargé dynamiquement
- sphn 0.2.1, safetensors 0.8.0 — Apache-2.0
- Autres dépendances de PyTorch (sympy, networkx, mpmath, filelock, fsspec, typing_extensions, Jinja2, MarkupSafe) — BSD, MIT ou PSF

## Outils de développement uniquement (non embarqués)

- PyAV 19.1.0 (banc d'essai du risque n°7 seulement) — BSD-3-Clause, mais sa roue embarque libx264/libx265 (GPL-2.0) : jamais livré dans l'app.

- Vite, @vitejs/plugin-react — MIT
- TypeScript — Apache-2.0
- pytest — MIT

## Bêta (20/12/2026)

- Plugins Tauri updater, process et opener (mises à jour, redémarrage, ouverture de liens) — MIT ou Apache-2.0 — The Tauri Programme within The Commons Conservancy
- Sources de FFmpeg 9.1 et recette `build_ffmpeg.sh` : jointes à chaque version sur https://github.com/agencyoverseas/nexusDeejay-beta/releases
- Sur Mac, le mode précis (Demucs, PyTorch) n'est pas inclus dans la bêta.
