# **Project 4: Predict molecular alterations from medical image data**

## **Background**
The goal of the project is to predict clinically relevant molecular alterations from histopathological whole-slide images (WSI) in malignant pleural mesothelioma (MPM).

The [MESOMICS paper](https://www.nature.com/articles/s41588-023-01321-1) published by our team has described several molecular features, which together with previously know morphological features pave the way toward a morph-molecular classification of MPM. Being able to identify these features from WSI would accelerate the translation of these findings into the clinical practice. 

In our study, we have validated our findings using two additional cohorts: the ["Bueno" cohort](https://www.nature.com/articles/ng.3520) and the [TCGA cohort](https://aacrjournals.org/cancerdiscovery/article/8/12/1548/191708/Integrative-Molecular-Characterization-of). 

## **Data**
- The integration of the molecular data from the three sources is described in detail in our [data note](https://academic.oup.com/gigascience/article/doi/10.1093/gigascience/giac128/7007909), and the corresponding [GitHub page](https://github.com/IARCbioinfo/MESOMICS_data). In particular, the harmonised [supplementary table S2](https://oup.silverchair-cdn.com/oup/backfile/Content_public/Journal/gigascience/12/10.1093_gigascience_giac128/3/giac128_supplemental_files.zip?Expires=1734862264&Signature=R3n68BnqR7N1ewLCnxi~kR6J9m74ZtuRtDyohSJXJSEcc9DszyZ2ozYTPYVRXWEOOvE2wb86hBEvpEIqVovufKl43uZl8F6gZUITHMxxRc2OnzcdF1z~9UKKptv-~6V~abu7Y1lxtETMNcrEpg-BgLIRAiCRR-9kiOx2klp~kIAPdaJfJ76XBUD4mtH8mQTJxbZ1L9eZt7H6t44DA4FbHsbAD9Stuv5W-f0~nUbtryjjf05MggRPO8UvP8hk6IFw3lb91LYUSIx5IbZJ5BJ9rlxwTaHghUg-tNNFp5zwJn3GlwnAT7w95ZPRokHKa~TIoJY6L3T37NC74Sy9k5a~7w__&Key-Pair-Id=APKAIE5G5CRDK6RD3PGA) containing  clinical, epidemiologic, morphologic, and molecular data will be very useful. 
- Diagnostic whole-slide images (H&E) files are only available for TCGA cases in the [TCGA data portal](https://portal.gdc.cancer.gov) in [`svs` (Aperio) format](https://openslide.org/formats/aperio/).

## **Requirements**
- Python/bash scripting.
- Understanding of histopathology deep-learning concepts covered in the lecture.
- Access to a GPU (optional but could be interesting).

## **Steps**
1. Get familiar with the problem (read papers).
2. Identify the labels to predict (eg loss of BAP1, acinar morphology).
3. Download and extract the data needed.
4. Embed WSI or download the already embedded vectors using a pathology foundation model.
5. Train a model to predict the labels from 2.
6. Evaluate the performance of the algorithm.

## **Expected difficulties**
- Setting up all dependencies and references for running the software.
- Coding.
- Limited sample size in the TCGA cohort, cross-validation will be needed (eg leave-one-out, k-fold).
- WSI encoding could require CPU or GPU time.

## Resources
- For step 4, you will need to choose a pathology foundation model. Fine tuning a model for each task could be difficult and time consuming. A simple version is to get WSI embedding and use them for prediction in 5. We suggest you to have a quick look at [Giga-SSL paper](https://openaccess.thecvf.com/content/CVPR2023W/CVMI/papers/Lazard_Giga-SSL_Self-Supervised_Learning_for_Gigapixel_Images_CVPRW_2023_paper.pdf) and associated [GitHub repository](https://github.com/trislaz/gigassl?tab=readme-ov-file#compute-the-giga-ssl-representations). Luckily the entire TCGA cohort has been already encoded as described [in this paper](https://www.biorxiv.org/content/10.1101/2023.12.04.569894v1.full) and can be dowloaded [here](https://data.mendeley.com/datasets/d573xfd9fg/3). Encoding additional images using the same approach is also quite simple and described in the associated [GitHub repository](https://github.com/trislaz/Democratizing_WSI).