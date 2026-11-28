# linkedin-scrapping

Recherche des posts LinkedIn de recrutement sur des mots-clés (par exemple « hiring » et « Demand Forecasting ») et les enregistre dans PostgreSQL pour les trier ensuite.

Le scraper se connecte à LinkedIn avec Selenium, lance une recherche de contenus triée par date pour chaque mot-clé, fait défiler la page et déplie les posts pendant 5 minutes au plus. Pour chaque post, il garde l'auteur, le texte nettoyé, la date (convertie depuis « il y a 3 j » et équivalents), les likes, commentaires et partages. Les doublons sont ignorés, et chaque post entre dans la table `inposts` avec le statut `PENDING`.

## Lancer

```bash
cp .env.example .env    # DB_URI, identifiants LinkedIn, mots-clés dans MOTS_CLES_D
docker compose up --build
```

Sans Docker : `pip install -r requirements.txt` puis `python main.py`. Avec `DEBUG=true`, Chrome s'ouvre en mode visible.

Le profil Chrome est gardé dans `selenium_profile/` pour ne pas se reconnecter à chaque lancement.
