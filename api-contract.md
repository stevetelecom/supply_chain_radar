# api-contract.md — Supply Chain Radar

## Endpoints disponibles sur http://localhost:3000

---

### GET /api/warehouses
Retourne tous les entrepôts.
Query params : aucun
Réponse 200 :
[
  {
    "id": 1,
    "name": "Douala Central",
    "city": "Douala",
    "stock": 847,
    "capacity": 1000,
    "weeklyUsage": 120
  }
]

---

### GET /api/warehouses/:id
Retourne un entrepôt par son identifiant.
Params URL : id (number)
Réponse 200 : { "id", "name", "city", "stock", "capacity", "weeklyUsage" }
Réponse 404 : { "error": "Entrepôt non trouvé" }

---

### GET /api/products
Retourne tous les produits, avec filtre optionnel par entrepôt.
Query params : warehouseId (number, optionnel)
Réponse 200 :
[
  {
    "id": 1,
    "name": "Ciment Portland",
    "warehouseId": 1,
    "quantity": 240,
    "minThreshold": 50,
    "unit": "sacs"
  }
]

---

### GET /api/products/:id
Retourne un produit par son identifiant.
Params URL : id (number)
Réponse 200 : { "id", "name", "warehouseId", "quantity", "minThreshold", "unit" }
Réponse 404 : { "error": "Produit non trouvé" }

---

### GET /api/alerts
Retourne les alertes triées par date décroissante, avec filtre optionnel par niveau.
Query params : level ("danger" | "warning" | "info", optionnel)
Réponse 200 :
[
  {
    "id": 1,
    "type": "LOW_STOCK",
    "message": "Bafoussam Est sous 25% de capacité",
    "level": "warning",
    "warehouseId": 3,
    "createdAt": "2026-06-03T08:00:00Z"
  }
]

---

### GET /api/predict
Retourne les prédictions IA pour tous les entrepôts.
Query params : aucun
Réponse 200 :
[
  {
    "warehouseId": 3,
    "warehouseName": "Bafoussam Est",
    "currentStock": 95,
    "capacity": 400,
    "fillPercent": 24,
    "daysUntilRupture": 9,
    "confidence": 91,
    "recommendation": "🟠 Réapprovisionner dans les 48h"
  }
]

---

### POST /api/movement
Enregistre un mouvement de stock (entrée ou sortie).
Body (JSON) :
{
  "warehouseId": 1,    ← number, requis
  "productId": 2,      ← number, requis
  "quantity": 50,      ← number positif, requis
  "type": "IN"         ← "IN" | "OUT", requis
}
Réponse 200 : { "success": true, "newStock": 890 }
Réponse 400 : { "error": "Champs manquants : warehouseId, productId, quantity, type" }
Réponse 404 : { "error": "Entrepôt non trouvé" }

---

### GET /api/inventory
Retourne une vue consolidée stock par entrepôt avec ses produits.
Query params : warehouseId (number, optionnel — filtre sur un entrepôt)
Réponse 200 :
[
  {
    "warehouseId": 1,
    "warehouseName": "Douala Central",
    "city": "Douala",
    "stock": 847,
    "capacity": 1000,
    "fillPercent": 85,
    "belowThreshold": false,
    "products": [
      { "id": 1, "name": "Ciment Portland", "quantity": 240, "minThreshold": 50, "unit": "sacs", "belowThreshold": false },
      { "id": 2, "name": "Fer à béton",     "quantity": 180, "minThreshold": 30, "unit": "tonnes", "belowThreshold": false }
    ]
  }
]

---

### GET /api/users
Retourne la liste des membres de l'équipe.
Query params : aucun
Réponse 200 :
[
  {
    "id": 1,
    "name": "Mekontso Olivier Steve",
    "role": "Tech Lead",
    "group": "backend",
    "avatar": "MO"
  }
]

---

### POST /api/users
Ajoute un utilisateur (usage démo uniquement).
Body (JSON) :
{
  "name": "string",    ← requis
  "role": "string",    ← requis
  "group": "backend" | "frontend"  ← requis
}
Réponse 201 : { "id", "name", "role", "group", "avatar" }
Réponse 400 : { "error": "Champs manquants : name, role, group" }

---

### GET /api/health
Health check.
Réponse 200 : { "status": "ok", "time": "<ISO date>" }

---

### Socket.io — événements temps réel
Événement émis par le serveur : "new_alert"
Payload : { "id", "type", "message", "level", "warehouseId", "createdAt" }
```

---

## 4. `backend/package.json`

```json
{
  "name": "supply-chain-radar-backend",
  "version": "1.0.0",
  "description": "Backend Supply Chain Radar — Hackathon J.U.I.N 2026",
  "main": "index.js",
  "scripts": {
    "dev": "nodemon index.js",
    "start": "node index.js"
  },
  "dependencies": {
    "cors": "^2.8.5",
    "express": "^4.18.2",
    "socket.io": "^4.7.2"
  },
  "devDependencies": {
    "nodemon": "^3.0.1"
  }
}
