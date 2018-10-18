(English below)

# Identité du projet

1. Metada est un projet d'accès aux information à propos de l'information que l'on consomme
2. En cela c'est aussi un outil d'éducation à une lecture critique des médias, par la donnée
3. **Au sein de ce projet, peuvent se regrouper plusieurs sous-projets** avec des intentions plus spécifiques et pratiques
    * Un peu comme la fondation Apache avec ses projets
4. Les deux projets principaux qui émergent sont 
    * **Meta-graph** : le projet initialement appelé Metada, qui vise à montrer à qui appartiennent les médias, i.e. l'extension actuelle
    * **Meta-topic** : utiliser du NLP (traitement automatique du langage, IA sur le texte) pour pouvoir voir à quel point un média donné parle d'un sujet, en bien ou en mal (sentiment analysis)
      * **[Sami](https://github.com/sammous) est intéressé par mener la discussion sur ce sujet, au sein de Metada**
5. Dans un second temps il faudra s'intéresser aux journalistes, leurs formations/rédactions passées, peut-être aller plus loin (intérêts personnels extérieurs?)
6. Il faut donc mener une réflexion de "**branding**" sur la structuration du projet, le choix des noms et d'une identité (les noms ci-dessus sont temporaires)

# Extension Actuelle

1. Il faudra la **renommer**
2. Créer les **persona** utilisateurs pour fixer les features
3. Quand le nom sera trouvé on pourra **lancer la V1**
    *  Quels Médias/Journalistes seront prêts à retwetter, partager, faire un sujet
        *  Usbek et Rica peut-être
        *  Ariane chez Slate.fr?
4. Il faut arriver à développer une **communauté de dev pour m'aider dans l'avancée vers une v1.5** avec une base de donnée collaborative
    *  Lancement pourra aider
    *  Il faut cleaner le github, faciliter la contribution
    *  Identifier les communautés
5. À propos de la base de donnée
    *  Reverser son contenu vers **Wikidata** -> Penser un binding des données dans les 2 sens
    *  **Sourcer** les liens A -> B
    *  Faciliter le signalement: "eh il manque 49% au Diplo, en fait c'est ça et ça, rajoutez le"
    *  Dans une version collaborative il faudra de la modération
6. Features à améliorer:
    *  First Time User Experience
    *  Déclaration de non utilisation des données
    *  Penser la participation du Média-lab de science-po si on peut en sortir une analyse quelconque
    *  **Bug sur Firefox qui tue l'install**

----
----
----
----

# The Project's Identity

1. Metada is a project dedicated to providing pieces of information about the news we read
2. This is why it provides data-driven tools to help people look critically at the media they consume
3. **Within this global project, sub-project focus on more particular and practical issues**
    * A bit like the projects incubated by the Apache Foundation
4. The 2 main project which emerged from the discussion are:
    * **Meta-graph** : the original (to be renamed) Metada, aimed at disclosing who owns the media *i.e.* the current browser extension
    * **Meta-topic** : use NLP (natural language processing) to know how and how much a media deals with a particular topic (sentiment analysis)
      * **[Sami](https://github.com/sammous) is interested by leading the discussion about this within Metada**
5. In a second phase we may focus on authors, and provide data about the journalist who wrote the articles we read (like education, previous jobs etc.) 
6. Overall, we therefore have to have a "branding" discussion on how to structure the project, rename the projects and define their identities

# Current extension

1. Needs a new (better) **name**
2. Create user **persona** and define relevant features
3. **Launch V1** (when name is found)
    *  Which Media/Journalists would be willing to share/tweet/write about it?
        *  Usbek et Rica maybe
        *  Ariane for Slate.fr?
4. We need to create a **community willing to help with the code**, and dev towards a v1.5 with a crowdsourced database
    *  Launch will help
    *  Github needs cleaning to help with contribution
    *  Identify existing communities
5. About the database
    *  Put it in **Wikidata** and think about a two way binding 
    *  Source the graph's edges A -> B
    *  Make reporting easier: "guys you missed 30% of this media's ownership ; it's from this entity , add it"
    *  In a crowdsourced version, we'll need moderation
6. Features to improve:
    *  First Time User Experience
    *  Data usage declaration (we don't use the data)
    *  Think about the Medialab's participation
    *  **Huge Firefox bug killing the installation**