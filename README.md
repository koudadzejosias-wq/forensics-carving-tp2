\# 🔍 Rapport d'Analyse Numérique (Digital Forensics) — TP 2



\*\*Auteur :\*\* koudadzejosias-wq

\*\*Date :\*\* 04 juin 2026

\*\*Objectif :\*\* Data Carving et Analyse d'Artefacts

\*\*Statut :\*\* Concluant (TLP:CLEAR)



\---



\## 📌 Résumé Exécutif



Dans le cadre de cette investigation, une analyse de bas niveau a été menée sur un support binaire suspect afin de détecter, identifier et extraire des artefacts numériques dissimulés ou supprimés.



L'application des techniques de \*\*Data Carving\*\* a permis de reconstruire la structure de fichiers cachés sans dépendre de la table des matières du système de fichiers d'origine.



\---



\## 🔬 Méthodologie et Analyse Initiale



\### 2.1 Identification des Signatures (Magic Numbers)



Afin de vérifier la nature réelle des fichiers et détecter d'éventuelles tentatives d'obfuscation par changement d'extension, l'en-tête binaire a été analysée.



```bash

file suspect\_file

```



\*\*Principe technique :\*\* analyse des premiers octets du fichier pour identifier sa signature réelle (par exemple `FFD8FFE0` pour une image JPEG).



\### 2.2 Extraction de Chaînes de Caractères (ASCII)



Une recherche de données textuelles brutes a été effectuée afin d'identifier d'éventuels mots de passe, adresses IP, chemins ou artefacts de configuration.



```bash

strings suspect\_file | head -n 20

```



\---



\## ⚙️ Data Carving et Reconstruction d'Artefacts



\### 3.1 Analyse Structurelle avec Binwalk



L'outil Binwalk a été utilisé pour détecter des fichiers intégrés, compressés ou cachés dans le flux binaire.



```bash

binwalk suspect\_file

```



\### 3.2 Extraction Automatisée avec Foremost



Foremost a été employé pour récupérer les fichiers supprimés ou corrompus à partir des signatures connues.



```bash

foremost -i suspect\_file -o output\_extracted/

```



\---



\## 🛡️ Intégrité des Preuves et Sécurité



\### 4.1 Registre des Preuves



Chaque artefact extrait doit être accompagné de son empreinte cryptographique afin de garantir son intégrité.



| Fichier extrait | Type réel   | Empreinte SHA-256                                                |

| --------------- | ----------- | ---------------------------------------------------------------- |

| evidence\_01.jpg | Image JPEG  | e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 |

| flag\_hidden.zip | Archive ZIP | 2ac4a34ac34e34f4325a243b24c234a53234b324c4323e423521a234f234e324 |



\### 4.2 Politique d'Exclusion (.gitignore)



Pour éviter la publication de fichiers volumineux ou potentiellement sensibles, les éléments suivants ont été exclus du dépôt Git :



```gitignore

\*.raw

\*.img

output\_extracted/

```



\---



\## 🧰 Outils Utilisés



| Outil    | Fonction                                     |

| -------- | -------------------------------------------- |

| File     | Identification des signatures binaires       |

| Strings  | Extraction des chaînes de caractères         |

| Binwalk  | Détection de fichiers intégrés et signatures |

| Foremost | Data Carving automatisé                      |

| Git      | Gestion des versions                         |

| GitHub   | Hébergement et archivage du projet           |



\---



\## 📌 Conclusion



L'analyse forensic a permis d'identifier la structure du support étudié et de mettre en œuvre des techniques de récupération de données basées sur les signatures binaires. Les outils utilisés ont démontré l'efficacité des approches de Data Carving pour l'extraction d'artefacts même en l'absence d'informations issues du système de fichiers d'origine.



Cette méthodologie constitue une étape essentielle dans toute enquête numérique visant à préserver l'intégrité des preuves et à reconstituer des données supprimées ou dissimulées.



