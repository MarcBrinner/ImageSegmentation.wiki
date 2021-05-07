## Normalized Cut
Baseline Paper: [Normalized Cuts and Image Segmentation](https://ieeexplore.ieee.org/document/868688)


This approach seems to be very popular since there are many papers trying to extend, improve and speed up this approach. The main advantage is that the algorithm takes global cues into account, not only local ones. The main disadvantage is probably its speed, since we need to find the eigenvectors of the Laplace matrix of the similarity graph. It would be easy to incorporate depth information in the similarity graph.

### Extensions to this approach:

1. [Multiclass Spectral Clustering](https://ieeexplore.ieee.org/document/1238361): In normalized cuts, we use a continuous relaxation of our discrete optimization objective. We then discretize our continuous solution which might lead to suboptimal results. Here, the authors recognize that we do not have a single continuous solution, but a solution space. They then use this space to find a better solution for our discrete optimization objective.
2. [Learning Segmentation by Random Walks](https://papers.nips.cc/paper/2000/hash/069654d5ce089c13f642d19f09a3d1c0-Abstract.html): Relates our optimization objective to random walks. Displays a way to use a dataset of images to learn the similarity measure, in previous approaches the similarity measure had to be determined by hand.

## Contour Detection and Hierarchical Image Segmentation
Baseline Paper: [Contour Detection and Hierarchical Image Segmentation](https://ieeexplore.ieee.org/document/5557884)


This paper proposes an edge detector based on a set of similarity measures that can be combined using learned weights. The main contribution is the usage of global information in edge detection: Similar to Normalized Cuts, we find similarities that incorporate global information by determining eigenvectors of our similarity matrix. But: Instead of using them to directly segment the image (which often splits up regions with smooth color/brightness transitions) we use Gaussian derivatives on the proposed segmentation information from the eigenvector to get an additional, globalized, similarity measure that can help to find edges.
The paper proposes a method based on the watershed transform to use the edges found to create a segmented image.
It would be easy to incorporate depth information in this approach.


## Efficient Graph-Based Image Segmentation
Baseline Paper: [Efficient Graph-Based Image Segmentation](https://link.springer.com/article/10.1023/B:VISI.0000022288.19776.77)


This paper seems to be rather unique since I did not find a huge amount of papers describing similar methods. But the paper is referenced a lot by other papers, so the method seems to be at least somewhat useful. I doubt that it will give the best results though, the focus seems to be more on efficiency. It would be rather easy to incorporate depth information in this approach.