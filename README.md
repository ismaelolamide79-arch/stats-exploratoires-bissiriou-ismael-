# Le test de Bechdel au cinéma : budget, recettes et évolution dans le temps

**Équipe :** [Prénom Nom] · Statistiques exploratoires · 17 décembre 2026

**Jeu de données :** bechdel ([fiche](catalogue/bechdel/FICHE.md))

## Question

Nous avons voulu savoir si la place des femmes à l'écran, mesurée par le test de Bechdel, est liée à l'argent et à l'époque des films. Nos questions de départ : les films qui réussissent le test ont-ils un budget différent ? La réussite au test a-t-elle progressé entre 1970 et 2013 ? Un plus gros budget rapporte-t-il plus ?

## Jeu de données

Données de FiveThirtyEight (W. Hickey, 2014), construites à partir de bechdeltest.com et de The-Numbers, sous licence CC BY 4.0. Une ligne correspond à un film, avec son résultat au test, son budget et ses recettes en dollars de 2013. Nous avons gardé [1 794] films après la préparation.

## Reproduire l'analyse

    git clone https://github.com/[pseudo]/stats-exploratoires-bissiriou-ismael.git
    cd stats-exploratoires-bissiriou-ismael
    pip install -r requirements.txt
    jupyter lab notebooks/analyse.ipynb

Puis, dans Jupyter : *Noyau → Redémarrer et tout exécuter*.

## Résultats clés

1. **Les films qui échouent au test ont un budget plus élevé** : budget médian d'environ 45 M$ contre 30 M$ pour ceux qui le réussissent (test de Welch, p = [XX]). Mais les deux groupes se chevauchent beaucoup.
2. **La réussite au test progresse avec le temps** : de 29 % des films en 1970-1989 à 48 % en 2000-2013 (khi-deux, p = [XX], V de Cramér = [XX]).
3. **Un plus gros budget rapporte en général plus** : le lien entre budget et recettes mondiales est positif et moyen à fort (Spearman ρ = [XX]), avec une grande dispersion.

LIGNE DE L'IMAGE (voir plus bas)

*Lecture : chaque point est un film. Le nuage monte de gauche à droite, donc les films à gros budget rapportent en général plus, mais à budget égal, les recettes varient beaucoup.*

## Limites

- **Biais de sélection** : les films ont été notés par des internautes volontaires, et ce sont surtout des films américains à succès dont le budget est connu. Les résultats ne valent pas pour tous les films.
- **Corrélation n'est pas causalité** : d'autres variables absentes du fichier, comme le genre du film (action, comédie…), peuvent expliquer à la fois le budget et le résultat au test.
- **Le test de Bechdel est un critère minimal** : réussir le test ne garantit pas qu'un film représente bien les femmes.

## Répartition du travail

[Seul : « J'ai réalisé seul l'ensemble du notebook et du README. » 

## Usage de l'IA

J'ai utilisé Claude (Anthropic) comme assistant pendant tout le projet. 

## Sources

- Données : [la citation exacte en bas de catalogue/bechdel/FICHE.md]
- Code : code fourni dans le modèle du cours ; aucun code repris d'un autre site.