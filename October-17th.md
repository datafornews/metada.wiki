(English below)

Si vous avez un compte Github, mettre une star à ce repository aide sa visibilité!

If you have a Github account, do star this repository as it helps making it more visible!

# Présentation de Metada

1. Metada est un projet d'accès aux information à propos de l'information que l'on consomme
2. En cela c'est aussi un outil d'éducation à une lecture critique des médias, par la donnée
3. **Au sein de ce projet, peuvent se regrouper plusieurs produits** avec des intentions plus spécifiques et pratiques
    * Un peu comme la fondation Apache avec ses projets, Metada est une sorte d'incubateur de produits en accord avec ces valeurs (1. et 2.)
4. Les deux produits principaux qui émergent sont 
    * **Meta-graph** : le projet initialement appelé Metada, qui vise à montrer à qui appartiennent les médias, i.e. l'extension actuelle
    * **Meta-topic** : utiliser du NLP (traitement automatique du langage, IA sur le texte) pour pouvoir voir à quel point un média donné parle d'un sujet, en bien ou en mal (sentiment analysis)
      * **[Sami](https://github.com/sammous) est intéressé par mener la discussion sur ce sujet, au sein de Metada**
5. Dans un second temps il faudra s'intéresser aux journalistes, leurs formations/rédactions passées, peut-être aller plus loin (intérêts personnels extérieurs?)
6. Il faut donc mener une réflexion de "**branding**" sur la structuration du projet, le choix des noms et d'une identité (les noms ci-dessus sont temporaires)

# À faire

1. **Renommer** l'extension (garder metada pour le projet global?)
2. Créer les **persona** utilisateurs pour fixer les features
3. Quand le nom sera trouvé on pourra **lancer la V1**
    *  Quels Médias/Journalistes seront prêts à retwetter, partager, faire un sujet
4. Il faut arriver à développer une **communauté de dev pour m'aider dans l'avancée vers une v1.5** avec une base de donnée collaborative
    *  Lancement pourra aider
    *  Il faut cleaner le github, faciliter la contribution
    *  Identifier les communautés
5. À propos de la base de donnée
    * Hébergée dans une postgreSQL sur Heroku, à voir en `.json` là : https://oop-pro.herokuapp.com/public/data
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

# About Metada

1. Metada is a project dedicated to providing pieces of information about the news we read
2. This is why it provides data-driven tools to help people look critically at the media they consume
3. **Within this global project, products focus on more specific and practical issues**
    * A bit like the projects incubated by the Apache Foundation
4. The 2 main project which emerged from the discussion are:
    * **Meta-graph** : the original (to be renamed) Metada, aimed at disclosing who owns the media *i.e.* the current browser extension
    * **Meta-topic** : use NLP (natural language processing) to know how and how much a media deals with a particular topic (sentiment analysis)
      * **[Sami](https://github.com/sammous) is interested by leading the discussion about this within Metada**
5. In a second phase we may focus on authors, and provide data about the journalist who wrote the articles we read (like education, previous jobs etc.) 
6. Overall, we therefore have to have a "branding" discussion on how to structure the project, rename the projects and define their identities

# To Do

1. **Rename** the extension (keep Metada as the global project's name?)
2. Create user **persona** and define relevant features
3. **Launch V1** (when name is found)
    *  Which Media/Journalists would be willing to share/tweet/write about it?
        *  Usbek et Rica?
        *  Slate.fr?
4. We need to create a **community willing to help with the code**, and dev towards a v1.5 with a crowdsourced database
    *  Launch will help
    *  Github needs cleaning to help with contribution
    *  Identify existing communities
5. About the database
    *  Hosted on heroku on a Flask+PostgreSQL backend at https://oop-pro.herokuapp.com/public/data
    *  Put it in **Wikidata** and think about a two way binding 
    *  Source the graph's edges A -> B
    *  Make reporting easier: "guys you missed 30% of this media's ownership ; it's from this entity , add it"
    *  In a crowdsourced version, we'll need moderation
6. Features to improve:
    *  First Time User Experience
    *  Data usage declaration (we don't use the data)
    *  Think about the Medialab's participation
    *  **Huge Firefox bug killing the installation**