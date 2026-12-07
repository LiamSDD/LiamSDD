<p align="right"><a href="https://github.com/LiamSDD">English</a> · <b>Français</b></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="LiamSDD, ingénieur sécurité applicative et infrastructure, avec l'IA au service de la défense. Je protège logiciels, serveurs et données contre des attaquants aguerris. Disponible en télétravail depuis l'UE ou le Canada, sans visa. Dans la sécurité depuis 2018. Concepteur d'Aegis et d'Uplyze." src="assets/banner-dark.svg" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stats-dark-fr.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/stats-light-fr.svg">
  <img alt="8 ans de sécurité client et serveur. Plus de 3 000 activations de licence avec Aegis. Plus de 3 ans avec des agents IA au quotidien. 3 358 tests dans mes projets open source." src="assets/stats-dark-fr.svg" width="100%">
</picture>

> **Vous recrutez un ingénieur sécurité ? Voici l'essentiel en 30 secondes.**<br>
> **Mon métier :** protéger les logiciels, les serveurs et les données. De 2018 à 2026, j'ai conçu, lancé et exploité Aegis, un packer et DRM côté serveur : il protégeait les applications de ses clients pendant que je sécurisais ses serveurs.<br>
> **Résultats :** plus de 3 000 activations de licence · pentests rémunérés et bug bounties · une infrastructure restée debout face à des attaques assistées par l'IA en 2025 et 2026 · plus de 3 ans de développement quotidien avec des agents IA<br>
> **Ce que je recherche :** un poste en sécurité applicative, produit ou infrastructure · en télétravail depuis l'UE ou le Canada, ou en hybride en France · disponible immédiatement<br>
> ▶ [Lire l'étude de cas sécurité d'Aegis](https://liamsdd.github.io/writing/aegis/?lang=fr) · [Réserver un appel de 20 minutes](https://cal.com/liamsdd/intro-call) · [liam@ozcagency.com](mailto:liam@ozcagency.com)

## Ce que je peux apporter à votre équipe

- **Protéger le logiciel côté client.** Je durcis les applications natives en C++ contre la modification et la rétro-ingénierie : contrôles d'intégrité, anti-débogage, virtualisation du code, packer sur mesure et protection renouvelée à chaque build, le tout conçu pour résister aux analyses menées avec IDA, Ghidra, Binary Ninja, x64dbg et Process Hacker.
- **Garder l'autorité côté serveur.** Licences, sessions et appareils sont validés par le serveur, lui-même protégé par la limitation de débit, une liste d'adresses IP autorisées et la sécurité au niveau des lignes (row-level security), avec un trafic chiffré de bout en bout.
- **Faire ses preuves face à de vraies attaques.** J'ai fait appel à des pentesteurs rémunérés et lancé des bug bounties sur mon propre produit. Fin 2025 et début 2026, des pentesteurs expérimentés l'ont attaqué avec des outils d'IA : l'infrastructure a tenu.
- **Mettre l'IA au service de la défense.** L'IA analyse les journaux, détecte les tentatives de crack, relit le code et réalise du fuzzing ; mes contre-mesures réagissent en temps réel.
- **Encadrer des agents IA en toute sécurité.** Plus de 3 ans de travail quotidien avec des agents IA, dont des agents automatisés déployés en production. Ils respectent des règles de sécurité que j'ai codées : aucune commande destructrice, aucune fuite de secret, aucune tâche validée sans preuve.
- **Travailler en équipe et piloter un projet.** J'ai construit Aegis avec des ingénieurs et des experts de mon réseau, je l'ai commercialisé via 4 revendeurs en France, en Asie et aux États-Unis, et je l'ai mené de bout en bout.

## Projets phares

<table>
<tr>
<td width="50%" valign="top">

### <picture><source media="(prefers-color-scheme: dark)" srcset="assets/aegis-logo-white-text.svg"><source media="(prefers-color-scheme: light)" srcset="assets/aegis-logo-black-text.svg"><img alt="Aegis" src="assets/aegis-logo-white-text.svg" height="30"></picture>
`packer` `DRM côté serveur` `anti-falsification` `C++`

<a href="assets/demos/aegis-demo-1080p60.mp4"><img src="assets/demos/aegis-loop.gif" alt="Démo Aegis : un build de jeu non protégé entre et ressort avec sept couches de protection" width="100%"></a>

Un packer et un DRM côté serveur. Les éditeurs protégeaient leurs jeux et applications Windows avec Aegis, qui les défendait contre le piratage, la modification et la rétro-ingénierie, des tentatives les plus simples aux analyses avancées sous IDA, Ghidra, Binary Ninja, x64dbg et Process Hacker. Pendant ce temps, je sécurisais les serveurs d'Aegis : deux surfaces d'attaque, un seul produit. Éprouvé par des pentesteurs rémunérés et par des attaques assistées par l'IA.

**Plus de 3 000 activations de licence** · conçu, lancé et exploité de bout en bout · de mai 2018 à oct. 2026<br>
[shieldaegis.cloud](https://shieldaegis.cloud) · [vidéo](assets/demos/aegis-demo-1080p60.mp4) · [étude de cas](https://liamsdd.github.io/writing/aegis/?lang=fr) · code source privé

</td>
<td width="50%" valign="top">

### <img src="assets/icons/delegate-mark.svg" alt="" height="36" align="absmiddle">&nbsp;[Delegate](https://github.com/LiamSDD/delegate)
`agents IA` `sécurité` `open source` `TypeScript`

<a href="assets/demos/delegate-demo-1080p60.mp4"><img src="assets/demos/delegate-full.webp" alt="Démo Delegate : une URL d'entreprise entre, des agents l'auditent en parallèle, puis Build it transforme le site en assistant testé" width="100%"></a>

Une plateforme d'agents IA dont la sécurité est inscrite dans le code, pas dans le prompt : lecteur isolé contre l'injection de prompt, règles appliquées à chaque appel d'outil, row-level security et validation humaine avant toute action sensible. Confiez-lui un objectif, le site d'une entreprise ou un dépôt GitHub : il vous rend un travail vérifié.

**2 700 tests** · fonctionne gratuitement sur des modèles libres<br>
[démo en ligne](https://trydelegate.app) · [vidéo](assets/demos/delegate-demo-1080p60.mp4) · [étude de cas](https://trydelegate.app/docs/case-study)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### <img src="assets/icons/harness-mark.svg" alt="" height="36" align="absmiddle">&nbsp;[Claude Code Harness Pro Max](https://github.com/LiamSDD/claude-code-harness-pro-max)
`sécurité` `plugin Claude Code` `open source`

<a href="assets/demos/claude-code-harness-pro-max-demo.mp4"><img src="assets/demos/claude-code-harness-pro-max-full.webp" alt="Démo du harness : il bloque rm -rf /, une clé d'API divulguée et une affirmation de tests réussis sans aucun test lancé" width="100%"></a>

Les contrôles de sécurité qui encadrent mes propres agents IA. Il bloque les commandes destructrices et les fuites de secrets avant leur exécution, plafonne les dépenses et refuse de considérer une tâche comme terminée tant qu'un test ne l'a pas prouvé.

**238 tests** · 0 dépendance · compatible avec 6 agents de code<br>
[code source](https://github.com/LiamSDD/claude-code-harness-pro-max) · [vidéo](assets/demos/claude-code-harness-pro-max-demo.mp4)

</td>
<td width="50%" valign="top">

### <img src="assets/icons/uplyze-mark.svg" alt="" height="36" align="absmiddle">&nbsp;[Uplyze](https://uplyze.ai)
`produit` `copilote IA` `automatisation`

<a href="assets/demos/uplyze-demo-1080p60.mp4"><img src="assets/demos/uplyze-full.webp" alt="Démo Uplyze : l'IA répond aux DM avec votre ton, une campagne de DM génère des leads, puis légendes, planification et statistiques" width="100%"></a>

Plateforme de croissance propulsée par l'IA pour les créateurs et les entreprises, en production avec des offres payantes : réponses et messages privés dans le ton de chaque utilisateur, contenus, planification et statistiques, via l'API officielle de Meta (application vérifiée dans le programme développeurs de Meta).

**En production**, avec offres payantes · CEO, fondateur et ingénieur IA · de juin 2025 à oct. 2026<br>
[uplyze.ai](https://uplyze.ai) · [vidéo](assets/demos/uplyze-demo-1080p60.mp4) · [étude de cas](https://liamsdd.github.io/writing/uplyze/?lang=fr)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### <img src="assets/icons/claude-ledger-mark.svg" alt="" height="36" align="absmiddle">&nbsp;[claude-ledger](https://github.com/LiamSDD/claude-ledger)
`CLI pour Claude Code` `open source` `Python`

<a href="assets/demos/claude-ledger-demo.mp4"><img src="assets/demos/claude-ledger-loop.gif" alt="Démo claude-ledger : conseils d'économies avec leur impact en dollars, sur des données d'exemple" width="100%"></a>

Visualisez précisément où partent vos tokens et vos dollars sur Claude Code, avec des économies classées par impact. Fonctionne entièrement hors ligne : aucune donnée ne quitte votre machine.

**145 tests** · 0 dépendance · hors ligne<br>
[code source](https://github.com/LiamSDD/claude-ledger) · [vidéo](assets/demos/claude-ledger-demo.mp4)

</td>
<td width="50%" valign="top">

### <img src="assets/icons/pixelpath-mark.svg" alt="" height="36" align="absmiddle">&nbsp;[pixelpath](https://github.com/LiamSDD/pixelpath)
`open source` `Python` `graphisme`

<a href="assets/demos/pixelpath-demo.mp4"><img src="assets/demos/pixelpath-loop.gif" alt="Démo pixelpath : des icônes SVG rendues en PNG transparents, sans dépendance" width="100%"></a>

Convertit des SVG en PNG nets et transparents avec la seule bibliothèque standard de Python, en analysant le XML de façon sécurisée.

**275 tests** · 0 dépendance · analyse XML sécurisée<br>
[code source](https://github.com/LiamSDD/pixelpath) · [vidéo](assets/demos/pixelpath-demo.mp4)

</td>
</tr>
</table>

<a href="assets/demos/reel.mp4"><img src="assets/posters/reel.jpg" alt="Montage de 90 secondes des projets de LiamSDD (cliquez pour lancer la vidéo)" width="100%"></a>


**Autres réalisations :** ChatFlow (réponses automatiques par IA sur Instagram, Messenger et WhatsApp) et Vocalis (création de chansons par IA à partir d'une voix utilisée avec le consentement de son auteur).

## Compétences techniques

**Sécurité :** packers et DRM côté serveur · anti-falsification et anti-débogage · virtualisation du code · cryptographie appliquée · durcissement des serveurs et des bases de données · tests d'intrusion · défense renforcée par des agents IA<br>
**Outils de rétro-ingénierie face auxquels je protège les logiciels :** IDA · Ghidra · Binary Ninja · x64dbg · Process Hacker<br>
**Au quotidien :** C++ · C · Python · TypeScript · PHP · SQL · Postgres · Next.js · React · Electron<br>
**Agents IA :** Claude Code · API Anthropic · Codex · Cursor · MCP · multi-agents · évaluations · agents automatisés encadrés par des règles de sécurité codées<br>
**Parlons-en :** concevoir un packer que les crackers attaquent sous IDA et x64dbg · garder l'autorité côté serveur quand le client n'est pas fiable · mettre l'IA au service de la défense

---

**Disponible pour un poste en sécurité** · en télétravail depuis l'UE ou le Canada, ou en hybride en France · [liam@ozcagency.com](mailto:liam@ozcagency.com) · [réserver un appel](https://cal.com/liamsdd/intro-call) · [portfolio](https://liamsdd.github.io/?lang=fr)
