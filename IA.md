\# Journal d'utilisation de l'IA — Projet SOC/DFIR



\*\*Projet :\*\* Investigation numérique (DFIR) – M57 Patents : Exfiltration of Corporate Intellectual Property



\*\*IA utilisée :\*\* ChatGPT



\*\*Période de travail :\*\* Décembre 2026



\---



\# Partie 3 — M57 Patents



\## 1. Comprendre le flux alternatif Zone.Identifier



\*\*Demande :\*\* À quoi sert le flux `Zone.Identifier` dans Windows et que signifie la valeur `ZoneId=3` retrouvée dans les métadonnées d'un fichier ?



\*\*Réponse de l'IA :\*\* Le flux `Zone.Identifier` est un flux de données alternatif NTFS (ADS) utilisé par Windows pour conserver des informations sur la provenance d'un fichier. La valeur `ZoneId=3` indique que Windows associe le fichier à la zone Internet.



\*\*Gardé :\*\* L'explication du fonctionnement des flux alternatifs NTFS et de la signification de `ZoneId=3`.



\*\*Résultat :\*\* J'ai identifié cette information dans les métadonnées de `invsecr2.exe` et `microscope.jpg`. Cela constitue un indice sur leur provenance, mais ne permet pas de retrouver leur URL d'origine ni de prouver qui les a téléchargés.



\*\*Trace du travail :\*\* Analyse des métadonnées et du flux `Zone.Identifier` dans Autopsy.



\---



\## 2. Interpréter la détection de chiffrement dans Autopsy



\*\*Demande :\*\* Comment interpréter le résultat `Content-only Encryption (Archive File)` affiché par Autopsy lors de l'analyse de l'archive `01.zip` ?



\*\*Réponse de l'IA :\*\* Ce résultat indique qu'Autopsy a détecté un chiffrement portant sur le contenu de l'archive. Les informations permettant d'identifier les fichiers peuvent rester visibles, alors que leur contenu nécessite un mot de passe pour être consulté.



\*\*Gardé :\*\* L'explication de la différence entre les informations visibles dans une archive et les données chiffrées qu'elle contient.



\*\*Résultat :\*\* J'ai identifié dans `01.zip` un dossier `Immortality` contenant notamment deux fichiers TIFF protégés par mot de passe : `us005026637-001.tif` et `us006982168-001.tif`. Le mot de passe `nitro`, retrouvé dans un e-mail suspect, a été essayé sans succès.



\*\*Trace du travail :\*\* Résultat de l'analyse d'Autopsy et observation du contenu de l'archive avec l'Explorateur Windows et WinRAR.





