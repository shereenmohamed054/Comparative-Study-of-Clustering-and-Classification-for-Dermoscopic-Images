# Skin Lesion Analysis on HAM10000

A comparative study of clustering and classification methods on 10,015
dermoscopic images from 7 diagnostic classes. University project for AID427.

## Pipeline
- **Preprocessing:** resizing, brightness equalization, hair removal, smoothing
- **Features:** LBP, GLCM, lesion shape and colour, VGG16, ResNet50, metadata
- **Dimensionality reduction:** PCA, LDA, SVD, Kernel PCA, SNE, t-SNE, UMAP, MDS, Isomap, LLE
- **Feature selection:** filter, wrapper, embedded, GA, binary PSO
- **Clustering:** Hierarchical, K-means, Fuzzy c-means, SOM, DBSCAN
- **Models:** k-NN, SVM, Logistic Regression, Random Forest, fine-tuned ResNet50,
  MLP, recurrent network, RBF (PSO/GA tuned), LVQ, ANFIS

## Evaluation
Lesion-grouped 80/20 split and 5-fold cross-validation, to prevent images of
the same lesion appearing in both training and validation data.

## Note
This is an academic study, not a medical diagnostic tool.
