<p align="right"><a href="https://github.com/LiamSDD">English</a> · <b>Français</b></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="LiamSDD, ingénieur sécurité applicative et infrastructure, défense renforcée par des agents IA de pointe. Cyber Security, AI Engineer, protection logicielle, hardening serveur, défense assistée par IA. Disponible en télétravail depuis l'UE ou le Canada, sans visa. Dans la sécurité depuis 2018. Concepteur d'Aegis." src="assets/banner-dark.svg" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stats-dark-fr.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/stats-light-fr.svg">
  <img alt="8 ans, un produit, de 2018 à 2026. Plus de 3 000 activations de licence. 4 revendeurs sur 3 continents. 3 358 tests dans mon open source." src="assets/stats-dark-fr.svg" width="100%">
</picture>

**Ingénieur sécurité applicative et infrastructure · Défense renforcée par des agents IA de pointe** · Cyber Security · AI Engineer

> **Vous recrutez un ingénieur sécurité ? Voici l'essentiel en 30 secondes.**<br>
> **Mon métier :** protéger serveurs, infrastructures commerciales et logiciels contre tous les attaquants aguerris, assistés par l'IA ou non. De 2018 à 2026, j'ai conçu, lancé et exploité Aegis (lancé sous le nom Kube Packer, puis Delta DRM), un packer et DRM côté serveur : il protégeait les applications de ses clients pendant que je sécurisais ses serveurs.<br>
> **Résultats :** plus de 3 000 activations de licence · 4 revendeurs sur 3 continents · pentests rémunérés et bug bounties · une infrastructure restée debout face à des attaques assistées par l'IA en 2025 et 2026 · de vrais attaquants, concurrents compris, stoppés en production<br>
> **Ma façon de travailler :** plus de 3 ans avec l'IA au quotidien, avec une flotte d'agents IA que je construis, utilise et opère · autodidacte en sécurité, accompagné par des mentors indépendants · j'apprends sur le terrain, en faisant<br>
> **Ce que je recherche :** un poste en sécurité applicative, produit ou infrastructure · en télétravail depuis l'UE ou le Canada, ou en hybride en France · disponible immédiatement<br>
> ▶ [Lire l'étude de cas sécurité d'Aegis](https://liamsdd.github.io/writing/aegis/?lang=fr) · [liam@ozcagency.com](mailto:liam@ozcagency.com)

## Ce que je peux apporter à votre équipe

- **Protéger le logiciel côté client.** Je durcis les applications natives en C++ contre la modification et la rétro-ingénierie. Pentesté depuis le mode utilisateur par des attaquants aguerris, le client d'Aegis a résisté aux attaques DMA et cold boot et aux pilotes EFI signés chargés au démarrage. Son code était virtualisé sur un jeu d'instructions (ISA) sur mesure : impossible d'extraire du texte en clair de la RAM ou de le tracer avec un hyperviseur. Autour : contrôles d'intégrité, anti-débogage, surveillance des threads, effacement des tampons sensibles, packer sur mesure et protection renouvelée à chaque build, face à IDA, Ghidra, Binary Ninja, x64dbg et Process Hacker. Conçu avec une expérience concrète de VMProtect Ultimate, Obsidium Premium et Enigma Protector.
- **Garder l'autorité côté serveur.** La validation des licences et la liaison aux appareils se font sur le serveur, derrière le contrôle des requêtes, la limitation de débit, une liste d'adresses IP autorisées, le suivi des abus et la sécurité au niveau des lignes (row-level security), avec un trafic chiffré de bout en bout jusqu'au serveur interne.
- **Une cryptographie standard, appliquée avec soin.** AES-GCM, échange de clés X25519 et P-256, clés de chiffrement et de MAC séparées, MAC vérifié avant tout déchiffrement, HMAC, KMAC et SHA-512. Solide en cryptographie appliquée et à l'aise avec la cryptographie post-quantique.
- **Faire ses preuves face à de vraies attaques.** J'ai fait appel à des pentesteurs rémunérés et lancé des bug bounties sur mon propre produit. Fin 2025 et début 2026, des pentesteurs aguerris ont attaqué l'infrastructure avec l'IA : elle a tenu.
- **Stopper de vrais attaquants en temps réel.** En production, mes agents IA et mes outils de surveillance côté client et serveur ont stoppé de vrais attaquants en temps réel : pas seulement des pentesteurs rémunérés, mais aussi des concurrents et des acteurs malveillants qui tentaient de s'introduire et de saboter l'activité, souvent fortement assistés par des agents IA et des modèles jailbreakés. Habitué à travailler dans l'adversité et à agir de façon décisive.
- **Mettre l'IA au service de la défense.** L'IA analyse les journaux, trie et classe les tentatives de crack, relit le code et réalise du fuzzing ; mes contre-mesures réagissent en temps réel.
- **Encadrer des agents IA en toute sécurité.** Plus de 3 ans avec l'IA au quotidien. Je construis, utilise et opère une flotte d'agents IA qui démultiplient ma production, et ceux que je déploie respectent des règles de sécurité que j'ai codées : aucune commande destructrice, aucune fuite de secret, aucune tâche validée sans preuve.
- **Apprendre vite, seul ou en équipe.** Autodidacte en sécurité, accompagné par des mentors indépendants : j'apprends sur le terrain, en faisant. J'ai construit Aegis avec des ingénieurs et des experts de mon réseau, je l'ai commercialisé via 4 revendeurs sur 3 continents (France, Asie et États-Unis), et je l'ai mené de bout en bout.

## Projets phares

La sécurité d'abord : Aegis et Delegate. Les autres projets montrent l'étendue de mon travail d'ingénieur, des outils open source pour agents de code IA à un produit IA en production.

<table>
<tr>
<td width="50%" valign="top">

### <picture><source media="(prefers-color-scheme: dark)" srcset="assets/aegis-logo-white-text.svg"><source media="(prefers-color-scheme: light)" srcset="assets/aegis-logo-black-text.svg"><img alt="Aegis" src="assets/aegis-logo-white-text.svg" height="30"></picture>
`packer` `DRM côté serveur` `anti-falsification` `C++`

<a href="assets/demos/aegis-demo-1080p60.mp4"><img src="assets/demos/aegis-loop.gif" alt="Démo Aegis : un build de jeu non protégé entre et ressort avec sept couches de protection" width="100%"></a>

Un packer et un DRM côté serveur, lancé sous le nom Kube Packer, puis Delta DRM, puis Aegis. Les éditeurs protégeaient leurs jeux et applications Windows avec Aegis, qui les défendait contre le piratage, la modification et la rétro-ingénierie, des tentatives les plus simples aux analyses avancées sous IDA, Ghidra, Binary Ninja, x64dbg et Process Hacker. Pendant ce temps, je sécurisais les serveurs d'Aegis : deux surfaces d'attaque, un seul produit. Éprouvé par des pentesteurs rémunérés, des bug bounties et des attaques assistées par l'IA ; de vrais attaquants stoppés en temps réel.

**Plus de 3 000 activations de licence** · 4 revendeurs sur 3 continents · conçu, lancé et exploité de bout en bout · de mai 2018 à oct. 2026<br>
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

**Sécurité applicative (AppSec) :** revue de code sécurité · fuzzing · authentification et sessions · systèmes de licences et DRM · défense contre l'injection de prompt<br>
**Protection logicielle :** anti-falsification · anti-débogage · packer sur mesure · VMProtect · Obsidium · Enigma Protector · virtualisation sur ISA sur mesure · résistance DMA et cold boot · anti-traçage par hyperviseur · builds polymorphes<br>
**Sécurité de l'infrastructure :** durcissement des serveurs · limitation de débit · liste d'adresses IP autorisées · détection des abus · chiffrement de bout en bout<br>
**Cryptographie :** AES-GCM · X25519 · P-256 · HMAC · KMAC · SHA-512 · post-quantique (PQC), à l'aise<br>
**Détection et réponse :** analyse des journaux en temps réel · classification des tentatives de crack · réponse à incident en temps réel<br>
**Sécurité IA et agents :** sécurité des LLM et des agents · garde-fous pour agents · règles appliquées à chaque appel d'outil · Claude Code · API Claude · OpenAI Codex · Google Antigravity · Kimi · MCP · orchestration multi-agents<br>
**Langages :** C · C++ · TypeScript · JavaScript · Node.js · Python · PHP · SQL<br>
**Données et plateformes :** PostgreSQL · row-level security · MySQL · MongoDB · Supabase · Neon · Next.js · React · Electron · API REST · CI/CD<br>
**Outils de rétro-ingénierie face auxquels je protège les logiciels :** IDA · Ghidra · Binary Ninja · x64dbg · Process Hacker<br>
**Parlons-en :** concevoir un packer que les crackers attaquent sous IDA et x64dbg · garder l'autorité côté serveur quand le client n'est pas fiable · stopper de vrais attaquants en temps réel avec des agents IA et de la surveillance

---

**Disponible pour un poste en sécurité** · en télétravail depuis l'UE ou le Canada, ou en hybride en France · [liam@ozcagency.com](mailto:liam@ozcagency.com) · [portfolio](https://liamsdd.github.io/?lang=fr)
