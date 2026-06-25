# Guide Canva — Présentation Soutenance TerraScore

## Fichiers disponibles

| Fichier | Description |
|---------|-------------|
| `../TerraScore_Soutenance_Master.pptx` | Présentation complète (19 slides) — **à importer dans Canva** |
| `../charts/*.png` | 9 graphiques haute résolution (200 DPI) |
| `CANVA_SLIDES_TEXTE.csv` | Texte slide par slide pour Canva Bulk Create |
| `PALETTE_CANVA.txt` | Codes couleurs à appliquer dans Canva |

---

## Méthode recommandée : Importer le PPTX dans Canva

### Étape 1 — Ouvrir Canva
1. Allez sur [https://www.canva.com](https://www.canva.com)
2. Connectez-vous à votre compte

### Étape 2 — Importer la présentation
1. Cliquez sur **Créer un design** → **Importer un fichier**
2. Sélectionnez `TerraScore_Soutenance_Master.pptx`
3. Canva convertit automatiquement les 19 slides

### Étape 3 — Appliquer un template Canva professionnel
1. Une fois importé, cliquez sur **Design** (panneau gauche)
2. Recherchez : **"Business Presentation Green"** ou **"Thesis Defense"** ou **"Finance Pitch Deck"**
3. Appliquez le template sur toutes les slides (Canva préserve le contenu)

### Étape 4 — Personnaliser la charte graphique TerraScore

Copiez ces couleurs dans **Couleurs de la marque** (Canva Pro) :

```
Vert profond (principal)  : #0B3D2E
Vert émeraude (secondaire): #1A6B4A
Teal (accent)             : #14B8A6
Or (highlights)           : #F59E0B
Ardoise (texte)           : #0F172A
Fond clair                : #F8FAFC
```

**Polices recommandées dans Canva :**
- Titres : **Plus Jakarta Sans** ou **Montserrat Bold**
- Corps : **Inter** ou **Open Sans**

### Étape 5 — Remplacer / enrichir les graphiques
Les graphiques sont déjà intégrés. Pour les rendre plus "Canva" :
1. Cliquez sur un graphique → **Modifier**
2. Ou glissez les PNG depuis `charts/` pour remplacer
3. Utilisez **Éléments → Graphiques** pour des versions animées

### Étape 6 — Ajouter les captures TerraScore du rapport
Depuis votre rapport PDF (Figures 1–15), importez dans Canva :
- Figure 4 : Dashboard KPI
- Figure 8 : Jauge de risque
- Figure 9 : Carte interactive Maroc

→ **Télévers":" → glissez sur les slides 7 (Plateforme) et 14 (Régional)

### Étape 7 — Exporter
1. **Partager** → **Télécharger**
2. Format : **Microsoft PowerPoint (.pptx)** pour la soutenance
3. Ou **PDF** pour le jury

---

## Méthode alternative : Canva Magic Design (IA)

1. Canva → **Créer un design** → **Présentation**
2. Cliquez **Magic Design** (ou "Générer avec l'IA")
3. Collez le texte du fichier `CANVA_PROMPT.txt`
4. Choisissez le style **"Professional Green Business"**
5. Importez ensuite les graphiques PNG depuis `charts/`

---

## Méthode Bulk Create (Canva Pro)

1. Canva → **Créer un design** → **Bulk Create**
2. Importez `CANVA_SLIDES_TEXTE.csv`
3. Choisissez un template de présentation académique
4. Canva génère automatiquement toutes les slides

---

## Structure des 19 slides (15–20 min de soutenance)

| # | Slide | Durée suggérée |
|---|-------|----------------|
| 1 | Titre | 30 s |
| 2 | Plan | 30 s |
| 3 | Contexte Maroc | 2 min |
| 4 | Problématique | 1,5 min |
| 5 | Hypothèses H1–H4 | 1 min |
| 6 | CRISP-DM | 1 min |
| 7 | TerraScore (fonctionnalités) | 1,5 min |
| 8 | Architecture technique | 1 min |
| 9 | Données & variables | 1,5 min |
| 10 | Modélisation C1/C2/C3 | 1 min |
| 11 | **Résultats AUC** ★ | 2 min |
| 12 | Courbes ROC | 1 min |
| 13 | Analyse sectorielle | 1 min |
| 14 | Cartographie régionale | 1 min |
| 15 | SHAP explicabilité | 1 min |
| 16 | Impact bancaire | 1 min |
| 17 | Limites & perspectives | 1,5 min |
| 18 | Conclusion | 1 min |
| 19 | Merci / Questions | — |

---

## Conseils pour la soutenance

- **Slide 11** est la plus importante : insister sur AUC 0,891 et recall +16,8%
- Préparer une **démo live** de TerraScore (Streamlit) si possible
- Anticiper la question : *"Données synthétiques ?"* → répondre avec la calibration HCP/BAM/WRI
- Garder 2–3 slides de backup (matrice de confusion, benchmarks littérature)
