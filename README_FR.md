# agnes-ai-model-optimiser — copie de Mahamat

## À quoi correspond ce code
**AGNES·Anvil**, un fichier HTML autonome plus un `readme.md` manifeste : un laboratoire qui sonde un modèle IA pour trouver ses faiblesses. Il génère des tests adversariaux (maths, logique, éthique, factualité, code…), arbitre chaque réponse avec un agent critique et un ancrage externe (Wikipédia FR, arXiv), détecte des « angles morts », propose des patchs de prompt/politique, les A/B teste et ne promeut que ceux qui passent toutes les épreuves, avec journal, expériences, rollbacks et export complet.

On s'en sert ainsi : 1) ouvrir `deepseek_html_20261022_fae6f7.html` dans le navigateur ; 2) coller ses clés Agnes, « Valider » puis « Tester » ; 3) régler dans Paramètres l'API cible, la profondeur de sondage (Rapide/Normale/Profonde) et les domaines ; 4) cliquer « LANCER LA FORGE » et suivre Sondes / Angles morts / Patchs / Expériences ; 5) exporter les patchs validés.

Clés API : Agnes texte uniquement (`apihub.agnes-ai.com/v1`, `agnes-2.5-flash`), plus lectures publiques Wikipédia/arXiv pour l'ancrage ; pas de génération d'image. Limites visibles : boucle longue et consommatrice de tokens, le modèle testé et le juge sont le même (biais), patchs de prompt seulement (aucun entraînement réel du modèle).

Utilité pour Mahamat : conceptuellement la brique « tester et améliorer ses prompts/agents » de l'outil autonome, utile pour fiabiliser les agents Vitrine IA ; mais pas prioritaire tant que l'outil de base ne produit pas encore, et à lancer en profondeur Rapide pour ne pas brûler le quota.

## Fonctionnalités (d'après l'origine)
Voir description ci-dessus et README d'origine s'il existe. Ne pas supposer de fonction non présente dans les fichiers.

## Comment le lancer
HTML autonome : ouvrir le fichier .html principal dans le navigateur (téléphone ou PC), coller tes clés Agnes/Mistral dans les réglages de l'outil, jamais dans le code.

## Prérequis et clés
- Clés API Agnes et/ou Mistral de Mahamat, à coller uniquement dans les réglages de l'outil ou en variable locale, jamais en dur dans le code, jamais dans GitHub.
- Connexion internet pour les API Agnes/Mistral, sauf moteur local.
- Respecter les quotas fournisseurs : parallélisme oui, contournement non.

## Origine exacte
- Auteur : Laurent Voanh
- Dépôt d'origine : laurentvoanhofficiel-jpg/agnes-ai-model-optimiser
- Lien source : https://github.com/laurentvoanhofficiel-jpg/agnes-ai-model-optimiser
- Copie prévue : https://github.com/mahamattahir37200-spec/agnes-ai-model-optimiser
- Date de copie préparée : 17 décembre 2026
- Licence écrite dans le dépôt d'origine : aucune détectée. Autorisation publique de copier et améliorer rapportée par Mahamat (vidéos TikTok de Laurent) ; trace à conserver. Usage personnel de Mahamat, pas de vente du code, pas de publication sous le nom de Laurent.

## Problèmes détectés et corrections
Aucune clé réelle détectée au scan du 17/12/2026 (seuls des exemples fictifs de format sk- dans les placeholders, le cas échéant). Aucune correction de code faite : copie telle quelle selon la règle de Mahamat.


## À quoi ça peut servir dans ton outil autonome
Vidéos et visuels pour vitrine ia commerces de tours et contenu manettes sans visage.
