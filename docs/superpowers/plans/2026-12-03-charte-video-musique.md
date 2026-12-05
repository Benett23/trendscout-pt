# Charte Vidéo Musique — plan de construction

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Livrer la charte vidéo musique de Chris (mascotte Nova, trois formats, fiches par style), un pipeline Python + ffmpeg qui monte une vidéo sur le rythme d'un morceau, et un skill qui applique le tout à chaque nouvelle demande.

**Architecture:** Un paquet Python `video_musique/` aux modules courts et indépendants (analyse du rythme → plan de coupes → rendu par format → signature), testés avec pytest sur des médias synthétiques générés par ffmpeg. Les livrables non-code (fiche Nova, fiches styles, charte, skill) vivent dans `video-musique/docs/` et sont vérifiés par un test de structure ou par Chris.

**Tech Stack:** Python 3, librosa 0.11 (installé), ffmpeg/ffprobe, pytest, police Inter (`/usr/share/fonts/opentype/inter/Inter-Medium.otf`), API Pexels, outil IA d'images connecté (ElevenLabs creative en priorité).

**Spec:** `docs/superpowers/specs/2026-12-03-charte-video-musique-design.md`

> Emplacement : ce dépôt (trendscout-pt) n'a pas de lien avec le projet ; tout est isolé sous `video-musique/` pour pouvoir être déplacé vers un dépôt dédié sans modification.

## Global Constraints

- Sources autorisées uniquement : banques libres (Pexels, Pixabay) + génération IA. Jamais d'extrait d'une vidéo de référence ni d'image protégée.
- Chaque plan importé a une entrée de provenance (source, URL, auteur, licence) dans `sources/provenance.json`.
- Les plans libres ne montrent jamais de visage net.
- Formats : 9:16 = 1080×1920, 16:9 = 1920×1080, 25 i/s, H.264 + AAC.
- Durées : 9:16 = extrait de 30 à 45 s ; 16:9 = morceau complet.
- Rythme Clip : coupe toutes les 8 temps en couplet, toutes les 4 temps en refrain ; transition = 1 image noire ou blanche.
- Signature : texte « Chris », Inter Medium, blanc #FFFFFF sur noir doux #111111, flou → net, 1,5 s, identique sur toutes les vidéos.
- Budget IA : ~6 plans générés par vidéo ; aucune génération avant validation de la liste des plans par Chris.
- Dossier par morceau : `audio/`, `sources/`, `ia/`, `montage/`, `export/`.

## Review Focus

1. Tempo détecté au double ou à la moitié (drill à 140 lu 70) → `analyse_track` accepte un `bpm` forcé qui prime ; test `test_bpm_force_prime`.
2. Morceau plus court que 30 s → l'extrait 9:16 prend tout le morceau sans planter ; test `test_extrait_morceau_court`.
3. Moins de plans que de coupes → les plans sont réutilisés en boucle dans l'ordre ; test `test_plans_reutilises`.
4. Source horizontale dans un rendu vertical (et l'inverse) → recadrage centré sans bandes noires ; test `test_recadrage_sans_bandes`.
5. Chemins avec espaces ou accents (« Mon morceau été.wav ») → rendu sans erreur ; test `test_chemin_accents`.

---

### Task 0: Débloquer l'environnement (manuel, avec Chris)

- [ ] **Step 1:** Appeler `get_environment`, puis proposer à Chris d'ajouter les hôtes `api.pexels.com`, `videos.pexels.com`, `images.pexels.com`, `pixabay.com`, `cdn.pixabay.com` (update_environment ou create_environment selon ce qu'indique get_environment).
- [ ] **Step 2:** `request_credential` pour l'hôte `api.pexels.com`, en-tête `Authorization`, sans préfixe.
- [ ] **Step 3:** Vérifier : `curl -s -o /dev/null -w "%{http_code}" "https://api.pexels.com/videos/search?query=night+street&per_page=1"` → `200`.
- [ ] **Step 4:** Charger les outils d'image IA (`ToolSearch "ElevenLabs creative_generate_image"`) et lire `creative_get_model_guide` pour un modèle qui accepte des images de référence (cohérence de personnage). Noter le modèle retenu dans `video-musique/docs/outils.md`. Commit.

### Task 1: Signature de fin

**Files:**
- Create: `video-musique/video_musique/__init__.py`, `video-musique/video_musique/signature.py`, `video-musique/video_musique/media.py`
- Test: `video-musique/tests/test_signature.py`, `video-musique/tests/conftest.py`

**Interfaces:**
- Produces: `FORMATS: dict[str, tuple[int,int]] = {"9:16": (1080,1920), "16:9": (1920,1080)}`, `FPS = 25` (dans `media.py`) ; `probe(path) -> dict` (durée s, largeur, hauteur, fps) ; `render_signature(out: Path, fmt: str) -> Path`.
- `conftest.py` fournit les fixtures `click_track(bpm=120, seconds=40)` (WAV de clics générés par ffmpeg `aevalsrc`) et `color_clip(w, h, seconds, color)`.

- [ ] **Step 1:** Écrire `test_signature_format` : pour `"9:16"` et `"16:9"`, `probe()` donne la taille de `FORMATS[fmt]`, `fps == 25`, `abs(duree - 1.5) < 0.05`.
- [ ] **Step 2:** Écrire `test_signature_flou_vers_net` : l'image à 0,1 s a une variance de Laplacien plus faible que celle à 1,4 s (net à la fin).
- [ ] **Step 3:** `cd video-musique && python -m pytest tests/test_signature.py -v` → FAIL (module absent).
- [ ] **Step 4:** Implémenter : fond `color=c=0x111111`, `drawtext` fontfile Inter-Medium, texte « Chris », blanc, centré, taille = 6 % de la hauteur, `boxblur` animé de 20 px à 0 en ease-out, piste audio silencieuse.
- [ ] **Step 5:** Relancer → PASS. Commit `feat(video-musique): signature de fin`.

### Task 2: Analyse du morceau

**Files:**
- Create: `video-musique/video_musique/analyse.py`
- Test: `video-musique/tests/test_analyse.py`

**Interfaces:**
- Produces: `@dataclass Track(path: Path, bpm: float, beats: list[float], duree: float)` ; `analyse_track(path: Path, bpm: float | None = None) -> Track`.

- [ ] **Step 1:** Tests : `test_bpm_detecte` (clics à 120 BPM → `abs(bpm-120) < 1.5`, temps espacés de 0,5 s ± 0,03) ; `test_bpm_force_prime` (`bpm=140` sur un fichier à 70 → `bpm == 140`, temps espacés de 60/140) ; `test_chemin_accents` (fichier `Mon morceau été.wav`).
- [ ] **Step 2:** Lancer → FAIL.
- [ ] **Step 3:** Implémenter avec `librosa.beat.beat_track`. Si `bpm` est fourni, recaler la grille sur le premier temps détecté avec la période 60/bpm.
- [ ] **Step 4:** Lancer → PASS. Commit.

### Task 3: Plan de coupes

**Files:**
- Create: `video-musique/video_musique/decoupe.py`
- Test: `video-musique/tests/test_decoupe.py`

**Interfaces:**
- Consumes: `Track`.
- Produces: `@dataclass Section(debut: float, fin: float, type: Literal["couplet","refrain"])` ; `@dataclass Cut(debut: float, fin: float, section: str)` ; `plan_cuts(track: Track, sections: list[Section] | None, fmt: str) -> list[Cut]` ; `choisir_extrait(track, sections) -> tuple[float, float]`.

- [ ] **Step 1:** Tests : `test_coupes_couplet_8_temps` et `test_coupes_refrain_4_temps` (à 120 BPM, coupes de 4,0 s et 2,0 s) ; `test_extrait_9_16_entre_30_et_45` (commence sur un temps, contient le premier refrain s'il existe) ; `test_extrait_morceau_court` (morceau de 20 s → extrait = 0 à 20) ; `test_sans_sections` (tout est traité comme couplet).
- [ ] **Step 2:** Lancer → FAIL.
- [ ] **Step 3:** Implémenter. Sans sections, `choisir_extrait` commence au temps le plus proche de 25 % de la durée.
- [ ] **Step 4:** Lancer → PASS. Commit.

### Task 4: Rendu du format Clip

**Files:**
- Create: `video-musique/video_musique/rendu_clip.py`
- Test: `video-musique/tests/test_rendu_clip.py`

**Interfaces:**
- Consumes: `Cut`, `FORMATS`, `FPS`, `probe`, `render_signature`.
- Produces: `render_clip(cuts: list[Cut], plans: list[Path], audio: Path, out: Path, fmt: str, look: Literal["nb","neon"] = "nb") -> Path`.

- [ ] **Step 1:** Tests : `test_duree_et_format` (durée = somme des coupes + 1,5 ± 0,1 s, taille et fps du format) ; `test_plans_reutilises` (3 plans pour 8 coupes → aucune erreur) ; `test_recadrage_sans_bandes` (source 1920×1080 en 9:16 → aucune bande noire sur les bords) ; `test_transition_une_image` (une image presque noire ou presque blanche à chaque frontière de coupe).
- [ ] **Step 2:** Lancer → FAIL.
- [ ] **Step 3:** Implémenter : recadrage centré `scale` + `crop`, look `nb` = désaturation + contraste 1,3 ; `neon` = teinte bleu froid ; grain `noise=alls=12:allf=t` ; concaténation, puis la signature, puis l'audio coupé sur l'extrait.
- [ ] **Step 4:** Lancer → PASS. Commit.

### Task 5: Rendu Session studio et Logiciel en 3D

**Files:**
- Create: `video-musique/video_musique/rendu_studio.py`, `video-musique/video_musique/rendu_ecran3d.py`
- Test: `video-musique/tests/test_rendu_studio.py`, `video-musique/tests/test_rendu_ecran3d.py`

**Interfaces:**
- Produces: `render_studio(video: Path, incrustations: list[tuple[Path, float, float]], texte: str | None, audio: Path, out: Path, fmt: str) -> Path` (incrustation = image, début, fin) ; `render_ecran3d(capture: Path, audio: Path, out: Path, fmt: str) -> Path`.

- [ ] **Step 1:** Tests studio : format, durée (audio + 1,5 s), image plus chaude que la source (moyenne R/B plus élevée), incrustation visible entre son début et sa fin.
- [ ] **Step 2:** Tests 3D : format, fond noir sur les bords, image monochrome (saturation moyenne < 0,05), l'image à la fin est plus grande que celle du début (mouvement lent vers l'avant).
- [ ] **Step 3:** Lancer → FAIL.
- [ ] **Step 4:** Implémenter. Studio : `colortemperature` chaude, `overlay` avec `enable=between()`, texte manuscrit en option. 3D : `perspective` (point de vue rasant), `hue=s=0`, `zoompan` lent de 1,0 à 1,15 sur toute la durée, fond #000.
- [ ] **Step 5:** Lancer → PASS. Commit.

### Task 6: Recherche de plans libres

**Files:**
- Create: `video-musique/video_musique/sources.py`
- Test: `video-musique/tests/test_sources.py`

**Interfaces:**
- Produces: `@dataclass Asset(url: str, source: str, auteur: str, licence: str, page: str)` ; `chercher_pexels(requete: str, orientation: Literal["portrait","landscape"], n: int) -> list[Asset]` ; `telecharger(assets, dossier: Path) -> list[Path]` (complète `provenance.json`).

- [ ] **Step 1:** Tests avec une réponse Pexels simulée (monkeypatch de la requête HTTP) : les champs sont bien lus, la licence vaut `"Pexels License"`, `provenance.json` contient une entrée par fichier ; un test `test_cle_absente` lève une erreur claire si la clé est absente.
- [ ] **Step 2:** Lancer → FAIL. Step 3 : implémenter (`urllib`, aucune dépendance en plus). Step 4 : PASS. Commit.

### Task 7: Fiche de Nova (avec Chris)

**Files:**
- Create: `video-musique/docs/nova.md`, `video-musique/docs/nova/*.png`

- [ ] **Step 1:** Générer 4 variantes du look selon la spec (personne réaliste, crâne rasé, trait de peinture bleu #0A3BFF sous l'œil, masque blanc mat ou en verre dépoli, rendu cinéma, grain). Les montrer à Chris. **Stop : Chris choisit.**
- [ ] **Step 2:** À partir du choix, générer la série de référence : face, profil, de dos, mains, masque porté, masque retiré.
- [ ] **Step 3:** Écrire `nova.md` : description, prompt de base, règle d'apparition (masquée, masque retiré au dernier refrain ou au drop), liste des images de référence. Chris valide. Commit.

### Task 8: Fiches par style

**Files:**
- Create: `video-musique/docs/styles/{drill,afro,rnb,rap-melodique,lofi,electro}.md`
- Test: `video-musique/tests/test_fiches_styles.py`

- [ ] **Step 1:** Test : chaque fiche existe et contient les titres `## Couleurs`, `## Lieux`, `## Figurants`, `## Densité de coupes`, `## Prompts IA`, `## Mots-clés de recherche`, `## Format conseillé`.
- [ ] **Step 2:** FAIL. Step 3 : rédiger les 6 fiches (toujours avec Nova et sans visage net dans les plans libres). Step 4 : PASS. Commit.

### Task 9: Orchestration d'un morceau

**Files:**
- Create: `video-musique/video_musique/morceau.py`, `video-musique/produire.py` (ligne de commande)
- Test: `video-musique/tests/test_morceau.py`

**Interfaces:**
- Produces: `analyser_reference(video: Path, dossier: Path) -> dict` (instants de coupe via `select='gt(scene,0.3)'`, planche de 16 images clés dans `montage/reference.jpg` ; la vidéo n'est jamais copiée dans `sources/`) ; `preparer(dossier: Path, style: str, bpm: float | None, sections: list[Section] | None, reference: Path | None = None) -> Path` (crée l'arborescence, analyse, écrit `montage/liste_plans.md` pour validation) ; `produire(dossier: Path, fmt_list: list[str], format_video: Literal["clip","studio","ecran3d"]) -> list[Path]`.

- [ ] **Step 1:** Test de bout en bout sur des médias synthétiques : `preparer` crée les 5 sous-dossiers et `liste_plans.md` ; `produire` sort `export/*_9x16.mp4` et `export/*_16x9.mp4` aux bons formats.
- [ ] **Step 2:** FAIL. Step 3 : implémenter. Step 4 : `python -m pytest -q` en entier → PASS. Commit.

### Task 10: Charte publiée et skill

**Files:**
- Create: `video-musique/charte/charte-video-musique.html`, `video-musique/skill/charte-video-musique/SKILL.md`

- [ ] **Step 1:** Charger le skill `artifact-design`, construire la page de la charte (mentalité, Nova, trois formats, rythme, signature, interdits, fiches par style, méthode par morceau), dans l'esprit de la Charte Évidence. La publier comme Artifact.
- [ ] **Step 2:** Écrire `SKILL.md` au même gabarit que `charte-evidence` : déclencheur (« toute vidéo de production ou d'illustration musicale »), règles, étapes 1 à 6 de la méthode, appels au pipeline, points de validation de Chris.
- [ ] **Step 3:** Chris relit la charte et le skill. Commit.

### Task 11: Premier morceau réel (avec Chris)

- [ ] **Step 1:** Chris envoie l'audio, le style et, en option, les minutages, les paroles et une référence. `preparer`, puis lui montrer `liste_plans.md`. **Stop : validation.**
- [ ] **Step 2:** Générer environ 6 plans IA avec Nova, chercher les plans libres, `produire`. Montrer les exports à Chris. Corriger, puis commit des réglages retenus (pas des médias).
