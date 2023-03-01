## First Challenge
The first (internal) challenge was conducted using datasets from 2020 (train) and 2021 (test). 
During this first challenge, we spent a lot of time understanding different methodologies for performing multi-omic analysis. One of these efforts resulted in the [cmi-pb-multiomics](https://github.com/CMI-PB/cmi-pb-multiomics) repository. In this repository, @Joaquin performed harmonization of the 2020/2021 data.

Right after this first challenge, we established a standardization pipeline for our datasets which we visualized within the following Whimsical diagram: [CMI-PB data standardization Pipeline](https://whimsical.com/cmipb-codebase-pipeline-GzwfKYwE4gdVXmbwN4atAc)
![image](https://user-images.githubusercontent.com/6971734/203187931-491acdcc-a4a7-423b-a1e4-0ffad9f60b93.png)

Filtering 2020 CMIPB samples prior to imputation
Joaquin and Anna discussed the filtering of 2020 CMI-PB samples prior to imputation. This was only really required for 2020 but will not be required for 2021 and Anna provided some important details here: https://docs.google.com/document/d/1-iVI8hr9O0O3SmqSFZMp4JwKrIs3Fk3Ki10CF_1YYaY/edit?usp=sharing 

## Second Challenge
The second (invited participants) challenge will be conducted using datasets from 2020 and 2021 (train) versus 2022 (test). 
This second challenge will begin in early January 2023. 

As part of the preprocessing Anna, Joaquin and Pramod looked into batch correction using BatchQC, for which we have the following resources:
1) Presentation **CMI-Monthly - 9/9/22** - [Link](https://docs.google.com/presentation/d/1hY1oGT-gvr26b8tmTWqMnZHGjdkt7KMhJcJRiLigQmI/edit?usp=sharing)
2) GitHub Repo - **2020_2021_data_merge** - [Link](https://github.com/CMI-PB/2020_2021_data_merge)
3) GitHub Repo - **2020_2021_data_merge_models** - [Link](https://github.com/CMI-PB/2020_2021_data_merge_models)
4) Whimsical Wire Diagram - **CMI-PB Batch Correction** - [Link](https://whimsical.com/batch-effect-adjustment-MtKsGX1hu3PMQHeBLbcjrY)

We further summarized all of this within the Whimiscal wire diagram pasted below: 
![image](https://user-images.githubusercontent.com/14253227/203187707-77e1454e-dbbb-436b-b8da-478be2056dcc.png)

