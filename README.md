

\# Fine-Grained Car Model Recognition and Visual Similarity Retrieval



\## Racha's contribution: Dataset Preparation and HOG Feature Extraction



\### Dataset

\- Dataset: Stanford Cars

\- Number of classes: 196

\- Training images: 8,144

\- Official test images: 8,041



\### Work completed

\- Dataset inspection and validation

\- Image preprocessing using bounding boxes

\- Image resizing and grayscale conversion

\- HOG feature extraction

\- Stratified train, validation and internal test splits



\### Project structure

\- `data/`: CSV split files and class names

\- `features/`: extracted HOG feature arrays

\- `notebooks/`: preprocessing and HOG extraction notebook

\- `results/`: figures generated during dataset analysis



\### HOG configuration

\- Image size: 128 x 128

\- Orientations: 9

\- Pixels per cell: 8 x 8

\- Cells per block: 2 x 2

\- Block normalization: L2-Hys

\- Feature vector size: 8100



\### Feature files

\- `train\_hog.npz`

\- `validation\_hog.npz`

\- `test\_hog.npz`



\### Important note about evaluation

The internal test split is created from the labeled official training set.

The official Stanford Cars test annotations do not provide public labels in this dataset version.



\### Reproducibility

Install the dependencies listed in `requirements.txt`, download the Stanford Cars dataset from Kaggle, and run the notebook.



The image paths in the CSV files may need to be adapted to the local dataset location.



