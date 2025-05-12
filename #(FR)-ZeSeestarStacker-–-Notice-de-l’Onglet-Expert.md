

## Objectif de l’onglet Expert

L’onglet Expert de ZeSeestarStacker est destiné aux utilisateurs souhaitant ajuster manuellement les paramètres du pipeline de traitement. Par défaut, tous les réglages sont optimisés pour offrir de bons résultats sans intervention, mais dans certains cas particuliers ou pour les utilisateurs avancés, des ajustements personnalisés peuvent s’avérer utiles.

**⚠️ Avertissement :** Modifier ces paramètres peut affecter la qualité du traitement. Les valeurs par défaut sont sûres et largement testées. À utiliser avec prudence.
![image](https://github.com/user-attachments/assets/4292dedb-64b0-4bb7-a68d-06b183a984ea)

---

## Paramètres disponibles

### 🔧 Correction des Pixels Chauds

* **Activer la correction des pixels chauds :** Applique la détection et la correction automatique des pixels défectueux.
* **Seuil (sigma) :** Sensibilité de la détection. Plus élevé = plus strict ; plus bas = plus agressif.
* **Taille du voisinage :** Zone locale utilisée pour détecter les anomalies. Doit être un nombre impair.

### 🌈 Équilibrage Chromatique

* **Activer la correction chromatique :** Active l’ajustement automatique des couleurs sur les bords et coutures de mosaïques.
* **Rayon de flou :** Douceur des transitions sur les coutures.
* **Taille de bordure :** Distance depuis les bords sur laquelle s’applique l’analyse.
* **Limites Rouge/Bleu :** Empêche les corrections de couleur excessives.

### 🪄 Neutralisation du Fond (Polynôme 2D)

* **Activer la neutralisation du fond :** Aplatissement automatique du fond du ciel.
* **Taille de grille :** Découpage utilisé pour ajuster un fond polynomial (ex. 16x16).
* **Percentiles bas/haut :** Sensibilité aux gradients sombres/clairs.
* **Facteur écart-type :** Plus élevé = traitement plus doux.
* **Limites de gain :** Évite les sur-corrections (notamment du vignettage).

### 🧪 SCNR (Suppression Sélective du Vert)

* **Activer SCNR final (canal vert) :** Supprime le bruit verdâtre résiduel après empilement.
* **Intensité :** Puissance de la suppression (0.0 à 1.0).
* **Préserver la luminosité :** Conserve la luminance globale de l’image.

### ✂️ Rognage des Bords

* **Pourcentage de rognage :** Retire un pourcentage des bords de l’image finale. Utile pour éliminer les zones instables ou mal couvertes.

### ☁️ Feathering (lissage des cartes de poids)

* **Activer le Feathering :** Adoucit les transitions entre zones à forte et faible contribution.
* **Rayon de flou :** Contrôle la douceur des bordures estompées.

### ⚖️ Masquage des Zones à Faible Contribution (Low WHT)

* **Activer le masquage Low WHT :** Cache les zones statistiquement peu fiables.
* **Seuil Percentile :** Les valeurs de WHT en dessous de ce seuil sont atténuées.
* **Rayon d’adoucissement :** Transition douce autour des zones masquées.

---

## Bonnes pratiques

* Ne changez **aucun paramètre** sans bien comprendre son effet.
* Utilisez toujours la **prévisualisation** avant de sauvegarder l’image finale.
* En cas d’artefacts colorés ou de gradients, ajustez **l’équilibrage chromatique** ou la **neutralisation du fond**.
* Utilisez **Feathering** ou **rognage** pour corriger les artefacts en bordure (mosaïques, recouvrements partiels).

## Notes

* Tous les réglages experts sont sauvegardés par session.
* Des infobulles sont disponibles pour chaque paramètre dans l’interface.
* Certains réglages sont inactifs selon le mode d’empilement (par ex. Drizzle).

---

## Résumé

L’onglet Expert permet un contrôle avancé des étapes de correction et de combinaison. Bien utilisé, il permet d’améliorer le rendu des structures faibles, de corriger des données difficiles, et de peaufiner les résultats finaux. Mais un mauvais usage peut nuire à la qualité : ajustez avec soin !
