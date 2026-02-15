# Lab 5

## Aim
The aim of this lab was to perform KMeans clustering on color based features(hue and saturation) and classify a template image in which cluster it belongs to along with the visualizations.

## Methodology
Here the steps I followed to acheieve those results:
1. Peform the face detection: read the image and use the `detectMultiScale()` to extract face data from the image.
2. Feature Extraction: Extracted the features i.e. Hue and saturation from the image to use it in Kmeans Clustering.
3. KMeans Clustering: Kmeans clustering was peformed on Hue and saturation with k=2 and also found the centroids of each clusters.
4. Visualization: Visualized all the faces extracted from the `Plaksha_Faculty.jpg` and `Dr_Shashi_Tharoor.jpg`. Secondly, visualized all the Kmeans clusters.
5. Template Image Classification: Predicted template image belongs to which cluster and plotted in the corresponding cluster.

## Key Findings
- Clustering depends upon value of k
- Hue and Saturation values can serve as meaningful color based features.
- KMeans successfully grouped faces based on color similarity.
- The template image could be classified by comparing its feature vector to cluster centroids.
- Visualizations:
    ![](images/faculty_labeled.png)
    ![](images/Dr_Shashi_labeled.png)

Before Template Image Classification:
    ![](images/feature_cluster.png)
    ![](images/kmean_cluster.png)

After Template Image Classification:
    ![](images/feature_cluster1.png)
    ![](images/kmeans_cluster1.png)

## Conclusion
In this lab, I learned to use unsupervised learning to perform face detection and clustering based on color features. Also, HSV color space is useful for capturing color characteristics compared to raw RGB. Overall, it showed how distance-based methods can effectively classify images using geometric relationships between features.