# CS231n
## Lesson 1: Image classification
### Nearest Neighbor Classifer and K-NN
NN: use the label of the nearest image 
KNN: find the top k closest images, and have them vote on the label of the test image
![alt text](image-1.png)
#### The choice of distance
**L1 Distance ( Manhattan Distance )**
$d_1(I_1, I_2) = \sum\limits_{p}|I_1^p-I_2^p|$
**L2 Distance ( Eucilid Distance)**
$d_2(I_1, I_2) = \sqrt{\sum\limits_{p}(I_1^p-I_2^p)^2}$
The L2 distance is more unforgiving than the L1 Distance when it comes to diffs between vecs. L2 is highly sensitive to large errors. And L1 distance has linear penalty, treats all deviations equally. Best for clean data; corresponds to MSE loss in ML.
**Optimization behaivor**
Minimizing L2 naturally spreads errors (many medium disagreements) rather than concentrating them(like big errors onyl in few dimensions), leading to smoother, more uniform results.
L1 often induces sparsity (drives some differences exactly to zero);Correspond to MAE.
Preferred for noisy data, edge preservation, or feature selection.
#### Hyperparameter tuning 
**Validation Set**
We can split our data in 3: training set, validation set, test set.
This validation set is essentially used as a fake test set to tune the hyper-parameters.
Evaluate on the test set only a single time, at the very end.
**Cross-Validation**
![alt text](image.png)
