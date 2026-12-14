# Segmentation des artères coronaires et détection de sténoses (Deep Learning)

Projet de fin d'études : détection automatique d'anomalies des artères coronaires sur images d'angiographie à rayons X, avec PyTorch.

<!-- Ajoutez ici une image : ![Résultat](assets/resultat.png) (image | masque réel | prédiction) -->

## Objectifs
1. **Segmenter les artères coronaires** (masque pixel par pixel).
2. **Détecter et segmenter les sténoses** (rétrécissements des artères).

## Dataset
[ARCADE](https://zenodo.org/records/8386059) (angiographies coronaires annotées) :
- Segmentation des artères : 1000 images d'entraînement, 200 de validation, 300 de test.
- Annotations converties de polygones JSON vers des masques binaires.

Le dataset n'est pas inclus dans ce dépôt : téléchargez-le depuis le lien ci-dessus.

## Méthodes
**Segmentation des artères**
- U-Net de base (BCE + Dice, 30 epochs, batch 4, lr 1e-4)
- U-Net + augmentation de données, scheduler cosinus et AMP
- **ResNet34-UNet** avec encodeur pré-entraîné (modèle retenu)

**Détection des sténoses**
- YOLOv8s-seg (résolutions 512 / 640 / 768), fusion de 4 modèles
- U-Net ResNet34 de segmentation directe des sténoses

## Résultats (jeu de test, 300 images, évalué une seule fois)

**Segmentation des artères**

| Modèle | Dice moyen par image |
|---|---|
| U-Net de base | 0,737 |
| U-Net + augmentation | 0,752 |
| **ResNet34-UNet** | **0,785** (médiane 0,817) |

ResNet34-UNet : Dice global 0,797, IoU 0,663, précision 0,851, sensibilité 0,750.

**Détection des sténoses (tâche difficile)**

| Approche | Dice moyen par image | F1 par instance |
|---|---|---|
| Fusion de 4 YOLOv8s-seg | 0,559 | 0,408 |
| U-Net ResNet34 (segmentation directe) | 0,601 | 0,384 |

## Interface
Interface de démonstration (Gradio) : chargement d'une angiographie, segmentation des artères (ResNet34-UNet) et détection des sténoses (U-Net, fusion de 4 YOLOv8-seg, ou accord des deux), avec seuils réglables.

![Interface de démonstration](Screenshot%202026-12-14%20225847.png)

*Outil d'aide à la lecture (projet académique), pas un diagnostic.*
## Utilisation
1. Ouvrez le notebook dans Google Colab (bouton ou fichier `.ipynb` de ce dépôt).
2. Téléchargez ARCADE et placez-le dans votre Google Drive.
3. Exécutez les cellules dans l'ordre.

## Pistes d'amélioration
- Mieux gérer le déséquilibre des classes pour les sténoses
- Tester d'autres architectures (transformers, nnU-Net)
- Analyser les 62 images de test sous Dice 0,70

## Technologies
Python, PyTorch, segmentation_models_pytorch, Ultralytics YOLOv8, Google Colab
