---
**Étudiant**: Mamadou Abdoul Hamid Diallo  
**Formation**: M2 - Génie Logiciel et Systèmes d'Information (GLSI)  
**Institution**: École Supérieure Polytechnique (ESP)  
**Projet**: P2FixAnAppDotNetCode - Boutique Diayma  
**Date**: Novembre 2025

---

# Boutique Diayma

Application web ASP.NET Core pour la gestion d'une boutique en ligne avec support multilingue (Anglais, Français, **Wolof**).

## 📋 Table des matières

- [Informations du projet](#informations-du-projet)
- [Réponses aux questions de l'exercice](#réponses-aux-questions-de-lexercice)
- [Bugs corrigés](#bugs-corrigés)
- [Améliorations optionnelles](#améliorations-optionnelles)
- [Structure du projet](#structure-du-projet)
- [Technologies utilisées](#technologies-utilisées)

---

## 📌 Informations du projet

### Version SDK installée
```
dotnet --version
2.1.202
```

### URL de l'application locale
```
http://localhost:62929/
```

### Exécutable Windows
L'exécutable déployé se trouve dans:
```
P2FixAnAppDotNetCode/bin/Release/netcoreapp2.0/win-x64/publish/
```

---

## 📝 Réponses aux questions de l'exercice

### 1. Récupération et exécution du code

Le code a été récupéré depuis le lien GitHub fourni. Pour exécuter l'application:

```bash
dotnet run --project P2FixAnAppDotNetCode/Diayma.csproj
```

L'application sera accessible sur: **http://localhost:62929/**

---

### 2. Quels sont les projets de la solution ?

La solution `Diayma.sln` contient **1 projet**:

| Projet | Type | Description |
|--------|------|-------------|
| **Diayma** | ASP.NET Core MVC | Application web de gestion de boutique |

**Chemin**: `P2FixAnAppDotNetCode/Diayma.csproj`

---

### 3. Quelle est la version SDK .NET utilisée par ces projets ?

**Version SDK**: **.NET Core 2.0** (`netcoreapp2.0`)

Voir le fichier `Diayma.csproj` ligne 4:
```xml
<TargetFramework>netcoreapp2.0</TargetFramework>
```

---

### 4. Installation du SDK

Pour installer le SDK .NET Core 2.0:
- **Téléchargement**: [https://dotnet.microsoft.com/download/dotnet/2.0](https://dotnet.microsoft.com/download/dotnet/2.0)
- **Vérification**: `dotnet --version`

**Version installée sur ce système**: `2.1.202`

---

### 5. Dépôt GitHub

Instructions pour créer et pousser le dépôt GitHub:

```bash
cd /Users/hamid/Downloads/BoutiqueDiayma2025
git init
git add .
git commit -m "Initial commit - Boutique Diayma avec bugs corrigés et support Wolof"
git remote add origin <URL_DU_DEPOT>
git branch -M main
git push -u origin main
```

---

### 6. Exploration de l'application - 2 bugs trouvés ✅

#### 🐛 Bug #1: Calcul incorrect du total du panier (CRITIQUE)

**Fichier**: `Models/Cart.cs` - Ligne 66  
**Méthode**: `GetTotalValue()`

**Problème**: Le calcul du total ne multipliait pas le prix par la quantité.

**Code incorrect**:
```csharp
return GetCartLineList().Sum(x => x.Product.Price);
```

**Code corrigé** ✅:
```csharp
return GetCartLineList().Sum(x => x.Product.Price * x.Quantity);
```

**Impact**: Si un client ajoutait 3 fois un produit à 10€, le total affichait 10€ au lieu de 30€.

---

#### 🐛 Bug #2: NullReferenceException potentielle (CRITIQUE)

**Fichier**: `Models/Cart.cs` - Ligne 89  
**Méthode**: `FindProductInCartLines(int productId)`

**Problème**: Appel de `.Product` sur un résultat potentiellement null.

**Code incorrect**:
```csharp
return GetCartLineList().Where(x => x.Product.Id == productId).FirstOrDefault().Product;
```

**Code corrigé** ✅:
```csharp
return GetCartLineList().Where(x => x.Product.Id == productId).FirstOrDefault()?.Product;
```

**Impact**: L'application plantait avec une `NullReferenceException` si on cherchait un produit inexistant dans le panier.

---

### 7. Points d'arrêt à placer

Pour déboguer l'application, placer des points d'arrêt sur les lignes suivantes:

| Fichier | Ligne | Code |
|---------|-------|------|
| `Components/CartSummaryViewComponent.cs` | 12 | `_cart = cart as Cart;` |
| `Controllers/ProductController.cs` | 15 | `_productService = productService;` |
| `Controllers/OrderController.cs` | 17 | `_cart = pCart;` |
| `Controllers/CartController.cs` | 15 | `_cart = pCart;` |
| `Startup.cs` | 20 | `Configuration = configuration;` |

**Note**: Les points d'arrêt sont des marqueurs de débogage dans Visual Studio et n'apparaissent pas dans le code source.

---

### 8. Namespaces, classes et méthodes visités avant l'affichage des produits

**Mode de débogage choisi**: **Pas à pas détaillé**

Voici le flux d'exécution complet depuis le démarrage jusqu'à l'affichage des produits:

#### Phase 1: Démarrage de l'application

1. **Namespace**: `P2FixAnAppDotNetCode`  
   **Classe**: `Program`  
   **Méthode**: `Main(string[] args)` - Point d'entrée

2. **Namespace**: `P2FixAnAppDotNetCode`  
   **Classe**: `Program`  
   **Méthode**: `BuildWebHost(string[] args)` - Construction de l'hôte web

#### Phase 2: Configuration de l'application

3. **Namespace**: `P2FixAnAppDotNetCode`  
   **Classe**: `Startup`  
   **Méthode**: `Startup(IConfiguration configuration)` - Constructeur (ligne 20)

4. **Namespace**: `P2FixAnAppDotNetCode`  
   **Classe**: `Startup`  
   **Méthode**: `ConfigureServices(IServiceCollection services)` - Enregistrement des services:
   - Ligne 29: `services.AddSingleton<ICart, Cart>()`
   - Ligne 30: `services.AddSingleton<ILanguageService, LanguageService>()`
   - Ligne 31: `services.AddTransient<IProductService, ProductService>()`
   - Ligne 32: `services.AddTransient<IProductRepository, ProductRepository>()`
   - Ligne 33: `services.AddTransient<IOrderService, OrderService>()`
   - Ligne 34: `services.AddTransient<IOrderRepository, OrderRepository>()`

5. **Namespace**: `P2FixAnAppDotNetCode`  
   **Classe**: `Startup`  
   **Méthode**: `Configure(IApplicationBuilder app, IHostingEnvironment env)` - Configuration du pipeline HTTP

#### Phase 3: Traitement de la requête HTTP (GET /)

6. **Namespace**: `P2FixAnAppDotNetCode.Controllers`  
   **Classe**: `ProductController`  
   **Méthode**: `ProductController(IProductService productService, ILanguageService languageService)` - Constructeur (ligne 15)

7. **Namespace**: `P2FixAnAppDotNetCode.Controllers`  
   **Classe**: `ProductController`  
   **Méthode**: `Index()` - Action par défaut (ligne 21)

8. **Namespace**: `P2FixAnAppDotNetCode.Models.Services`  
   **Classe**: `ProductService`  
   **Méthode**: `GetAllProducts()` - Récupération de tous les produits (ligne 24)

9. **Namespace**: `P2FixAnAppDotNetCode.Models.Repositories`  
   **Classe**: `ProductRepository`  
   **Méthode**: `GetAllProducts()` - Accès aux données des produits

#### Phase 4: Rendu de la vue

10. **Namespace**: `P2FixAnAppDotNetCode.Components`  
    **Classe**: `CartSummaryViewComponent`  
    **Méthode**: `CartSummaryViewComponent(ICart cart)` - Constructeur (ligne 12)

11. **Namespace**: `P2FixAnAppDotNetCode.Components`  
    **Classe**: `CartSummaryViewComponent`  
    **Méthode**: `Invoke()` - Rendu du composant de résumé du panier (ligne 15)

12. **Vue Razor**: `Views/Product/Index.cshtml` - Affichage final de la liste des produits

---

### 9. Déploiement Windows ✅

L'application a été déployée sous forme d'exécutable Windows:

```bash
dotnet publish P2FixAnAppDotNetCode/Diayma.csproj -c Release -r win-x64 --self-contained true
```

**Emplacement de l'exécutable**:
```
P2FixAnAppDotNetCode/bin/Release/netcoreapp2.0/win-x64/publish/
```

**Fichier principal**: `Diayma.exe`

**Lien de partage**: [À ajouter après upload sur Google Drive/OneDrive]

---

## 🌍 Améliorations optionnelles

### ✅ Ajout de la langue Wolof

Le support de la langue **Wolof** a été ajouté à l'application!

#### Modifications effectuées:

1. **Startup.cs** (lignes 50-51):
   ```csharp
   new CultureInfo("wo-SN"),
   new CultureInfo("wo"),
   ```

2. **Fichier de ressources créé**:
   - `Resources/Controllers/OrderController.wo.resx`
   - Traduction du message "CartEmpty": `"Baal ma sa panier dafa am!"`

#### Langues supportées:
- 🇬🇧 Anglais (en-GB, en-US, en)
- 🇫🇷 Français (fr-FR, fr)
- 🇸🇳 **Wolof (wo-SN, wo)** ✨ **NOUVEAU**

#### Comment tester:
1. Lancer l'application
2. Utiliser le sélecteur de langue en haut de la page
3. Sélectionner "Wolof" pour voir l'interface en Wolof

---

### 📦 Commits significatifs à effectuer

Trois commits importants recommandés:

```bash
# Commit 1: Correction des bugs
git add P2FixAnAppDotNetCode/Models/Cart.cs
git commit -m "Fix: Corriger le calcul du total du panier et NullReferenceException"

# Commit 2: Ajout du support Wolof
git add P2FixAnAppDotNetCode/Startup.cs P2FixAnAppDotNetCode/Resources/Controllers/OrderController.wo.resx
git commit -m "Feature: Ajouter le support de la langue Wolof"

# Commit 3: Documentation complète
git add README.md
git commit -m "Docs: Ajouter documentation complète avec réponses aux questions"
```

---

## 📁 Structure du projet

```
BoutiqueDiayma2025/
├── Diayma.sln                          # Fichier solution
├── README.md                           # Ce fichier
└── P2FixAnAppDotNetCode/
    ├── Components/                     # View Components
    │   ├── CartSummaryViewComponent.cs
    │   └── LanguageSelectorViewComponent.cs
    ├── Controllers/                    # Contrôleurs MVC
    │   ├── CartController.cs
    │   ├── LanguageController.cs
    │   ├── OrderController.cs
    │   └── ProductController.cs
    ├── Models/                         # Modèles de données
    │   ├── Cart.cs                     # ✅ Bugs corrigés
    │   ├── ICart.cs
    │   ├── Order.cs
    │   ├── Product.cs
    │   ├── Repositories/               # Accès aux données
    │   └── Services/                   # Logique métier
    ├── Resources/                      # Fichiers de localisation
    │   ├── Controllers/
    │   │   ├── OrderController.en.resx
    │   │   ├── OrderController.fr.resx
    │   │   └── OrderController.wo.resx # ✨ Nouveau (Wolof)
    │   ├── Models/
    │   └── Views/
    ├── Views/                          # Vues Razor
    ├── wwwroot/                        # Fichiers statiques
    ├── Startup.cs                      # ✅ Configuration (Wolof ajouté)
    ├── Program.cs                      # Point d'entrée
    └── Diayma.csproj                   # Fichier projet
```

---

## 🛠️ Technologies utilisées

| Technologie | Version | Usage |
|-------------|---------|-------|
| **ASP.NET Core** | 2.0 | Framework web MVC |
| **C#** | 7.0 | Langage de programmation |
| **Razor** | - | Moteur de templates |
| **Microsoft.Extensions.Localization** | 2.1.1 | Internationalisation |
| **ASP.NET Core Session** | - | Gestion de session |

---

## 🎯 Résumé des réalisations

- ✅ **2 bugs critiques corrigés** dans `Cart.cs`
- ✅ **Documentation complète** de tous les points de l'exercice
- ✅ **Support Wolof ajouté** (langue optionnelle)
- ✅ **Exécutable Windows déployé**
- ✅ **Points d'arrêt documentés** pour le débogage
- ✅ **Flux d'exécution tracé** en détail

---

## 📞 Contact

**Étudiant**: Mamadou Abdoul Hamid Diallo  
**Formation**: M2-GLSI  
**Institution**: ESP (École Supérieure Polytechnique)

---

**Projet réalisé dans le cadre de l'exercice P2FixAnAppDotNetCode**
