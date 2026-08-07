# 🚚 blctransport-LTD

> Solution moderne de gestion, d'optimisation et de suivi des opérations de transport de marchandises.

---

## 📋 Présentation générale

**blctransport-LTD** est une plateforme technologique dédiée à la gestion de la chaîne logistique et du transport routier. Ce projet permet d'automatiser la planification des tournées, de suivre les flottes de véhicules en temps réel et de centraliser la facturation des clients.

### 🌟 Fonctionnalités clés

* **Suivi TRTR (Temps Réel)** : Géolocalisation de la flotte de camions par GPS.
* **Optimisation des tournées** : Algorithme de calcul d'itinéraires pour réduire l'empreinte carbone et les coûts de carburant.
* **Gestion du fret** : Suivi des cargaisons, du chargement jusqu'à la livraison finale.
* **Portail Client** : Accès dédié pour le suivi des colis et le téléchargement des lettres de voiture (CMR).
* **Analyse de données** : Tableaux de bord de performance (KPI) pour l'analyse des délais et coûts.

---

## 🛠️ Architecture & Technologies

Le projet s'appuie sur une infrastructure robuste et scalable :

* **Backend** : Node.js (Express) / Python (FastAPI)
* **Frontend** : React.js / Vue.js
* **Base de données** : PostgreSQL (Données métiers) & Redis (Cache temps réel)
* **Formats de données** : Échanges de flux logistiques via des API au format **JSON**

---

## 🚀 Installation & Démarrage rapide

### Prérequis

Assurez-vous d'avoir installé sur votre machine :
* [Docker](https://docker.com) (recommandé)
* [Node.js](https://nodejs.org) (version 18+) ou [Python 3.10+](https://python.org)

### Procédure

1. **Cloner le dépôt officiel** :
   ```bash
   git clone https://github.com
   cd blctransport-ltd
   ```

2. **Configurer les variables d'environnement** :
   Dupliquez le fichier d'exemple et complétez-le avec vos accès (base de données, clés API GPS...) :
   ```bash
   cp .env.example .env
   ```

3. **Lancer l'application avec Docker** :
   ```bash
   docker-compose up --build
   ```
   L'application est désormais accessible sur `http://localhost:3000`.

---

## 📊 Exemple d'intégration de données (API / JSON)

Le système communique principalement via le format **JSON**. Voici un exemple de payload envoyé lors de la création d'une nouvelle livraison :

```json
{
  "reference_transport": "BLC-2026-A48",
  "statut": "En cours",
  "chauffeur": {
    "nom": "Jean Durant",
    "id_vehicule": "VEH-405-XYZ"
  },
  "itineraire": {
    "depart": "Entrepôt Paris-Nord",
    "destination": "Centre Logistique Lyon"
  }
}
```

---

## 🤝 Contribution

Les contributions pour améliorer la logistique de **blctransport-LTD** sont les bienvenues !
1. Créez une branche dédiée (`git checkout -b feature/cool-feature`).
2. Validez vos modifications (`git commit -m 'Ajout d'une fonctionnalité cool'`).
3. Poussez la branche (`git push origin feature/cool-feature`).
4. Ouvrez une **Pull Request**.

---

## 📄 Licence

Ce projet est sous propriété exclusive de **blctransport-LTD**. Toute reproduction ou utilisation sans autorisation préalable est interdite. 

---
✉️ **Contact & Support** : [support@blctransport-ltd.com](mailto:support@blctransport-ltd.com)
