# Réseau de neurones hybride classique-quantique

Apprentissage par transfert sur le jeu Hymenoptera (fourmis / abeilles) : un ResNet18 pré-entraîné et gelé extrait les caractéristiques, puis un circuit quantique variationnel de 4 qubits est comparé à une tête classique équivalente.

Module « Quantum Platforms and QPL », ENICarthage. Référence : Mari et al., *Transfer learning in hybrid classical-quantum neural networks* (arXiv:1912.08278).

## Technologies

Python, PyTorch, torchvision, PennyLane (simulateur), NumPy, Matplotlib, Jupyter.

## Structure

Tout le projet est dans `projet_hybride_quantique.ipynb` : extraction des caractéristiques, circuit, entraînement, comparaison, effet de la taille du circuit et du bruit simulé.

## Lancement

Ouvrez le notebook dans Google Colab et exécutez les cellules dans l'ordre. La première installe PennyLane et télécharge les données depuis <https://download.pytorch.org/tutorial/hymenoptera_data.zip>.

En local (adaptez alors la première cellule sous Windows) :

```bash
pip install torch torchvision pennylane matplotlib pandas jupyter
jupyter notebook projet_hybride_quantique.ipynb
```

Le notebook est publié sans sorties enregistrées : les résultats s'obtiennent en l'exécutant.
