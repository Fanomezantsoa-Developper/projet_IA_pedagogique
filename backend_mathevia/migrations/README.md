# Migrations Alembic

Dossier réservé aux migrations du schéma SQL.

Le Sprint 0 ne crée aucune table : la base reste vide et l'endpoint `/sante` ne dépend pas de PostgreSQL.

**Au Sprint 1**, pour initialiser Alembic :

1. Supprimer ce fichier `README.md` (Alembic exige un dossier vide pour `init`).
2. Depuis `backend_mathevia`, avec l'environnement virtuel activé :

```powershell
alembic init migrations
```

3. Renseigner `sqlalchemy.url` dans `alembic.ini` (ou mieux, lire `DATABASE_URL` depuis
   `app/config.py` dans `migrations/env.py`).
4. Créer la première révision :

```powershell
alembic revision -m "creation tables zone 1"
alembic upgrade head
```

Chaque modification du schéma devra produire une nouvelle révision versionnée : c'est un critère
de la Definition of Done dès le Sprint 1.
