# Bibliothèque de prompts IB

Remplace les éléments entre [CROCHETS]. Fonctionne avec Claude, ChatGPT ou Copilot.
Ne colle jamais d'information confidentielle dans un outil non autorisé par ta banque.

## 1. Profil société à partir du rapport annuel

Tu es analyste M&A. À partir du document joint ([rapport annuel / document d'enregistrement universel] de [SOCIÉTÉ]), rédige un profil société d'une page pour un comité interne.
Structure :
1) activité et modèle économique (3 lignes) ;
2) répartition du chiffre d'affaires par segment et par zone géographique (tableau, dernier exercice et N-1) ;
3) chiffres clés sur 3 ans : CA, croissance, EBITDA, marge d'EBITDA, résultat net, dette nette (tableau, en m€) ;
4) actionnariat et gouvernance ;
5) faits marquants des 24 derniers mois (acquisitions, cessions, changements de direction).
Règles : indique la page du document pour chaque chiffre ; si un chiffre n'y figure pas, écris « non disponible » au lieu de l'estimer ; signale les retraitements (EBITDA publié vs ajusté).

## 2. Teaser anonymisé

Rédige un teaser anonymisé de 2 pages pour la cession de [DESCRIPTION DE LA CIBLE], destiné à des acquéreurs [stratégiques / financiers]. Nom de code : Projet [NOM].
Sections : points clés d'investissement (5 puces, chacune appuyée par un chiffre), présentation de l'activité, marché, chiffres financiers clés (tableau 3 ans + budget), processus et contacts.
Contraintes : aucune information permettant d'identifier la société (nom, ville exacte, noms de clients, chiffres trop précis : arrondis au million) ; ton factuel, pas de superlatif sans chiffre.
Termine par la liste des éléments que tu as anonymisés ou arrondis.
Données : [COLLER LES DONNÉES]

## 3. Long list d'acquéreurs potentiels

Construis une long list de [30] acquéreurs potentiels pour [CIBLE : activité, taille, géographie], en deux catégories : industriels (stratégiques) et fonds d'investissement.
Pour chaque nom : pays, taille approximative (CA ou actifs sous gestion), logique de l'opération en une phrase, acquisitions comparables récentes, priorité (A/B/C) avec la raison.
Pour chaque information, indique si elle est sourcée (lien) ou à vérifier.
Format : tableau prêt à coller dans Excel.

## 4. Commentaire de comparables boursiers

Voici un tableau de comparables boursiers : [COLLER].
Rédige le commentaire de la slide en 4 puces maximum : niveau des multiples médians (VE/EBITDA N et N+1) ; dispersion et sociétés atypiques, avec l'explication probable (croissance, marge, taille, mix géographique) ; positionnement de [CIBLE] dans la fourchette ; conséquence pour la valorisation.
Chaque puce : 20 mots maximum, multiples arrondis à 0,1x. N'invente aucune donnée absente du tableau.

## 5. Relecture de slides (cohérence des chiffres)

Relis le texte de cette présentation : [COLLER OU JOINDRE].
Liste dans un tableau : n° de slide, problème, correction proposée.
Cherche en priorité : chiffres incohérents d'une slide à l'autre (même indicateur, valeurs différentes) ; totaux qui ne s'additionnent pas ; unités ou périodes manquantes (m€, FY, LTM) ; sources absentes sous les graphiques et tableaux ; fautes d'orthographe et d'accord ; terminologie incohérente (ex. EBITDA vs EBE).
Ne réécris pas les slides : liste seulement.

## 6. Questions de due diligence

Prépare une liste de questions de due diligence pour l'acquisition de [CIBLE, SECTEUR].
Regroupe par thème : commercial ; financier (qualité des résultats, BFR, dette et quasi-dette) ; juridique ; RH ; IT et cybersécurité ; ESG.
Pour chaque question : priorité (1 à 3), document attendu dans la data room, risque visé.
Ajoute 5 questions propres au secteur [SECTEUR].

## 7. Compte rendu de réunion client

À partir de ces notes ou de cette transcription : [COLLER], rédige un compte rendu en 3 parties : décisions prises, points ouverts, actions (qui / quoi / pour quand).
Puis rédige un e-mail de suivi au client de 120 mots maximum, ton professionnel, qui reprend les actions et la prochaine échéance.
Ne mentionne rien qui ne figure pas dans les notes.

## 8. Relance pour documents manquants

Rédige un e-mail de relance courtois mais ferme à [INTERLOCUTEUR] pour obtenir [DOCUMENTS MANQUANTS], demandés le [DATE].
Rappelle l'impact sur le calendrier ([ÉCHÉANCE]) et propose un appel de 15 minutes pour débloquer la situation.
100 mots maximum, en [français / anglais].
