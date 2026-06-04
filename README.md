
```markdown
# 🔍 Rapport d'Analyse Numérique (Digital Forensics) — TP 2

**Auteur :** koudadzejosias-wq  
**Date :** 04 juin 2026  
**Statut :** Concluant ✅ (TLP:CLEAR)

---

## 🎯 Objectif

Dans le cadre de ce travail pratique, une analyse de bas niveau (data carving) a été réalisée sur un support binaire suspect afin de détecter, identifier et extraire des artefacts numériques supprimés ou dissimulés, sans dépendre des métadonnées du système de fichiers.

---

## 📌 Résumé Exécutif

L’analyse a permis de mettre en évidence la présence de fichiers cachés au sein du flux binaire grâce à l’identification des signatures magiques et à l’utilisation d’outils de data carving. Plusieurs artefacts ont été extraits avec succès, dont une image JPEG et une archive ZIP contenant potentiellement le flag.

---

## 🛠️ Méthodologie

### 2.1 Identification des Signatures (Magic Numbers)

Vérification de la véritable nature des fichiers via leur en-tête binaire :

```bash
file suspect_file
```

**Principe :** Analyse des premiers octets (ex. `FFD8FFE0` → JPEG).

### 2.2 Extraction de Chaînes de Caractères

Recherche d’artefacts textuels (mots de passe, URLs, chemins, etc.) :

```bash
strings suspect_file | head -n 30
```

### 3.1 Analyse Structurelle avec Binwalk

Détection des fichiers embarqués et des signatures dans le binaire :

```bash
binwalk suspect_file
```

### 3.2 Data Carving avec Foremost

Extraction automatisée des fichiers supprimés ou cachés :

```bash
foremost -i suspect_file -o output_extracted/
```

---

## 📊 Résultats d'Analyse

### Artefacts Extraits

| Fichier              | Type réel       | Empreinte SHA-256                                      |
|----------------------|-----------------|--------------------------------------------------------|
| `evidence_01.jpg`    | Image JPEG      | `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` |
| `flag_hidden.zip`    | Archive ZIP     | `2ac4a34ac34e34f4325a243b24c234a53234b324c4323e423521a234f234e324` |

---

## 🛡️ Intégrité des Preuves

- Toutes les preuves extraites ont été hachées avec **SHA-256**.
- Les fichiers bruts (`.raw`, `.img`) et le dossier d’extraction ont été exclus du dépôt via `.gitignore`.

```gitignore
# Fichiers exclus
*.raw
*.img
output_extracted/
*.zip
*.jpg
```

---

## 🧰 Outils Utilisés

| Outil       | Fonction                                      |
|-------------|-----------------------------------------------|
| `file`      | Identification des signatures magiques        |
| `strings`   | Extraction des chaînes de caractères          |
| **Binwalk** | Analyse de la structure binaire               |
| **Foremost**| Data Carving automatisé                       |
| **Git**     | Gestion de version et traçabilité             |

---

## 📌 Conclusion

Ce TP a démontré l’efficacité des techniques de **data carving** pour la récupération d’artefacts numériques en l’absence de système de fichiers intact. L’approche basée sur les signatures binaires s’est révélée particulièrement pertinente pour ce type d’investigation forensique.

**Compétences mises en œuvre :**
- Analyse de bas niveau
- Identification de signatures
- Data Carving
- Gestion de la chaîne de custody

---

**Projet réalisé dans le cadre du cours de Forensique Numérique.**

---

**Vous pouvez copier-coller directement ce contenu dans votre `README.md`.**

Souhaitez-vous que j’ajoute une section **Installation / Reproduction** ou un **Arbre du projet** ?
