<div align="center">

# Contrôle d'accès vocal multilingue par CNN

**Ouvrez une porte virtuelle à la voix, en français, en anglais ou en arabe.**

![Python](https://img.shields.io/badge/Python-3.10%20à%203.14-3776AB?logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/Entraînement-TensorFlow%20%2F%20Keras-FF6F00?logo=tensorflow&logoColor=white)
![Interface](https://img.shields.io/badge/Interface-CustomTkinter-1F6797)

![Démonstration : la porte s'ouvre, la personne entre, puis la porte se referme](docs/images/demo.gif)

</div>

Un réseau de neurones convolutif (CNN) écoute le micro, reconnaît six commandes et rejette tout le reste. La porte s'anime et répond avec une phrase dans la langue de la commande.

> [!IMPORTANT]
> Projet d'études. La porte est **simulée** : ce n'est pas un système de sécurité. Le modèle reconnaît la phrase, pas la personne qui parle.

## Sommaire

- [Aperçu](#aperçu)
- [Fonctionnement](#fonctionnement)
- [Installation](#installation)
- [Utilisation](#utilisation)
- [Résultats](#résultats)
- [Données](#données)
- [Entraîner le modèle](#entraîner-le-modèle)
- [Structure du projet](#structure-du-projet)
- [Limites](#limites)
- [Problèmes fréquents](#problèmes-fréquents)
- [Équipe](#équipe)

## Aperçu

| Français : la porte s'ouvre | Arabe : la porte se ferme |
|:---:|:---:|
| ![Interface en français, porte ouverte](docs/images/interface_ouverte.png) | ![Interface en arabe, porte fermée](docs/images/interface_arabe.png) |

| Langue | Ouvrir | Fermer |
|---|---|---|
| Français | Ouvre la porte | Ferme la porte |
| Anglais | Open the door | Close the door |
| Arabe | افتح الباب | أغلق الباب |

- **Écoute automatique :** l'enregistrement s'arrête quand vous avez fini de parler.
- **État de la porte :** si elle est déjà ouverte, elle répond « La porte est déjà ouverte » et ne bouge pas.
- **Ma voix :** l'application peut s'adapter à votre accent avec 5 enregistrements.
- **Sons modifiables :** un dossier par commande.
- **Sans Internet :** tout fonctionne sur votre ordinateur.

## Fonctionnement

```mermaid
flowchart LR
    A["Micro"] --> B["Détection<br>de la parole"]
    B --> C["Spectrogramme<br>log-Mel 64 × 201"]
    C --> D["CNN<br>5 blocs"]
    D --> E{"Confiance<br>≥ 0,72 ?"}
    E -- non --> F["Commande refusée"]
    E -- oui --> G{"Porte déjà dans<br>cet état ?"}
    G -- oui --> H["« Déjà ouverte »"]
    G -- non --> I["La porte bouge<br>et répond"]
```

Chaque commande devient une image du son. Le CNN apprend à distinguer ces images :

![Spectrogrammes log-Mel des six commandes](docs/images/spectrogrammes.png)

| Étape | Détail |
|---|---|
| Prétraitement | Mono, 16 kHz, parole isolée, durée fixe de 2 s |
| Entrée du CNN | Spectrogramme log-Mel, 64 bandes × 201 instants |
| 5 blocs de convolution | Conv2D 3×3, BatchNorm, ReLU, MaxPooling, Dropout (24, 48, 72, 96 et 128 filtres) |
| Classification | Dense 128, puis Softmax sur 7 classes |
| Taille | Environ 414 000 paramètres |

L'entraînement utilise TensorFlow. L'application refait les mêmes calculs avec NumPy : elle n'a pas besoin de TensorFlow.

## Installation

Il faut Python 3.10 à 3.14. Remplacez `VOTRE_COMPTE` et `VOTRE_DEPOT` par les vôtres.

```bash
git clone https://github.com/VOTRE_COMPTE/VOTRE_DEPOT.git
cd VOTRE_DEPOT
```

**Windows**

```powershell
py -m venv venv
.\venv\Scripts\python.exe -m pip install -r requirements_application.txt
```

**macOS et Linux**

```bash
python3 -m venv venv
venv/bin/python -m pip install -r requirements_application.txt
```

Sous Linux, ajoutez Tk et PortAudio : `sudo apt install python3-tk libportaudio2`.

## Utilisation

**Windows**

```powershell
.\venv\Scripts\python.exe Application\app_customtkinter.py
```

**macOS et Linux**

```bash
venv/bin/python Application/app_customtkinter.py
```

Cliquez sur **Parler** et dites une commande. L'anneau de la lune bouge avec votre voix.

### Adapter l'application à votre voix

<img src="docs/images/ma_voix.png" alt="Écran Ma voix" width="620">

Si une commande est souvent refusée, cliquez sur **Ma voix**, puis sur **Apprendre**, et dites-la 5 fois. Vos enregistrements restent dans `Dataset/mes_enregistrements/`, un dossier que Git ignore.

### Changer les sons

Déposez un fichier MP3, WAV ou MP4 dans `Application/sons/<commande>/`, par exemple `Application/sons/fr_open/`. S'il y a plusieurs fichiers, l'application en choisit un au hasard. Un fichier `.txt` du même nom contient le texte de la bulle.

### Ligne de commande

| Commande | Effet |
|---|---|
| `app_customtkinter.py --fichier audio.wav` | Reconnaît un fichier, sans fenêtre |
| `app_customtkinter.py --diagnostic` | Vérifie les bibliothèques, le micro et le modèle |

## Résultats

Mesurés sur des **voix absentes de l'entraînement**. Le seuil de rejet (0,72) a été choisi sur les données de validation.

| Groupe de test | Justes | Taux | Intervalle à 95 % |
|---|---:|---:|---:|
| **Commandes humaines** | 125 / 134 | 93,3 % | 88 % à 96 % |
| dont français | 15 / 16 | 93,8 % | 72 % à 99 % |
| dont anglais | 97 / 101 | 96,0 % | 90 % à 98 % |
| dont arabe | 13 / 17 | 76,5 % | 53 % à 90 % |
| Parole humaine hors commande, rejetée | 169 / 169 | 100,0 % | 98 % à 100 % |
| Bruits et silences, rejetés | 41 / 41 | 100,0 % | 91 % à 100 % |
| Phrases proches (synthèse), rejetées | 305 / 311 | 98,1 % | 96 % à 99 % |

<table>
<tr>
<td width="55%"><img src="docs/images/matrice_confusion.png" alt="Matrice de confusion"></td>
<td width="45%"><img src="docs/images/courbe_exactitude.png" alt="Exactitude pendant l'entraînement"></td>
</tr>
</table>

Les 9 commandes humaines manquées sont toutes des **refus** : la porte n'a jamais fait l'action inverse.

**Avec du bruit de fond.** Les mêmes commandes humaines, placées dans un enregistrement de 3 s (simulation, sans vrai micro) :

| Situation | Rapport signal/bruit | Commandes reconnues |
|---|---:|---:|
| Pièce calme | 30 dB | 93 % |
| Bruit léger | 20 dB | 90 % |
| Bruit net | 10 dB | 87 % |
| Bruit fort | 5 dB | 72 % |
| Bruit aussi fort que la voix | 0 dB | 44 % |

## Données

Le jeu de données a été construit pour ce projet : **4 576 clips**, avec des locuteurs différents entre l'entraînement, la validation et le test. `Dataset/metadata.csv` donne la source et la licence de chaque clip.

| Classe | Phrase | Voix humaines | Voix de synthèse | Bruits réels |
|---|---|---:|---:|---:|
| `fr_open` | Ouvre la porte | 36 | 124 | – |
| `fr_close` | Ferme la porte | 21 | 119 | – |
| `en_open` | Open the door | 229 | 214 | – |
| `en_close` | Close the door | 144 | 218 | – |
| `ar_open` | افتح الباب | 41 | 227 | – |
| `ar_close` | أغلق الباب | 21 | 227 | – |
| `no_command` | Autre parole, bruit ou silence | 872 | 1797 | 286 |
| **Total** | | **1364** | **2926** | **286** |

Les voix humaines ont été extraites de corpus publics, puis contrôlées par reconnaissance vocale automatique. Les voix de synthèse sont toujours signalées et évaluées à part.

<details>
<summary><b>Sources et licences</b></summary>

| Source | Contenu | Licence |
|---|---|---|
| [Common Voice 17](https://huggingface.co/datasets/fsicoli/common_voice_17_0) | Voix françaises et arabes, silences | CC0 1.0 |
| [MLS English](https://huggingface.co/datasets/parler-tts/mls_eng_10k) | Voix anglaises | CC BY 4.0 |
| [MLS French](https://huggingface.co/datasets/facebook/multilingual_librispeech) | Voix françaises | CC BY 4.0 |
| [LibriSpeech](https://huggingface.co/datasets/openslr/librispeech_asr) | Voix anglaises | CC BY 4.0 |
| [MASC](https://huggingface.co/datasets/MohamedRashad/MASC-Arabic) | Voix arabes | CC BY 4.0 |
| [SADA 2022](https://huggingface.co/datasets/MohamedRashad/SADA22) | Voix arabes | CC BY-NC-SA 4.0 |
| [ESC-50](https://github.com/karolpiczak/ESC-50) | Bruits réels | CC BY-NC 3.0 |
| [MSWC](https://huggingface.co/datasets/MLCommons/ml_spoken_words) | 300 mots arabes, pendant l'entraînement seulement | CC BY 4.0 |
| [Piper](https://huggingface.co/rhasspy/piper-voices) | Voix de synthèse | CC BY 4.0, CC BY-SA 4.0 |
| [XTTS-v2](https://huggingface.co/coqui/XTTS-v2) | Voix de synthèse | CPML, non commercial |
| [Supertonic-3](https://huggingface.co/Supertone/supertonic-3) | Voix de synthèse, phrases de la porte | OpenRAIL-M |

**SADA, ESC-50 et XTTS-v2 interdisent l'usage commercial.** Le jeu complet est réservé aux études et à la recherche. Police de l'interface : Tajawal (OFL).

</details>

## Entraîner le modèle

Le modèle fourni est déjà entraîné. Pour ouvrir le notebook sous Windows (sur macOS et Linux, remplacez `.\venv\Scripts\python.exe` par `venv/bin/python`) :

```powershell
.\venv\Scripts\python.exe -m pip install -r requirements.txt
.\venv\Scripts\python.exe -m jupyter notebook Notebook\Controle_Acces_Vocal_Multilingue_CNN.ipynb
```

| Réglage au début du notebook | Effet | Durée (processeur 4 cœurs) |
|---|---|---|
| `REENTRAINER = False` | Charge le modèle et refait les tests et les figures | Environ 1 minute |
| `REENTRAINER = True` | Refait l'entraînement complet | Environ 1 heure |

## Structure du projet

```text
├── Application/
│   ├── app_customtkinter.py     Interface et logique de la porte
│   ├── pretraitement.py         Son vers spectrogramme (partagé avec le notebook)
│   ├── cnn_leger.py             Calcul du CNN avec NumPy
│   ├── micro.py                 Écoute automatique
│   ├── ma_voix.py               Adaptation à votre voix
│   ├── decor.py, reponses.py    Dessin de la scène et sons
│   ├── sons/                    Un dossier par commande
│   └── ressources/              Images et police
├── Dataset/                     Clips audio et metadata.csv
├── Models/                      model.keras, poids_cnn.npz, config.json, labels.json
├── Notebook/                    Entraînement et évaluation, avec explications
├── Results/                     Courbes, matrice de confusion, tableaux
├── docs/                        Images et poster
├── requirements.txt             Notebook et application
└── requirements_application.txt Application seule
```

## Limites

- **Peu de voix en français et en arabe :** 16 et 17 clips humains de test. Ces taux restent approximatifs.
- **L'arabe est le point faible**, avec 13 commandes reconnues sur 17.
- **Accents :** « Close the door » est moins bien reconnue avec un accent étranger. L'écran **Ma voix** aide à corriger cela.
- **Phrases proches :** « Close the drawer » est parfois acceptée par erreur.
- **Bruit fort :** la reconnaissance baisse nettement.

## Problèmes fréquents

| Problème | Solution |
|---|---|
| `No module named 'numpy'` | Installez les bibliothèques avec le Python du dossier `venv` (voir [Installation](#installation)) |
| « Microphone indisponible » | Autorisez le micro pour les applications de bureau, puis lancez `--diagnostic` |
| « La porte est en panne » | Vérifiez que `Models/` contient `poids_cnn.npz`, `config.json` et `labels.json` |
| Commande souvent refusée | Rapprochez-vous du micro et utilisez **Ma voix** |

## Équipe

Projet du module **Deep Learning**, École Normale Supérieure.

- El Harakani Abderrahman
- Ismail Charai
- Yassir Kniksi
- Mohamed Anass Boujdaini
- Ilyas Zefzafi
- Imad Eddine Marrakchi Mribha

Professeur : **Outman El Hichami**

[![Poster du projet](docs/images/poster.png)](docs/poster.pdf)
