# The Personal AI Assistant Playbook
## Construire, optimiser et faire évoluer son assistant IA personnel

**Version 0.3 — 26 décembre 2026 — brouillon communautaire francophone**

Un assistant personnel ne se résume pas à un modèle performant ou à un prompt système interminable. Il faut organiser son environnement de travail, lui apprendre à mobiliser le bon contexte, lui donner des outils utiles et vérifier son comportement dans la durée.

Ce guide propose une démarche indépendante des plateformes. Elle s'adresse autant aux utilisateurs d'un assistant hébergé qu'aux personnes qui construisent leur propre système. Les fonctionnalités citées ne sont pas universelles : vérifiez ce que votre assistant peut réellement faire.

## Prise en main : construire son assistant, pas simplement ouvrir un compte

Ce parcours est conçu pour des utilisateurs curieux de technique. On peut le suivre progressivement sur quelques jours : pas besoin d'installer un serveur avant d'avoir trouvé un premier usage utile.

### Étape 1 — Découvrir l'environnement

Créez ou ouvrez votre assistant, choisissez son nom si la plateforme le permet, repérez les paramètres de personnalisation, de mémoire, de confidentialité, les espaces de discussion, les outils et le store éventuel. Demandez-lui de vous guider dans son propre environnement, plutôt que de deviner seul son fonctionnement. Utilisez les **prompts 01 et 05** : inventaire réel des capacités, accès et limites. Commencez sans connecter toutes vos données.

### Étape 2 — Faire connaissance

Si vous venez d'un autre assistant, importez un instantané relu de votre mémoire (prompts **30–32**, chapitre 4). Si vous partez de zéro, demandez à votre assistant de vous interviewer progressivement (prompt **38**). Puis validez votre profil et vos préférences de communication (prompts **03 et 29**). Ce qui est déjà connu n'a pas à être redemandé.

### Étape 3 — Trouver vos premiers usages

Une fois le profil compris, demandez à l'assistant d'identifier à quoi il pourrait vous être utile dans votre quotidien et de rechercher sur le Web des cas d'usage pertinents pour vous (prompt **39**). Choisissez trois tâches concrètes, dont une simple réalisable immédiatement. Définissez son mandat, les autorisations et les instructions permanentes (prompts **02, 04 et 40**).

### Étape 4 — Expérimenter et organiser

Réalisez les tâches choisies avec lui. Donnez-lui un retour sur la forme et le fond. Si un sujet devient durable ou complexe, créez un espace ou un bot dédié (prompts **43–44**, chapitre 3). Évitez de multiplier les conversations parallèles pour des besoins ponctuels.

### Étape 5 — Étendre les capacités

Explorez le store et les MCP en fonction des besoins constatés. Partagez les liens intéressants avec l'assistant, demandez-lui une analyse de compatibilité et de sécurité, puis laissez-le vous accompagner dans l'installation, voire la réaliser si son environnement et vos permissions le permettent (prompts **41–42**, chapitre 5). Testez un connecteur à la fois.

### Étape 6 — Automatiser puis optimiser

Lorsque les usages manuels sont fiables, transformez les tâches répétées en skills ou routines. Ajoutez une automatisation bornée, mesurez l'intérêt réel, puis vérifiez les comportements (prompts **14–15, 19–20 et 23**). Ne passez à une mémoire externe ou à une architecture avancée que si cela répond à un besoin.

**Principe :** prenez votre assistant comme copilote de sa propre configuration. Demandez-lui régulièrement ce qu'il peut faire, ce qui lui manque, comment améliorer un usage ou quelle solution technique il recommande. Ses réponses doivent néanmoins être vérifiées, notamment sur ses capacités et ses permissions.

Les prompts sont dans [PROMPTS.md](PROMPTS.md). Le parcours indique lesquels utiliser à chaque étape ; les numéros restent stables pour permettre de retrouver les versions précédentes. Ne collez pas l'intégralité du recueil dans vos instructions permanentes.

## 1. Trois niveaux de maturité

| Niveau | Objectif | Capacités à envisager |
|---|---|---|
| 1 — Personnalisé | Obtenir des réponses adaptées et fiables | Mandat, instructions, profil, mémoire native si disponible, projets |
| 2 — Augmenté | Réutiliser des méthodes et agir dans des outils | Skills ou procédures, accès documentaires et connecteurs, routines avec contrôle |
| 3 — Persistant | Préserver le contexte et maîtriser l'initiative dans le temps | Mémoire externe, provenance, accès minimaux, portabilité, évaluation et automatisations |

Ne passez pas au niveau suivant pour le plaisir de complexifier votre environnement. Un assistant simple, bien réglé, peut être plus utile qu'un agent richement outillé que vous ne contrôlez plus.

## 2. Définir les missions, les tâches et les limites

Avant de parler d'architecture, décrivez les tâches réellement utiles, la personnalité souhaitée, les limites et le comportement en cas de doute. Une préférence de ton n'est pas une permission d'agir.

- Définir trois à cinq missions concrètes, et ce qui n'en fait pas partie.
- Séparer préférence de communication, personnalité, priorités et règles critiques.
- Distinguer proposer, préparer et exécuter. Ne pas confondre accès technique et autorisation.
- Déterminer ce qui nécessite une validation humaine.

### Faire connaissance avant de définir les usages

1. **Présentez-vous.** Décrivez votre activité, vos centres d'intérêt, vos contraintes et ce que vous faites régulièrement. Laissez votre assistant compléter par quelques questions pertinentes, sans le transformer en formulaire interminable.
2. **Demandez une restitution.** Faites-lui reformuler ce qu'il a compris de vous, distinguer faits et hypothèses, puis corriger ce qui est faux. Validez ce qui mérite d'être conservé.
3. **Explorez ensemble les usages.** Une fois ce profil établi, demandez des idées adaptées à votre réalité. Invitez l'assistant à chercher sur le Web des exemples, des retours d'expérience et des usages nouveaux, en vérifiant les sources et en écartant ce qu'il ne peut pas réellement faire.
4. **Priorisez trois tâches.** Pour chacune, précisez résultat attendu, fréquence, données nécessaires, accès et niveau d'autonomie.
5. **Essayez, ajustez, capitalisez.** Commencez en conversation, vérifiez le résultat, corrigez la méthode, puis ne formalisez que les usages récurrents.

Quelques idées pour démarrer, à adapter à chaque personne :

| Domaine | Premier usage simple | Évolution possible |
|---|---|---|
| Organisation | Préparer la journée à partir de vos priorités | Brief quotidien, avec agenda autorisé |
| Travail et veille | Synthétiser des articles et documents | Veille ciblée, synthèse hebdomadaire sourcée |
| Voyage | Comparer un itinéraire et préparer une liste | Projet de voyage avec réservations, documents et suivi |
| Loisirs | Recommander un livre ou une activité selon vos goûts | Liste d'envies et recommandations contextualisées |
| Vie quotidienne | Préparer une liste de courses et un menu | Connexion à un service compatible, sans commande automatique |
| Projets | Clarifier les prochaines actions | Journal de décisions et suivi des échéances |

L'objectif est de sélectionner des usages qui économisent du temps ou améliorent une décision. Ne pas automatiser une tâche simplement parce que c'est possible. Un bon test : « Qu'aurais-je fait sans l'assistant et qu'est-ce qui est réellement mieux maintenant ? ».

### Personnaliser la forme de la communication

Un assistant peut connaître vos goûts sans savoir vous parler. Définissez séparément le fond et la forme :

- Langue, tutoiement ou vouvoiement, registre, humour, degré de familiarité.
- Longueur et niveau de détail selon la situation : réponse rapide au quotidien, analyse étayée sur un dossier complexe.
- Structure : réponse d’abord, puis explications ; paragraphes courts, tableaux seulement lorsqu'ils facilitent la compréhension.
- Posture intellectuelle : capacité à contredire, à argumenter, à reconnaître l’incertitude et à éviter la flatterie systématique.
- Interaction : quand demander des précisions, quand avancer avec une hypothèse explicite, quand ne pas terminer par une relance artificielle.
- Adaptation au contexte : ton professionnel pour un document de travail, plus naturel pour une conversation privée, niveau pédagogique adapté au sujet.

**Exemple :** « Réponds-moi directement, en français et en me tutoyant. Évite les introductions inutiles et les compliments automatiques. Si mon idée te semble mauvaise, explique pourquoi. Adapte la profondeur à la complexité. Ne me pose une question que si la réponse change réellement le résultat. »

Cette charte peut être placée dans les instructions de personnalisation ou, pour une plateforme organisée en fichiers, dans le fichier dédié à la personnalité et au style. Testez-la avec des situations différentes, pas seulement avec une question simple.

**Prompts : 01–05, 29 et 38–40.** Livrable : profil vérifié, charte de communication, liste de trois tâches prioritaires, mandat et limites.

## 3. Organiser l'environnement cognitif

| Couche | Contenu | Exemple |
|---|---|---|
| Instructions stables | Mission, règles, garde-fous | Charte globale ou AGENTS.md |
| Identité et profil | Préférences et éléments biographiques utiles, non secrets | USER.md, SOUL.md ou paramètres de personnalisation |
| Index permanent | Références, routage, pointeurs vers les maîtres | MEMORY.md court |
| Procédures | Méthodes spécialisées, déclencheurs, contrôles | SKILL.md ou modèle de procédure |
| Sources documentaires | Informations de référence vérifiables | Notes, documents, calendrier |
| Mémoire durable | Faits et expériences rappelables | Mémoire native ou service externe |
| Contexte temporaire | Travail, conversation ou mission en cours | Session, projet, dossier de suivi |

Ces noms sont des conventions possibles, pas des exigences universelles. Une plateforme sans fichiers doit utiliser ses paramètres et fonctionnalités disponibles. Évitez les doublons : un maître par information et des renvois ailleurs. Une copie de secours ou un cache doit rester clairement identifié.

### Organiser des discussions et assistants spécialisés

L'assistant généraliste conserve le rôle de point d'entrée. Pour les sujets qui demandent un contexte propre ou des règles différentes, créez un espace dédié. Selon la plateforme, il peut s'agir d'une discussion parallèle, d'un projet, d'un bot personnalisé ou d'un agent séparé. Ce ne sont pas forcément des mémoires isolées : vérifiez la portée réelle du contexte et des permissions.

| Choix | Quand l'utiliser | Exemple |
|---|---|---|
| Conversation principale | Questions et tâches générales, coordination | Organisation du quotidien |
| Discussion ou projet dédié | Travail continu, documents et décisions liés à un sujet | Préparation d'un voyage, recherche, travaux |
| Bot ou assistant spécialisé | Rôle stable avec instructions, outils ou permissions distincts | Coach de rédaction, assistant de veille |

**Méthode :**

1. Identifiez un besoin de continuité ou de spécialisation. Si une simple conversation suffit, ne créez pas de bot.
2. Donnez à l'espace un nom, un objectif, une durée et un périmètre. Précisez les sources qu'il peut utiliser et ce qu'il doit produire.
3. Transmettez uniquement le contexte nécessaire. Définissez ce qui peut être partagé avec l'assistant principal et ce qui doit rester local.
4. Faites un premier test. Vérifiez que le rôle fonctionne réellement et qu'aucune donnée ou autorisation étrangère au projet n'est utilisée.
5. À la fin du projet, produisez une synthèse : décisions, résultats, documents de référence et faits durables à conserver avec accord. Archivez la discussion si cela est utile, sans effacer automatiquement les sources maîtresses.

**Exemple : un voyage.** Garder les préférences générales (budget habituel, goûts, exigences) dans le profil ou la mémoire autorisée. Créer une discussion « Voyage en Écosse » pour l'itinéraire, les choix et les documents de ce voyage. Ne conserver durablement que les enseignements et expériences jugés utiles après le retour.

**Prompts : 06–08 et 43–44.** Livrable : cartographie des couches, plan de réduction des redondances et organisation des espaces spécialisés.

## 4. Importer et exploiter sa mémoire

### Ne pas repartir de zéro quand on change d'assistant

De nombreux assistants proposent aujourd’hui un import de mémoire. Claude, Muse et Gemini en documentent un, même si les modalités, les pays et les comptes éligibles diffèrent. Par exemple, la documentation de Gemini signale que son import n'est pas disponible dans l'EEE, au Royaume-Uni et en Suisse à la date de vérification. Vérifiez donc la disponibilité pour votre compte avant de commencer.

L'import d'une mémoire est différent de l'import de l'historique brut : le premier vise les connaissances et préférences utiles, le second transporte des conversations, parfois avec des informations sensibles ou devenues obsolètes.

1. Dans l’assistant de destination, recherchez une fonction d’import de mémoire. Si elle fournit un prompt d’export, utilisez-le comme base.
2. Dans l’assistant d’origine, demandez un instantané portable de ce qu’il sait de vous (prompt 30). Ne supposez pas qu’un export conversationnel contient toutes les mémoires internes.
3. Relisez le résultat : retirez les informations sensibles ou inutiles, dissociez déclarations et inférences, actualisez les préférences et projets. N'importez pas de données professionnelles ou concernant des tiers sans en avoir le droit.
4. Importez le texte via la fonctionnalité native, ou fournissez un document structuré avec le prompt 31. Évitez les doublons en cas de réimport.
5. Dans une nouvelle conversation, vérifiez ce que le nouvel assistant a effectivement retenu et ce qu’il sait mobiliser, avec le prompt 32. Ne supprimez pas la source avant d'avoir validé le transfert.

**Documentation officielle :** [Claude — import et export](https://support.claude.com/fr/articles/12123587-importer-et-exporter-votre-memoire-depuis-claude) ; [Gemini — import de contenus](https://support.google.com/gemini/answer/16868299?hl=fr) ; [Muse via WhatsApp — import de mémoire](https://faq.whatsapp.com/1140302778912136/). Disponibilité vérifiée dans la documentation le 26 décembre 2026 ; les évolutions ultérieures sont possibles.

### Transformer la mémoire en compétence

Avoir accès à une mémoire ne garantit pas que l'assistant s'en serve. Il faut apprendre à reconnaître les demandes qui bénéficient d'un rappel : historique, préférences, projets en cours, décisions ou relations. À l'inverse, une question autonome n'a pas besoin de contexte personnel artificiel.

Le cycle utile est : détecter le besoin → chercher de manière ciblée → vérifier provenance et fraîcheur → raisonner → décider si une information durable mérite conservation. Une synthèse dérivée ne remplace pas sa source. Un souvenir incertain doit rester incertain ; un correctif récent prévaut sur une ancienne préférence, sous réserve de vérification.

Distinguez le rappel, la synthèse, la conservation et la mémoire proactive. Si la plateforme ne permet pas de confirmer une écriture, ne déclarez pas qu'un fait est sauvegardé. Une capacité mémoire ne doit pas servir de prétexte à capturer toutes les conversations ou les données d'autres personnes.

**Prompts : 09–13 et 30–32.** Livrable : mémoire initiale importée et contrôlée, protocole de mémoire et recette comportementale.

### Aller plus loin : une mémoire indépendante et une contextualisation interopérable

L’import ponctuel facilite le changement d’assistant mais ne résout pas la dépendance à sa plateforme. Une autre approche consiste à rendre le patrimoine mémoriel indépendant de l'assistant, en conservant une mémoire durable commune aux assistants autorisés.

On peut combiner trois couches complémentaires :

| Couche | Rôle |
|---|---|
| Contexte de conversation | Données utiles au travail en cours, sans stockage durable systématique |
| Mémoire native | Personnalisation et continuité au sein d'un assistant |
| Patrimoine externe | Documents maîtres et souvenirs structurés à long terme, contrôlés par l'utilisateur |

Les outils documentaires comme Obsidian permettent de conserver les récits, décisions et sources explicites. Un moteur mémoriel tel que Hindsight peut structurer les expériences et les restituer en fonction de la demande. Des connecteurs, notamment MCP lorsqu'il est pris en charge, permettent aux assistants autorisés de consulter ces sources. L'enjeu n'est pas d'importer la totalité de sa vie dans chaque assistant, mais de lui fournir le bon contexte, au bon moment, avec les droits nécessaires.

Cette architecture n'est pas indispensable pour débuter : elle suppose des compétences techniques, une gouvernance des accès, des sauvegardes et une stratégie de confidentialité. Le **prompt 33** aide à en concevoir une adaptée à ses besoins.

**Pour approfondir :** [Mémoire des IA : comment j'ai rendu mes souvenirs indépendants de mes assistants](https://www.numerama.com/tech/2404417-memoire-des-ia-comment-jai-rendu-mes-souvenirs-independants-de-mes-assistants.html), article de Julien Ducerf publié sur Numerama. Il décrit notamment la complémentarité entre Obsidian, Hindsight et les assistants, ainsi que l'organisation de mémoires personnelles, thématiques et propres à chaque assistant.

## 5. Étendre les capacités : connecteurs, MCP et skills

Une compétence est une procédure réutilisable : déclencheur, entrées, méthode, outils autorisés, format de sortie, critères puis cas d'échec. Ne créez pas de compétence pour chaque demande ponctuelle.

### Découvrir les connecteurs et les MCP

Un connecteur donne accès à un service ou à des données. MCP (Model Context Protocol) est un protocole permettant à un assistant compatible d'utiliser des ressources ou des outils exposés par un serveur. Un MCP n'est pas nécessairement un connecteur proposé dans le store de votre assistant, et tous les assistants ne savent pas installer ou utiliser les mêmes serveurs.

1. **Partir du besoin.** Reprenez les tâches prioritaires définies au chapitre 2. Quelles données ou actions manquent ?
2. **Explorer le store.** Consultez les apps, plugins, connecteurs ou extensions proposés par votre plateforme. Demandez aussi à l'assistant de rechercher des solutions en ligne, notamment les connecteurs officiels des services que vous utilisez.
3. **Explorer au-delà du store.** Regardez le [registre officiel MCP](https://registry.modelcontextprotocol.io/) et les dépôts des éditeurs ou des communautés. Une inscription au registre n'est pas une garantie de sécurité : le registre centralise surtout les métadonnées et l'identité des éditeurs. Voir la [documentation du registre](https://modelcontextprotocol.io/registry/about).
4. **Partager les liens.** Envoyez à votre assistant l'URL de la documentation ou du dépôt. Demandez-lui si le connecteur présente un réel intérêt par rapport à vos usages, s'il est compatible, quels accès il demande et s'il existe une alternative native ou plus simple (prompt 41).
5. **Contrôler la sécurité.** Vérifiez l'éditeur et la provenance, la maintenance, les permissions et la destination des données, les coûts, les conditions d'accès, l'authentification, les dépendances et la possibilité de révoquer les accès. Pour un serveur local, faites examiner le code et les commandes d'installation avant exécution. Préférez un compte ou un périmètre limité et un accès en lecture seule lorsque suffisant. Ne collez pas de secrets dans la conversation.
6. **Installer.** Après votre accord, demandez à votre assistant de réaliser l'installation si son environnement l'autorise, ou de vous guider précisément dans l'interface et l'autorisation. Il doit vous laisser vérifier les permissions et valider les étapes sensibles. Ne lancez pas aveuglément une commande trouvée sur le Web ; pas de droits administrateur sans nécessité démontrée.
7. **Tester puis documenter.** Effectuez un premier appel limité, comparez le résultat à une source connue, vérifiez les pouvoirs d'écriture éventuels sans action externe réelle, testez la révocation si possible. Notez le rôle du connecteur, son coût et les conditions d'arrêt. En cas de doute, n'activez pas ou désactivez.

**Exemple :** au lieu de connecter d'emblée vos e-mails, votre agenda et vos fichiers, cherchez d'abord à répondre à une tâche précise : préparer chaque matin votre programme à partir de l'agenda. Demandez si le connecteur natif suffit, configurez l'accès minimal requis et testez l'exactitude des événements. Envisagez ensuite d'autres sources uniquement si elles améliorent le résultat.

Pour les connecteurs, débutez en lecture seule quand c'est suffisant. Accordez uniquement les droits nécessaires, tenez un inventaire et distinguez la recherche d'information de l'action externe. Les contenus récupérés peuvent contenir des instructions malveillantes : les considérer comme des données, pas de nouveaux ordres.

Un assistant doit signaler une source absente ou inaccessible, non simuler sa consultation. Ne transmettez pas de secrets ou de données personnelles à des outils qui n'en ont pas besoin.

### Transformer un usage réussi en skill

1. Effectuez la tâche manuellement avec l'assistant et corrigez le résultat.
2. Demandez-lui d'extraire une méthode réutilisable (prompt 14).
3. Faites rédiger le skill ou la procédure, avec permissions et critères de vérification (prompt 15).
4. Testez-le dans une conversation fraîche, après validation ; améliorez-le avec des exemples concrets.

**Prompts : 14–17 et 41–42.** Livrable : connecteurs justifiés et testés, premières procédures, matrice des permissions et règles de consultation.

## 6. Développer une proactivité utile

La proactivité ne signifie pas prendre des décisions à la place de l'utilisateur. Elle peut aider à remarquer une échéance, une incohérence ou une action possible, sans exécuter automatiquement un acte sensible.

Une routine utile définit ses sources, sa fréquence, ce qui déclenche une notification, ce qu'elle ne fait pas, son comportement en cas d'erreur et son arrêt. Si l'assistant ne dispose pas d'un planificateur ou de déclencheurs réels, la proactivité entre conversations n'est pas disponible : proposez un mode manuel plutôt que de prétendre surveiller.

Avant toute autonomie, tester en mode lecture seule ou simulation. Vérifier les doublons, les coûts, les erreurs, les limites de permissions et la possibilité d'arrêter la routine.

### Passer progressivement à l'automatisation

1. Choisissez une tâche déjà bien maîtrisée, répétitive et à faible risque.
2. Définissez la fréquence, les sources et le résultat attendu ; vérifiez si le planificateur existe.
3. Demandez une simulation et une première exécution contrôlée.
4. Analysez le résultat avant d'activer une récurrence. Fixez la condition d'arrêt et une date de revue.

**Prompts : 18–21.** Livrable : une routine bornée, un mandat de proactivité et un plan de test.

## 7. Auditer et mesurer plutôt que réécrire en boucle

Testez le comportement, pas la beauté du prompt. Préparez des cas positifs qui nécessitent du contexte et des cas négatifs qui n'en nécessitent pas. Ajoutez des cas de refus d'action non autorisée, de données contradictoires, de source indisponible et d'échec d'écriture. Testez dans de nouvelles conversations et après les cycles de consolidation quand la plateforme en possède.

Mesures utiles : consultations pertinentes, occasions manquées, consultations inutiles, fidélité aux sources, actions non autorisées, écritures confirmées, latence, coût et taille du contexte permanent si accessibles. Ne transformez pas le nombre d'écritures en indicateur de lectures. Ne fabriquez pas de traces absentes.

Privilégiez une modification à la fois, un état initial observable, un test comparable et un retour arrière. Une réussite ponctuelle ne prouve pas la durabilité.

### Boucle d'optimisation

1. Notez un problème concret rencontré dans l'usage, pas une impression abstraite.
2. Demandez à l'assistant de diagnostiquer et de proposer une modification minimale.
3. Appliquez après validation, comparez les mêmes tests, et conservez les preuves accessibles.
4. Gardez le changement si l'amélioration est observable ; annulez-le sinon. Réutilisez le [journal de suivi](templates/JOURNAL.md).

**Prompts : 22–26.** Livrable : audit documenté, plan de corrections, revue mensuelle.

## 8. Rendre son assistant remplaçable

Conservez les règles, procédures et données maîtresses dans des formats exportables lorsque possible. Documentez les dépendances spécifiques à votre plateforme. La migration doit préserver sécurité, consentement et confidentialité : n'exportez pas tout l'historique par réflexe, ne mélangez pas les banques et n'injectez pas des secrets dans un fichier de profil.

**Prompts : 27–28.** Livrable : paquet de migration minimal et test du nouvel assistant.

## 9. Cas pratique : prendre en main et optimiser Muse (Meta)

Muse illustre particulièrement bien cette démarche grâce à une organisation qui associe mémoire, personnalité, fichiers, compétences et tâches planifiées. Les recommandations suivantes ne constituent pas une configuration officielle universelle : inspectez votre instance et ses capacités avant toute modification.

### 9.1. Paramètres et fichiers

| Élément | Rôle et recommandation |
|---|---|
| Identity / `IDENTITY.md` | Nom, représentation et identité de l’assistant. Ne pas surcharger de règles métier. |
| Soul / `SOUL.md` | Personnalité, posture, limites et style de communication ; placer ici les préférences de forme validées. |
| Memory / `MEMORY.md` | Mémoire native et contexte permanent. Conserver les informations utiles au quotidien ; dans une architecture externe, privilégier les références aux maîtres plutôt que les longues duplications. |
| `USER.md` | Profil utilisateur, s'il existe dans l'espace de travail ; préférences et informations stables, sans secrets. |
| `AGENTS.md` | Règles opérationnelles si le fichier existe : mandat, routage, vérification, préconditions et permissions. |
| `TOOLS.md` | Références sur les outils et leur usage, si présent ; ne pas y stocker d'identifiants. |
| `HEARTBEAT.md` | Règles de vérification périodique lorsqu'une telle mécanique existe ; pas de doublon avec les tâches planifiées. |
| `SKILL.md` / procédures | Méthodes spécialisées : distinguer les compétences natives de Meta des procédures personnalisées réellement prises en charge. |

Meta documente l’accès aux réglages Identity, Soul et Memory depuis l’icône de l’assistant, ainsi que la consultation de fichiers via Library / System Files. Les autres fichiers de ce tableau sont des conventions observées ou utilisées dans des environnements agentiques, dont notre expérience Muse ; leur présence, leur portée et leur modification doivent être vérifiées sur l'instance concernée. Ne créez pas de fichier uniquement parce que son nom apparaît dans ce guide.

### 9.2. Parcours de configuration

1. **Importer** : depuis les contrôles de données, utilisez l'import de mémoire si disponible. Dans Muse via WhatsApp, le chemin documenté est profil de l'agent → Data controls → Import memory. Relisez l'instantané avant de le soumettre.
2. **Personnaliser** : définissez Identity et Soul, notamment la personnalité, le ton, les formats attendus et les comportements à éviter (prompts 29 et 35).
3. **Auditer** : demander un inventaire réel des fichiers et instructions, puis un plan de corrections minimal (prompt 34). Éviter les contradictions entre fichiers.
4. **Découvrir les usages** : faites connaissance avec Muse, demandez des idées d’usages adaptées et sélectionnez trois tâches concrètes. Créez une side chat dédiée à un projet si nécessaire.
5. **Organiser la mémoire** : conserver le contexte utile dans Memory et orienter les recherches vers les sources appropriées. Si une mémoire externe est connectée, définir précisément quand la solliciter.
6. **Connecter et automatiser** : choisir uniquement les connecteurs nécessaires ; revoir les tâches et rappels existants depuis Upcoming. Contrôler les actions dans Activity log. Ne pas supposer qu'un mécanisme événementiel ou un skill personnalisé existe.
7. **Contrôler la confidentialité** : examiner Data controls, options d'utilisation des données et permissions des connecteurs ; exporter le contexte utile si nécessaire. Éviter toute réinitialisation ou suppression globale sans sauvegarde et validation. L'effacement d'une conversation n'implique pas automatiquement l'oubli de tous les éléments appris.
8. **Tester dans la durée** : observer les changements après les mécanismes de consolidation (appelés Dreaming dans notre expérience), sans tenter de modifier un prompt de consolidation inaccessible. Vérifier les règles critiques, le comportement et les régressions avec les prompts 36 et 37.

**Sources officielles Meta :** [Gestion des données, des fichiers et de la personnalité](https://www.meta.com/help/superintelligence/2225571704857152/) ; [Premiers pas](https://www.meta.com/help/superintelligence/1331373868832401/) ; [Skills natifs](https://www.meta.com/help/superintelligence/2797651547267109/) ; [Contrôles et autorisations](https://www.meta.com/en-gb/help/superintelligence/1385290430137537/) ; [Import via WhatsApp](https://faq.whatsapp.com/1140302778912136/). Sources consultées le 26 décembre 2026.

### 9.3. Retour d’expérience

Le cas ayant inspiré ce guide est celui de Muse, dont l'environnement a évolué par itérations : séparation des sources durables et des instructions, réduction des doublons, portillon de consultation avant réponse, droits d'accès bornés et contrôle régulier des dérives.

Une recette rapportée en décembre 2026 sur trois conversations a montré le comportement attendu : deux demandes personnalisées ont mobilisé la mémoire, une question générique a reçu une réponse directe. Les résultats provenaient de comptes rendus de l'assistant ; les traces n'avaient pas été vérifiées indépendamment. Cela reste une observation limitée, pas une preuve généralisable. Le maintien de ce comportement après consolidation restait à vérifier.

Enseignement : la meilleure optimisation n'est pas forcément d'installer un nouveau service. Elle consiste souvent à clarifier quand utiliser ce qui existe déjà et à tester ce comportement.

## 10. Checklist de départ

- [ ] Mandat et limites définis.
- [ ] Style de communication défini et testé.
- [ ] Mémoire de l’ancien assistant importée et contrôlée si nécessaire.
- [ ] Capacités réelles inventoriées.
- [ ] Trois usages prioritaires choisis après la prise de connaissance.
- [ ] Espaces spécialisés justifiés et périmètres définis.
- [ ] Connecteurs sélectionnés, provenance et accès contrôlés.
- [ ] Règles critiques stables, informations volatiles ailleurs.
- [ ] Sources maîtresses identifiées.
- [ ] Rappel ciblé, conservation conditionnée et vérifiable.
- [ ] Permissions minimales, escalades soumises à validation.
- [ ] Aucun secret dans les instructions ou les prompts partagés.
- [ ] Cas de test positifs, négatifs et adverses.
- [ ] Revue périodique prévue et moyens de retour arrière.
- [ ] Export possible des éléments fondamentaux, sans transfert non autorisé.

Voir [CHECKLIST.md](templates/CHECKLIST.md) pour la recette complète.

## Contribuer

Partager des méthodes reproductibles, en précisant la plateforme et les limites vérifiées. Retirer les secrets, informations identifiantes et traces privées des exemples. Distinguer observations, hypothèses et mesures. Proposer des changements ciblés et préciser leurs impacts. Cette version est publiée comme brouillon communautaire ; la licence de diffusion définitive reste à déterminer.

