# Journal d'utilisation de l'IA — Projet SOC/DFIR

**Projet :** Investigation numérique (DFIR) – M57 Patents : Exfiltration of Corporate Intellectual Property

**IA utilisée :** ChatGPT

**Période de travail :** Décembre 2026

---

# M57 Patents

## 1. Comprendre le flux alternatif Zone.Identifier

**Demande :** À quoi sert le flux `Zone.Identifier` dans Windows et que signifie la valeur `ZoneId=3` retrouvée dans les métadonnées d'un fichier ?

**Réponse de l'IA :** Le flux `Zone.Identifier` est un flux de données alternatif NTFS (ADS) utilisé par Windows pour conserver des informations sur la provenance d'un fichier. La valeur `ZoneId=3` indique que Windows associe le fichier à la zone Internet.

**Gardé :** L'explication du fonctionnement des flux alternatifs NTFS et de la signification de `ZoneId=3`.

**Résultat :** J'ai identifié cette information dans les métadonnées de `invsecr2.exe` et `microscope.jpg`. Cela constitue un indice sur leur provenance, mais ne permet pas de retrouver leur URL d'origine ni de prouver qui les a téléchargés.

**Trace du travail :** Analyse des métadonnées et du flux `Zone.Identifier` dans Autopsy.

---

## 2. Interpréter la détection de chiffrement dans Autopsy

**Demande :** Comment interpréter le résultat `Content-only Encryption (Archive File)` affiché par Autopsy lors de l'analyse de l'archive `01.zip` ?

**Réponse de l'IA :** Ce résultat indique qu'Autopsy a détecté un chiffrement portant sur le contenu de l'archive. Les informations permettant d'identifier les fichiers peuvent rester visibles, alors que leur contenu nécessite un mot de passe pour être consulté.

**Gardé :** L'explication de la différence entre les informations visibles dans une archive et les données chiffrées qu'elle contient.

**Résultat :** J'ai identifié dans `01.zip` un dossier `Immortality` contenant notamment deux fichiers TIFF protégés par mot de passe : `us005026637-001.tif` et `us006982168-001.tif`. Le mot de passe `nitro`, retrouvé dans un e-mail suspect, a été essayé sans succès.

**Trace du travail :** Résultat de l'analyse d'Autopsy et observation du contenu de l'archive avec l'Explorateur Windows et WinRAR.

---

## 3. Retrouver des traces de téléchargement et d'utilisation d'un exécutable

**Demande :** J'ai retrouvé `invsecr2.exe` sur le poste de Charlie et sur sa clé USB. Comment je peux déterminer si le fichier a été téléchargé depuis Internet et retrouver des traces de son utilisation ?

**Réponse de l'IA :** Il est possible de croiser les métadonnées du fichier avec d'autres traces Windows. Le flux `Zone.Identifier` peut indiquer que Windows associe le fichier à la zone Internet. D'autres artefacts, comme l'historique de téléchargement du navigateur ou des traces d'exécution, peuvent apporter des éléments complémentaires.

**Gardé :** L'idée de ne pas se limiter aux propriétés du fichier et de rechercher plusieurs traces indépendantes pour reconstituer son parcours.

**Résultat :** J'ai retrouvé des informations sur le téléchargement d'Invisible Secrets dans la base `downloads.sqlite` du poste de Charlie, ainsi qu'un flux `Zone.Identifier` sur la copie présente sur la clé USB. Ces éléments permettent de documenter sa présence et sa provenance, sans que le flux seul prouve qui a effectué le téléchargement.

**Trace du travail :** Analyse de `invsecr2.exe`, de son flux `Zone.Identifier` et de la base `downloads.sqlite` dans Autopsy.

---

## 4. Examiner les différences entre plusieurs images

**Demande :** J'ai retrouvé plusieurs images qui semblent avoir des versions presque identiques, comme `astronaut.jpg` et `astronaut1.jpg`. Qu'est-ce que je peux vérifier pour savoir si elles ont été modifiées ou si des données ont été ajoutées dedans ?

**Réponse de l'IA :** Il est utile de comparer les tailles, les empreintes cryptographiques et les métadonnées des fichiers, puis d'examiner leur contenu. Une différence de taille ou de hash montre que les fichiers ne sont pas identiques, mais ne suffit pas à prouver qu'ils contiennent des données cachées. Des outils adaptés à la stéganographie peuvent ensuite être utilisés pour vérifier cette hypothèse.

**Gardé :** La nécessité de comparer plusieurs caractéristiques des images et de ne pas conclure à la présence de données cachées sur la seule base d'une différence de taille ou de hash.

**Résultat :** J'ai comparé les images présentes sur la clé USB de Charlie. Certaines avaient des tailles et des empreintes différentes malgré une apparence visuelle proche. J'ai ensuite poursuivi l'analyse avec Invisible Secrets.

**Trace du travail :** Comparaison des fichiers `astronaut.jpg`, `astronaut1.jpg`, `microscope.jpg` et `microscope1.jpg` dans Autopsy.

---

## 5. Vérifier si un logiciel a laissé des traces d'utilisation

**Demande :** Est-ce qu'il existe des traces dans Windows qui permettent de savoir si un logiciel a été utilisé, même si je ne retrouve pas directement son historique ?

**Réponse de l'IA :** Plusieurs artefacts Windows peuvent aider à rechercher des traces d'utilisation d'un logiciel. Selon le système et les données disponibles, on peut notamment examiner les raccourcis, les fichiers récemment utilisés, les clés du registre liées à l'activité utilisateur et les journaux ou bases de données associés aux applications. Chaque artefact doit être interprété en tenant compte de ses limites.

**Gardé :** Le fait qu'il existe plusieurs sources de traces possibles et qu'il faut les croiser plutôt que de se baser sur un seul artefact.

**Résultat :** Ces pistes m'ont permis d'orienter les recherches vers les éléments disponibles dans l'image disque, en complément des fichiers du logiciel retrouvés sur la clé USB.

**Trace du travail :** Recherches d'artefacts Windows dans l'image du poste de Charlie avec Autopsy.

---

## 6. Comprendre le fonctionnement d'Invisible Secrets

**Demande :** J'ai retrouvé le logiciel Invisible Secrets sur la clé USB de Charlie. Comment fonctionne ce logiciel et comment je peux vérifier s'il a servi à cacher des fichiers dans les images ?

**Réponse de l'IA :** Invisible Secrets est un logiciel qui permet notamment de dissimuler des données dans des fichiers supports, comme des images, et de protéger les données cachées par mot de passe. Pour vérifier son utilisation, il faut rapprocher la présence du logiciel des fichiers susceptibles de servir de supports et rechercher des éléments permettant de réaliser une extraction avec le programme.

**Gardé :** Le principe de la stéganographie et la nécessité de disposer du logiciel ainsi que du mot de passe adapté pour extraire les données cachées.

**Résultat :** J'ai utilisé Invisible Secrets pour examiner `astronaut1.jpg` et extraire un fichier ODT.

**Trace du travail :** Présence de `invsecr2.exe` sur la clé USB et extraction réalisée avec Invisible Secrets.

---

## 7. Examiner le fichier ODT extrait d'une image

**Demande :** J'ai réussi à extraire un fichier ODT depuis `astronaut1.jpg`. Comment je peux examiner son contenu et ses métadonnées pour voir s'il y a des informations intéressantes pour l'enquête ?

**Réponse de l'IA :** Il faut examiner à la fois le contenu lisible du document et ses propriétés internes. Les métadonnées peuvent notamment donner des indications sur les dates de création et de modification, le logiciel utilisé et les modifications apportées au document. Ces informations doivent être comparées aux dates présentes dans le système de fichiers.

**Gardé :** La distinction entre les informations présentes dans le texte du document et celles apportées par ses métadonnées.

**Résultat :** L'examen de `Nitroba work.odt` m'a permis de relever des références de brevets et des informations de datation dans les propriétés du document.

**Trace du travail :** Analyse du contenu et des métadonnées de `Nitroba work.odt`, extrait de `astronaut1.jpg`.

---

## 8. Examiner des fichiers d'e-mails vides

**Demande :** J'ai retrouvé des fichiers correspondant à des e-mails, mais ils sont vides dans Autopsy. Est-ce qu'il y a quand même quelque chose que je peux en tirer ou est-ce que je dois simplement signaler leur présence ?

**Réponse de l'IA :** Si les fichiers ont une taille nulle et qu'aucun contenu n'est récupérable, il n'est pas possible de reconstituer le corps des messages à partir de ces seuls fichiers. Leur nom, leur emplacement et les métadonnées disponibles peuvent toutefois être relevés comme des indices. Il faut éviter d'en déduire le contenu ou les destinataires sans autre élément.

**Gardé :** La distinction entre la présence d'une trace de fichier e-mail et la possibilité de connaître le contenu du message.

**Résultat :** J'ai relevé la présence de deux fichiers d'e-mails de taille nulle sur la clé USB de Charlie, sans leur attribuer de contenu qui ne pouvait pas être vérifié.

**Trace du travail :** Analyse des fichiers présents dans le dossier `Email` de la clé USB de Charlie avec Autopsy.

---

## Bilan de l'utilisation de l'IA

Au cours de ce projet, j'ai principalement utilisé ChatGPT pour comprendre certains résultats d'Autopsy, interpréter des métadonnées et identifier des pistes d'analyse lorsque je rencontrais des difficultés.

Les échanges m'ont notamment aidé à mieux comprendre plusieurs chose comme les résultats de détection de chiffrement, les traces Windows et le principe de la stéganographie. Ils m'ont également aidé à examiner les fichiers extraits et à interpréter les limites de certaines traces retrouvées.
