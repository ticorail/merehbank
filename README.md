# PiastrePay

PiastrePay est une application bancaire en ligne pensée pour Haïti. On peut y garder un compte en gourdes et un compte en dollars, et s'envoyer de l'argent d'un compte à l'autre.

C'est un projet personnel, que je développe pour apprendre et pour mon portfolio. Ce n'est pas une vraie banque : l'argent est fictif.

**[Voir le site](https://merehbank.vercel.app)** (le premier chargement peut être un peu long)

## Ce qu'on peut faire

- Ouvrir un compte en gourdes (HTG), en dollars (USD), ou les deux
- Envoyer de l'argent, avec conversion automatique entre les deux devises
- Demander de l'argent à un autre client, qui accepte ou refuse
- Consulter son historique et ses notifications
- Télécharger son relevé du mois en PDF

## Fait avec

- **Site :** React, TypeScript, Tailwind CSS
- **API :** Django REST Framework
- **Base de données :** PostgreSQL

## L'essayer chez soi

Il faut Python 3.12, Node.js et une base PostgreSQL vide.

**1. L'API**

Crée un fichier `backend/.env` :

```env
SECRET_KEY=une-longue-phrase-au-hasard
DEBUG=True
DB_NAME=nom_de_ta_base
DB_USER=ton_utilisateur
DB_PASSWORD=ton_mot_de_passe
```

Puis lance :

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

**2. Le site**

Dans un autre terminal :

```bash
cd frontend
npm install
npm run dev
```

Ouvre ensuite http://localhost:5173.

## Lancer les tests

Depuis le dossier `backend`, avec l'environnement Python activé :

```bash
python manage.py test
```
