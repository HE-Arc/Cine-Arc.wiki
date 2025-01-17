### **Descriptif du projet : Ciné-Arc**

#### **1. Introduction**

Ciné-Arc est une plateforme web de réservation de séances de cinéma. Elle permet aux utilisateurs de consulter les films à l’affiche et de réserver 
facilement leurs places pour des séances spécifiques. 

**L’objectif principal** est de simplifier l’accès aux séances de cinéma tout en offrant une expérience utilisateur fluide, intuitive et agréable.

---

#### **2. Fonctionnalités principales**

##### **2.1. Page d’accueil**

- Affichage des films actuellement à l’affiche avec leurs affiches et des informations clés, via l’API TMDB.
- Liste des films disponibles avec la possibilité de trier par genre.
- Accès rapide aux films populaires et aux sorties à venir.
- Moteur de recherche intégré pour trouver un film.

##### **2.2. Page d'un film**

- Page détaillée pour chaque film avec les informations suivantes (via l’API TMDB) :
  - Titre, synopsis, acteurs principaux, durée, genre.
  - Horaires des séances pour chaque film.
  - Consultation des séances disponibles et possibilité d’ajouter des places au panier.

##### **2.3. Réservation des séances**

- Gestion d’un panier permettant :
  - La modification ou l’annulation des réservations avant paiement.
  - La simulation du montant total (prix par place, réductions éventuelles).

##### **2.4. Système de paiement**

- Intégration de l’API Stripe pour un processus de paiement sécurisé.
- Simulation et gestion d’un paiement en ligne.
- Envoi automatique d’un email de confirmation contenant les détails de la réservation et un ticket électronique.

##### **2.5. Gestion des utilisateurs**

- Fonctionnalités d’authentification : inscription, connexion, déconnexion.
- Gestion des sessions pour les utilisateurs connectés et non connectés, avec sauvegarde temporaire du panier.

##### **2.6. Administration**

- Tableau de bord dédié aux administrateurs pour :
  - La gestion des films (ajout, modification, suppression).
  - La gestion des séances (création, modification, suppression).

---

#### 3. Fonctionnalités secondaires

- Ajout d’une fonctionnalité de notation des films par les utilisateurs.
- Possibilité pour les utilisateurs de publier des commentaires sur les films.
- Implémentation du choix des places directement dans le plan de la salle de cinéma.
- Planification de l’envoi d’emails pour rappeler aux utilisateurs leur séance le jour même.

---

#### **4. Outils et technologies**

- **Backend** : Django, Django REST Framework.
- **Frontend** : Vue.js, Vue Router, Vuex.
- **Base de données** : PostgreSQL.
- **Authentification** : JWT ou Django Sessions.
- **Envoi d’email** : SMTP.
- **API de films** : TMDB.
- **API de paiement** : Stripe.