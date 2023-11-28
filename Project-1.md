# **Project 1: Studying tumor evolutionary trajectories**

## **Background**
Normal cells transform into cancerous cells by acquiring biological capabilities summarized into 10 **hallmarks of cancer** ([Hanahan and Weinberg 2000](https://www.cell.com/fulltext/S0092-8674(00)81683-9?fbclid=IwAR0F_uCcj4O8k6YFd1jNj7K5HXbc3_8sB42NgSE-PcD8Ekg94mOcWpmJWcM)). Hallmarks of cancer are usually acquired through somatic genomic alterations in cancer genes (also known as "drivers" or "driver genes" as they initiate or "drive" cancer genesis), whereby a DNA alteration (SNV, indel, structural variant) appears in the tumor due to intrinsic errors in DNA copy during mitosis or due to extrinsic factors such as environmental exposures (smoking, UV light, etc). Although the influence of cancer genes on each hallmark of cancer is well documented, and although recent large-scale genomic studies have revealed the temporal acquisition of somatic alterations in such cancer genes, whether there is a necessary sequence of acquisition of cancer hallmarks is unknown.

<p align="center">
<img src="https://www.cell.com/cms/attachment/41dcc706-dfff-4e15-8b5c-f071f908d8ea/gr4.jpg" width="500"> <img src="https://cosmic-blog.sanger.ac.uk/media/images/PTEN.width-1000.png" width="500">
</p>

One way to study the temporal acquisition of hallmarks is to separate them in "clonal" or "subclonal" stages. Clonal evolution is a process that drives tumor heterogeneity, and can help pinpoint certain events in time. In summary, normal cells can acquire "clonal" mutations which gives them a selective advantage and initiate a tumor. As they multiply, some of these clonal cells can acquire other mutations, known as "subclonal" mutations, which adds a new cell population in the tumor as the subclones multiply. See https://missionbio.com/resources/learning-center/clonal-evolution-in-cancer/ for more explanations and visual examples.

## **Data**
- [stage_data](https://github.com/IARCbioinfo/medical_genomics_course/blob/f68ef39b2a2e9a5f359bdfe0fd976a393cbc6f1d/Project1/stage_data.tsv) : PCAWG data giving clonal or subclonal status/stage to driver genes
- [hm_data](https://github.com/IARCbioinfo/medical_genomics_course/blob/3333010edd6926a1b6b818bc348405ebbb0c268c/Project1/hm_data.tsv) : COSMIC+IntOGen data giving all the currently known drivers with the corresponding hallmarks affected when the drivers are mutated

## **Requirements**
Scripting in R, data exploration, statistics

## **Steps**
1. Download the data (see with supervisor)
2. Combine the 2 datasets to have 1 dataframe with at least, for each driver, the corresponding : site, cohort, clonal/subclonal status and affected hallmarks (careful with duplicates)
3. Become familiar with the data : plots, tables… for example : most/least common site/cohort/stage/hallmark ? Understand the data from a biological point of view as well
4. Per site : Show the number of genes affecting each hallmark in both stages, and comment on the results
5. Statistically : are any hallmarks significantly more or less often affected in one of the 2 stages in particular ?
6. Discuss limitations/biases in the study

## **Expected difficulties**
- Conceptual understanding of the subject (reading the hallmarks papers is essential)
- Learning to make nicer plots in R  

## Resources
- [Hallmarks of cancer paper](https://www.cell.com/fulltext/S0092-8674(11)00127-9)
- [Cancer evolution paper from the PCAWG consortium](https://www.nature.com/articles/s41586-019-1907-7)
- [The Catalog of somatic mutations in cancer (COSMIC)](https://cancer.sanger.ac.uk/cosmic/census-page/MET) 
- [IntOGen database with all the known drivers](https://www.intogen.org/search)