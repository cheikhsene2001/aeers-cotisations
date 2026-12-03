# AEERS - Gestion des Cotisations

![AEERS Logo](logo.png)

Application web de gestion des cotisations pour l'**Association des Élèves et Étudiants Ressortissants de Sokone (AEERS)**.

## 🚀 Fonctionnalités

- ✅ Suivi des cotisations mensuelles des membres
- ✅ Gestion des dépenses et entrées d'argent
- ✅ Tableau de bord avec statistiques en temps réel
- ✅ Export PDF du bilan
- ✅ Espace trésorier sécurisé par mot de passe
- ✅ Ajout/suppression de membres
- ✅ Historique des transactions

## 🔐 Sécurité

- Connexion à l'espace trésorier par e-mail et mot de passe (Firebase Authentication)
- Seuls les comptes listés dans [`firestore.rules`](firestore.rules) peuvent modifier les données
- Bouton « Mot de passe oublié ? » : réinitialisation par e-mail
- Session de 30 minutes avec déconnexion automatique
- Confirmation par mot de passe pour supprimer des transactions

### Ajouter ou changer de trésorier

1. Firebase > Authentication > Utilisateurs > **Ajouter un utilisateur**
2. Copier son **UID utilisateur** dans la liste `isAdmin()` de `firestore.rules`
3. Firebase > Firestore > Règles : coller le contenu de `firestore.rules` et **Publier**

## 💾 Stockage

Les données sont stockées dans Firebase Cloud Firestore (document `aeers/data`) et partagées en temps réel entre tous les appareils. Une copie locale (localStorage) sert de secours hors-ligne.

## 📱 Responsive

L'application fonctionne sur ordinateur, tablette et mobile.

## 🛠️ Technologies

- HTML5 / CSS3 / JavaScript
- Bootstrap 5.3
- jsPDF (export PDF), Chart.js
- Firebase (Firestore, Authentication)

---

© 2024-2025 AEERS - Développé avec ❤️
