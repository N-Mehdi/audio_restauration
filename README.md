# audio_restauration

Restauration audio auto-supervisée (PFE, IETR), basée sur [DeepInverse](https://deepinv.github.io).

Le but de ces notebooks est d'apprendre les notions de DeepInverse, d'abord sur des images, puis sur de l'audio.

## Installation

```bash
pip install -r requirements.txt
jupyter notebook notebooks/
```

## Notebooks

| Notebook | Contenu |
|---|---|
| `01_deepinverse_images` | les notions du papier sur MNIST : modèle y = Ax + ε, Noise2Noise et SURE (§2), noyau de A et MC seul (prop. 1), MOI et lemme 1 (voie 1), EI et prop. 2 (voie 2) ; petit exemple MC + EI et MC + MOI |
| `02_deepinverse_audio` | les dégradations du papier sur des chiffres prononcés (FSDD) : bruit (N2N, SURE, bruit corrélé), perte d'échantillons et de paquets, Gilbert–Elliott, extension de bande A = SH et dilatation, prop. 2, écrêtage |

MNIST et une vingtaine de fichiers du FSDD (~150 Ko) sont téléchargés automatiquement dans `data/`.
