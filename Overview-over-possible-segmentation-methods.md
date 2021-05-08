## Normalized Cut
Baseline Paper: [Normalized Cuts and Image Segmentation](https://ieeexplore.ieee.org/document/868688)


This approach seems to be very popular since there are many papers trying to extend, improve and speed up this approach. The main advantage is that the algorithm takes global cues into account, not only local ones. The main disadvantage is probably its speed, since we need to find the eigenvectors of the Laplace matrix of the similarity graph. It would be easy to incorporate depth information in the similarity graph.

### Extensions to this approach:

1. [Multiclass Spectral Clustering](https://ieeexplore.ieee.org/document/1238361): In normalized cuts, we use a continuous relaxation of our discrete optimization objective. We then discretize our continuous solution which might lead to suboptimal results. Here, the authors recognize that we do not have a single continuous solution, but a solution space. They then use this space to find a better solution for our discrete optimization objective.
2. [Learning Segmentation by Random Walks](https://papers.nips.cc/paper/2000/hash/069654d5ce089c13f642d19f09a3d1c0-Abstract.html): Relates our optimization objective to random walks. Displays a way to use a dataset of images to learn the similarity measure, in previous approaches the similarity measure had to be determined by hand.
3. [Multiscale Combinatorial Grouping for Image Segmentation and Object Proposal Generation](https://arxiv.org/abs/1503.00848): This paper presents a method that uses downsampling of the similarity matrix to speed up the eigenvector computations while maintaining fairly good results.

## Contour Detection and Hierarchical Image Segmentation
Baseline Paper: [Contour Detection and Hierarchical Image Segmentation](https://ieeexplore.ieee.org/document/5557884)


This paper is basically an extension to Normalized Cuts, but the approach is different enough to be considered its own class. It proposes an edge detector based on a set of similarity measures that can be combined using learned weights. The main contribution is the usage of global information in edge detection: Similar to Normalized Cuts, we find similarities that incorporate global information by determining eigenvectors of our similarity matrix. But: Instead of using them to directly segment the image (which often splits up regions with smooth color/brightness transitions) we use Gaussian derivatives on the proposed segmentation information from the eigenvector to get an additional, globalized, similarity measure that can help to find edges.
The paper proposes a method based on the watershed transform to use the edges found to create a segmented image.
It would be easy to incorporate depth information in this approach.

### Extensions to this approach:

1. [Multiscale Combinatorial Grouping for Image Segmentation and Object Proposal Generation](https://arxiv.org/abs/1503.00848): This paper proposes to process the image at multiple scales and to combine the multiscale information to get better results.

## Efficient Graph-Based Image Segmentation
Baseline Paper: [Efficient Graph-Based Image Segmentation](https://link.springer.com/article/10.1023/B:VISI.0000022288.19776.77)


This paper seems to be rather unique since I did not find a huge amount of papers describing similar methods. But the paper is referenced a lot by other papers, so the method seems to be at least somewhat useful. I doubt that it will give the best results though, the focus seems to be more on efficiency. It would be rather easy to incorporate depth information in this approach.

## Conditional Random Fields
Base approach: Define a CRF with potentials describing the probability that two pixels have the same label. The most likely solution to the CRF is then the segmentation. The standard approach only defines pairwise potentials in a 4-connected way, for example in [TextonBoost for Image Understanding:
Multi-Class Object Recognition and Segmentation by Jointly Modeling Texture, Layout, and Context](https://link.springer.com/article/10.1007/s11263-007-0109-1). This specific paper uses textons, which are prototype vectors found by clustering pixel feature vectors based on gaussian filters. The textons, in combination with other features, can be used to define unary potentials that represent class probabilities for each pixel. So this approach is used for semantic segmentation and requires a training set and a limited number of semantic classes.

### Extensions to this approach:

1. [Robust Higher Order Potentials for Enforcing Label Consistency](https://www.researchgate.net/publication/226923261_Robust_Higher_Order_Potentials_for_Enforcing_Label_Consistency): Allows for higher order potentials, which are based on superpixels. We first find superpixels, and then define potentials over all pixels in each superpixel that, in a soft manner, enforces pixels in each superpixels to have the same label.

## Mean Shift Algorithm
Base approach: [Mean Shift: A Robust Approach Toward Feature Space Analysis](https://ieeexplore.ieee.org/document/1000236)

This algorithm can be used for segmentation as well, even though it seems to be not the best performing one. Contrary to the usage in the original paper, it seems to be mainly used to create superpixels, like in [Superpixels: An Evaluation of the State-of-the-Art](https://arxiv.org/abs/1612.01601). Mean Shift works by assigning each pixel to a density mode in a feature space. The number of clusters is determined by the number of modes in this feature space for the specific image. The fact that the paper is mainly used to create superpixels indicates that there are probably more modes than usually wanted for a normal segmentation, thus this approach might not be the best choice.

## Neural Networks
In this section I will just list papers that use neural network structures that are well suited for segmentation. Some of them rely on a given set of semantic classes, since the prediction is usually a feature map giving class probabilities to each position.

1. [Mask R-CNN](https://arxiv.org/abs/1703.06870): Does not need semantic labels. Proposes object positions in the same way as [R-CNN](https://arxiv.org/abs/1311.2524) and instead of just classifying the object, it outputs a segmentation mask as well. The mask is created by applying a fully convolutional network to the proposed region. To avoid competition between object classes, this approach outputs one mask per semantic class. It is possible to output a single mask independent of the semantic class though, but this will probably decrease the performance. Classification is done in parallel to the mask prediction, so to predict the final mask we just take the mask corresponding to the most likely class.
2. [Instance-aware Semantic Segmentation via Multi-task Network Cascades.](https://arxiv.org/abs/1512.04412): This paper is very similar to the Mask R-CNN approach, but instead of predicting a segmentation mask for each possible class, we just predict one segmentation mask. We then use the masked image (so that the network only sees the object) to predict the object class. So here we do not need semantic classes for training if we just omit the last step.
3. [Fully Convolutional Networks for Semantic Segmentation](https://arxiv.org/abs/1411.4038): Uses fully convolutional neural networks for semantic segmentation. Needs semantic classes.
4. [Deep Lab](https://arxiv.org/abs/1412.7062): Basically an extension of the previous approach, but it uses dilated convolutions to increase the resolution of the output feature map. Additionally, it uses a CRF to refine the segmentation and make it better applicable to the higher resolution image.
5. [Instance-sensitive Fully Convolutional Networks](https://arxiv.org/abs/1603.08678): This paper proposes a method to do instance segmentation with a fully convolutional neural network. The main advantage is, that we do not need semantic classes for training, but only instance-aware segmentation masks.
6. [Simultaneous Detection and Segmentation](https://arxiv.org/abs/1407.1808): This paper proposes a neural network model that can be used to judge the quality of region proposal methods like [Selective Search](https://www.researchgate.net/publication/262270555_Selective_Search_for_Object_Recognition) which usually produce many region proposals (>2000) and thus probably include the best region proposals, so we just need to select the correct ones. This approach could be easily extended to include depth information, since we could just use the depth information to get better region proposals. This approach is improved by [Convolutional Feature Masking for Joint Object and Stuff Segmentation](https://arxiv.org/abs/1412.1283), since the original paper used an inefficient approach based on [R-CNN](https://arxiv.org/abs/1311.2524) and not the more efficient approach based on [Fast R-CNN](https://arxiv.org/abs/1504.08083) or [Faster R-CNN](https://arxiv.org/abs/1506.01497).
7. [Feature Pyramid Networks for Object Detection](https://arxiv.org/abs/1612.03144): This approach incorporates features from all layers of the CNN to classify/segment an image. This is extremely useful since the upper layers usually have a very low resolution which makes pixelwise predictions very fuzzy. Many other papers for segmentation and object detection use similar approaches, so this seems to be the way to go for accurate pixelwise predictions.
8. [Learning to Segment Object Candidates](https://arxiv.org/abs/1506.06204): Uses a convolutional network to extract a feature map from the image. We then use a sliding window approach on the feature map, to determine for each position whether there is an object in the current box or not, and simultaneously we predict a mask for the detected object. The sliding window approach can be implemented in a convolutional manner to parallelize it. We have fixed box-sizes though, so we need to do this for multiple scales. This approach can do instance segmentation independent from semantic classes. This paper is improved on by [Learning to Refine Object Segments](https://arxiv.org/abs/1603.08695), which uses a structure similar to the [Feature Pyramid Networks](https://arxiv.org/abs/1612.03144) to get sharper segmentation masks.