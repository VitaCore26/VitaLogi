# 🚚 Vita Logi — Portail Logistique & Transporteurs
**vitalogi.vita-core.org** | Suivi Logistique Real-Time | Gestion Transporteurs

> Plateforme intégrée de logistique pour le suivi des expéditions en temps réel, gestion des transporteurs et optimisation des tournées de livraison.

---

## 📋 À Propos

**Vita Logi** gère :
- 🗺️ Suivi GPS expéditions en temps réel
- 🚛 Réseau transporteurs & livreurs
- 📍 Optimisation trajets (routing)
- 📦 Gestion colis (statuts, adresses)
- 💼 Facturation transporteurs
- ⭐ Évaluations livreurs
- 🔔 Notifications clients

---

## 🎯 Fonctionnalités

### 1. **Tableau de Bord Logistique**
```
Infos temps réel:
├─ Colis en transit
├─ Positions livreurs (map)
├─ Temps restants estimés
├─ Taux succès livraison
├─ Performance transporteurs
└─ Alertes retards
```

### 2. **Suivi Expéditions GPS**
- Localisation livreur live
- Position client notifiée
- ETA dynamique mis à jour
- Historique trajets
- Photo preuve livraison

### 3. **Gestion Transporteurs**
- Profils transporteurs validés
- Disponibilités & zones
- Historique performances
- Rating & reviews
- Contrats & tarifs

### 4. **Optimisation Tournées**
- Algorithme best-route (distance min)
- Priorisation livraisons
- Fenêtres horaires respectées
- Chargement optimal (volume/poids)

### 5. **Notifications Clients**
- "Préparation": Votre colis est préparé
- "En route": Livreur en chemin (map link)
- "Arrivée": Livreur arrive dans 10 min
- "Livré": Confirmation + signature

---

## 🏗️ Stack

| Component | Tech |
|-----------|------|
| **Maps** | Mapbox/Google Maps API |
| **Tracking** | WebSockets + GPS |
| **Routing** | OSRM / Here Maps |
| **Backend** | Node.js (FreshLink) |
| **Database** | PostgreSQL |

---

## 🗄️ Database

```sql
-- Expéditions
shipments (id, order_id, origin, destination, status, created_at)

-- Transporteurs
transporters (id, name, phone, zone, rating, capacity)

-- Suivi live
shipment_tracking (id, shipment_id, lat, lng, timestamp, driver_id)

-- Preuves livraison
delivery_proof (id, shipment_id, signature_url, photo_url, timestamp)
```

---

## 🔌 API Endpoints

```
GET    /api/shipments                 → Liste expéditions
GET    /api/shipments/:id/tracking    → Suivi temps réel
PATCH  /api/shipments/:id             → Modifier statut
GET    /api/drivers                   → Livreurs disponibles
POST   /api/routes/optimize           → Optimiser tournée
GET    /api/transporters              → Transporteurs
POST   /api/delivery/proof            → Preuve livraison
```

---

## 🎯 Cas d'Usage

**Scénario 1: Client Track Commande**
```
1. Client clique "Suivre ma commande"
2. Map affiche position livreur live
3. ETA mis à jour toutes les 30s
4. Notification arrivée livreur
5. Client reçoit preuve photo
```

**Scénario 2: Driver Complète Livraison**
```
1. Driver scanne colis QR
2. Collecte signature client
3. Prend photo preuve
4. Statut "Livré" → Instant notification
```

---

## 📞 Support

📧 logi@vita-core.org
📱 +212 6XX XXX XXX

---

**Version**: 1.0.0 | **Status**: 🚀 PRODUCTION | **Last Updated**: 2026-06-06
