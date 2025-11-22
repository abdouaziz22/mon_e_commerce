# ShopSenegal - Site E-commerce

## 🛍️ Description
Site e-commerce moderne et élégant développé avec HTML, CSS, JavaScript et Bootstrap 5.

**Propriétaire:** Abdoul Aziz Senghor  
**Contact:** 
- 📱 77 890 20 01
- 📱 76 323 86 11

## ✨ Fonctionnalités

### 🎨 Design
- Interface moderne et responsive
- Animations fluides
- Design adaptatif pour mobile, tablette et desktop
- Palette de couleurs professionnelle

### 🛒 Panier d'Achat
- Ajout/suppression de produits
- Modification des quantités
- Calcul automatique du total
- Sauvegarde dans le navigateur (localStorage)
- Commande via WhatsApp

### 📦 Produits
- 8 produits avec images
- Système de notation (étoiles)
- Badges promotionnels (-20%, -30%, Nouveau)
- Filtrage par catégories (Tous, Électronique, Mode, Maison)
- Prix en FCFA

### 📑 Sections
1. **Hero Section** - Bannière d'accueil attractive
2. **Features** - Livraison rapide, Paiement sécurisé, Support 24/7
3. **Catégories** - 4 catégories avec images
4. **Produits** - Grille de produits avec filtres
5. **Newsletter** - Inscription à la newsletter
6. **Contact** - Formulaire de contact et informations
7. **Footer** - Liens et informations de contact

## 🚀 Installation

1. Téléchargez tous les fichiers dans un dossier
2. Ouvrez `index.html` dans votre navigateur
3. Aucune installation requise!

## 📁 Structure des Fichiers

```
e-commerce/
│
├── index.html          # Page principale
├── styles.css          # Styles personnalisés
├── script.js           # Fonctionnalités JavaScript
└── README.md           # Documentation
```

## 🔧 Technologies Utilisées

- **HTML5** - Structure
- **CSS3** - Styles et animations
- **JavaScript** - Interactivité
- **Bootstrap 5.3.2** - Framework CSS
- **Font Awesome 6.4.2** - Icônes
- **Google Fonts (Poppins)** - Typographie

## 💡 Utilisation

### Ajouter un Produit au Panier
1. Cliquez sur "Ajouter au Panier" sous un produit
2. Le compteur du panier se met à jour automatiquement
3. Une notification confirme l'ajout

### Voir le Panier
1. Cliquez sur l'icône panier dans la navigation
2. Modifiez les quantités avec les boutons +/-
3. Supprimez un produit avec l'icône poubelle

### Commander
1. Dans le panier, cliquez sur "Commander"
2. Vous serez redirigé vers WhatsApp
3. Le message de commande est pré-rempli

### Filtrer les Produits
1. Utilisez les boutons de filtre (Tous, Électronique, Mode, Maison)
2. Les produits s'affichent avec une animation

## 📱 Responsive Design

Le site s'adapte automatiquement à tous les écrans:
- 📱 Mobile (< 768px)
- 📱 Tablette (768px - 1024px)
- 💻 Desktop (> 1024px)

## 🎨 Personnalisation

### Modifier les Couleurs
Dans `styles.css`, modifiez les couleurs principales:
```css
:root {
    --primary-color: #0d6efd;
    --secondary-color: #6c757d;
}
```

### Ajouter un Produit
Dans `index.html`, copiez une section produit et modifiez:
- `data-id` - ID unique
- `data-name` - Nom du produit
- `data-price` - Prix en FCFA
- `data-category` - Catégorie (electronique, mode, maison)
- Image URL
- Titre et description

### Modifier les Numéros de Téléphone
Recherchez `77 890 20 01` et `76 323 86 11` dans les fichiers et remplacez-les.

## 🌟 Fonctionnalités JavaScript

- **Gestion du panier** - Ajout, suppression, modification
- **LocalStorage** - Sauvegarde persistante du panier
- **Filtrage dynamique** - Filtrage des produits par catégorie
- **Animations** - Effets de scroll et transitions
- **Notifications** - Messages de confirmation
- **WhatsApp Integration** - Commande directe via WhatsApp
- **Smooth Scroll** - Navigation fluide

## 📞 Contact

Pour toute question ou personnalisation:

**Abdoul Aziz Senghor**
- 📱 Téléphone: 77 890 20 01 / 76 323 86 11
- 📍 Localisation: Dakar, Sénégal
- 📧 Email: contact@shopsenegal.com

## 📄 Licence

© 2024 ShopSenegal - Abdoul Aziz Senghor. Tous droits réservés.

## 🔄 Mises à Jour Futures

- [ ] Système de paiement en ligne
- [ ] Base de données pour les produits
- [ ] Espace client
- [ ] Suivi de commandes
- [ ] Système de recherche avancé
- [ ] Comparateur de produits
- [ ] Wishlist (liste de souhaits)

---

**Développé avec ❤️ pour ShopSenegal**
