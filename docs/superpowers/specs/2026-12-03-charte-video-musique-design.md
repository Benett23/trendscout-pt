# Charte Vidéo Musique — document de conception

Date : 2026-12-03 · Statut : en attente d'approbation finale

## 1. Intention et pourquoi

Chris veut une charte qui encadre **toutes ses vidéos de production et d'illustration musicale**, dans la même mentalité que la *Charte Évidence* (premium, minimaliste, émotionnelle, inspirée du studio tekiyo), et une **méthode répétable** : à chaque morceau, Chris donne un style musical ; Claude récupère et génère les images/vidéos adaptées, les découpe et monte la vidéo.

Chris n'est pas professionnel du motion : la charte doit porter le savoir-faire (rythme, cadrage, lumière) à sa place.

Style visé (choix de Chris) : **visualiseurs façon vrai clip tourné avec des artistes** — des personnes à l'écran, une impression de tournage réel, pas des formes abstraites ni une forme d'onde sur pochette.

## 2. Objectifs

- Une charte écrite, publiée comme la Charte Évidence (document partageable), sœur de celle-ci.
- Une fiche « recette » par style musical (couleurs, lieux, type de personne, densité de coupes, prompts IA, mots-clés de recherche).
- Un pipeline de production : style + morceau audio → vidéo montée sur le rythme, avec signature de fin identique.
- Une fiche personnage de la mascotte : apparence, style vestimentaire, attitude, images de référence validées, prompt de base.
- Un skill réutilisable (comme `charte-evidence`) pour que chaque future session applique la charte et le pipeline.

## 3. Non-objectifs

- Pas de distribution, publication automatique ni planification sur les réseaux.
- Pas de clips tournés en vrai (pas de logistique de tournage).
- Pas d'outil graphique/app : la production se fait par Claude, à la demande.

## 4. Anti-objectifs (échec même si ça « marche »)

- Utiliser des images ou vidéos protégées par le droit d'auteur (exclu : publier = diffuser ; risque de retrait et d'avertissement de chaîne).
- Un rendu « banque d'images » générique ou clipart — contraire à la Charte Évidence.
- Une forme d'onde/spectre posée sur une pochette (jugé daté).
- Une mascotte qui change de visage d'une vidéo à l'autre : l'identité visuelle repose sur sa reconnaissance.

## 5. Contraintes

- **Sources autorisées uniquement** : banques libres (Pexels, Pixabay, éventuellement Mixkit/Coverr) + génération IA.
- **Mascotte** : un personnage fictif créé par IA, le même dans presque toutes les vidéos (choix de Chris, remplace « un visage différent par morceau »). Exige un outil IA capable de reproduire un personnage à partir d'images de référence.
- **Réseau de la session cloud** : les sites d'images (Pexels, Pixabay, Unsplash, Wikimedia) sont actuellement refusés par le proxy → il faut autoriser les hôtes et fournir une clé API Pexels (via le formulaire de secret, jamais dans le chat).
- **Outils présents** : ffmpeg/ffprobe disponibles. Pas de bibliothèque d'analyse audio (librosa absente) — installable via pip.
- **IA** : génération d'images et de courts clips via un connecteur (ElevenLabs creative disponible ; Kling non connecté). Les générations coûtent des crédits.
- **Charte Évidence en vigueur** : un seul accent, une seule police, grain/texture, ease-out 400–800 ms, flou → net, un mot par plan pour les accroches, signature identique à la fin.

## 6. Approches envisagées

1. **100 % banques libres** — rapide, gratuit ; mais rendu générique, contraire à « jamais de stock ».
2. **100 % IA** — unique et cohérent ; mais coûteux en crédits, mouvement moins naturel.
3. **Mélange (retenu par Chris)** — images/plans clés de l'artiste générés par IA (identité, visage du morceau) + plans libres pour le mouvement, les lieux et les textures ; montage sur le rythme avec ffmpeg.

## 7. Ce qui est décidé

- Approche 3 (mélange).
- Rendu clip : une personne à l'écran dans chaque vidéo ; plans de performance (chant, gestes, regard caméra, silhouette).
- Une mascotte IA récurrente, présente dans presque toutes les vidéos ; c'est l'identité visuelle de la chaîne. Sa conception (fiche personnage + images de référence) est le premier livrable.
- Concept retenu : **« Nova au masque »** (mélange choisi par Chris). Personnage réaliste, crâne rasé, trait de peinture bleu accent sous l'œil ; porte un masque minimaliste blanc mat / verre dépoli. Proposition de Claude : masquée la majeure partie du clip, elle retire le masque à un moment clé (dernier refrain ou drop) — le visage révélé est rare, ce qui crée l'émotion et limite les plans où le visage doit rester identique.
- Les plans libres ne montrent jamais de visage net (mains, foules, lieux, silhouettes), pour ne pas concurrencer la mascotte.
- Rendu cinéma : grain argentique, faible profondeur de champ, lumière naturelle ou néon selon le style, points de vue inhabituels.
- Rythme : couplets en plans larges et lents (coupe ~8 temps), refrains serrés (coupe ~4 temps), un mot par plan pour les accroches ; signature de fin identique sur toutes les vidéos.
- Une fiche recette par style musical.

## 7 bis. Trois formats de vidéo (validés par Chris après analyse de 3 vidéos de référence)

1. **Clip** (réf. clip de rue nocturne) — Nova au masque en performance, figurants/foule, noir et blanc très contrasté ou néon selon le style, caméra épaule en légère contre-plongée ; coupes calées sur 8 temps en couplet, 4 en refrain ; transitions par image noire ou blanche d'une frame ; paroles en petit texte centré. Matière : IA + plans libres.
2. **Session studio** (réf. chambre-studio ambrée) — un plan quasi continu du studio de Chris filmé au téléphone, lumière chaude tungstène, pénombre ; incrustations de captures de plugins / de l'écran du logiciel et petit texte manuscrit. Matière : vidéo fournie par Chris.
3. **Logiciel en 3D** (réf. écran incliné sur fond noir) — enregistrement d'écran du projet de Chris, mis en perspective (point de vue rasant), monochrome sur fond noir, un seul mouvement lent, pistes qui prennent du relief. Matière : enregistrement d'écran fourni par Chris.

Les trois finissent par la même signature « Chris ». Les vidéos de référence ne sont jamais réutilisées dans les montages.

## 8. Décisions complémentaires (validées par Chris le 2026-12-03)

- Pas de synchro labiale au départ : Nova est présente (regard, gestes, attitude), elle ne chante pas à l'écran.
- Budget : ~6 plans IA par vidéo, le reste en plans libres ; le 16:9 réutilise et réordonne les plans du 9:16.
- Chris fournit : fichier audio + style ; paroles et minutages des refrains si possible (sinon détection automatique, moins fiable).
- Vidéo de référence (facultative, certains morceaux seulement) : Chris peut joindre un exemple de vidéo. Elle sert uniquement d'inspiration — rythme des coupes, cadrages, lumière, ambiance — analysée (images clés, rythme de montage) pour en tirer la liste des plans. Aucun extrait de cette vidéo n'est réutilisé dans le montage. De préférence en fichier : les liens YouTube/Instagram ne sont pas lisibles depuis la session cloud.
- Validation : Chris valide la liste des plans (et le look) avant toute dépense de crédits, puis le montage final.
- Styles de départ : drill, afro, R&B, rap mélodique, lo-fi, électro.
- Signature de fin : « Chris », Inter Medium, blanc sur noir doux #111, flou → net, 1,5 s, identique sur toutes les vidéos.
- Formats (proposition de Claude, non contestée) : 9:16 et 16:9, 1080p, 24/25 i/s ; extrait 30–45 s en 9:16, morceau complet en 16:9.
- Dossier de production par morceau : `audio/`, `sources/` (avec provenance et licence de chaque plan), `ia/`, `montage/`, `export/`.

## 9. Laissé au constructeur

- Choix exact des outils IA et des modèles selon disponibilité et coût.
- Script de montage (structure, nommage, paramètres ffmpeg).
- Bibliothèque d'analyse du rythme.
- Mise en page et publication du document de charte.
