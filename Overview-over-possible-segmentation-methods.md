## Normalized Cut
Baseline Paper: [Normalized Cuts and Image Segmentation](https://ieeexplore.ieee.org/document/868688)


This approach seems to be very popular since there are many papers trying to extend, improve and speed up this approach. The main advantage is that the algorithm takes global cues into account, not only local ones. The main disadvantage is probably its speed, since we need to find the eigenvectors of the Laplace matrix of the similarity graph. It would be easy to incorporate depth information in the similarity graph.

## Efficient Graph-Based Image Segmentation
Baseline Paper: [Efficient Graph-Based Image Segmentation](https://link.springer.com/article/10.1023/B:VISI.0000022288.19776.77)


This paper seems to be rather unique since I did not find a huge amount of papers describing similar methods. But the paper is referenced a lot by other papers, so the method seems to be at least somewhat useful. I doubt that it will give the best results though, the focus seems to be more on efficiency. It would be rather easy to incorporate depth information in this approach.