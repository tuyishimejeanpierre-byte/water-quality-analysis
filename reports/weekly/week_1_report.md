# Weekly Research Progress Report

**Project:** Lake Victoria Water Quality Research and Data Analysis  
**Reporting period:** 7–11 December 2026  
**Prepared by:** Tuyishime Jean-Pierre  
**Submitted to:** Dr. Denish Azamuke

## 1. Introduction

This week, I worked on building the foundation for my research on water quality in Lake Victoria. I did not begin with the large real dataset immediately. I first used a small sample dataset to practise basic data analysis and understand some water-quality measurements. Then I reviewed two research papers to learn about pollution monitoring in Lake Victoria and sensor-based data collection. After these steps, I moved to a real dataset from Winam Gulf and began an exploratory analysis.

## 2. Stage One: Initial practice with a small sample dataset

I started by working with a small dataset containing five samples and measurements for temperature, pH, dissolved oxygen and turbidity. This was to familiarize with different analysis snippets performed on the datasets. 

My practice forcused on the following ;
- Loading and inspecting data with Python.
- Calculating descriptive statistics such as the mean and standard deviation.
- Comparing the variation of different parameters.
- Examining a relationship between temperature and dissolved oxygen.
- Identifying and handling a missing value.

I made different observations and this introduced me on how to tailor differnt conclusions basing on observations made. ie, I observed from this exercise that turbidity had the largest standard deviation among the variables examined. I also calculated a very strong negative correlation between temperature and dissolved oxygen in the five samples.

However, since  the sample was too small and was only intended for practice. The correlation did not establish a causal relationship.

The exercise also helped me think more carefully about water-quality interpretation. For example, high turbidity indicates reduced water clarity, but it does not by itself identify the material causing the turbidity or prove that the water is polluted. Similarly, electrical conductivity indicates the presence of dissolved ions but does not identify which substances are responsible.

## 3. Stage Two: Literature review

After the initial data exercises, I reviewed two research papers. I used them to understand both the water-quality issues that have been studied in Lake Victoria and the possible technologies for monitoring those parameters.

### 3.1 Oyege et al. (2024)

**Paper:** *Temporal trends of water quality parameters, heavy metals, microplastics, and emerging organic pollutants in Lake Victoria and its basin: Knowns, knowledge gaps, and future directions.*

This paper reviews research on water quality in Lake Victoria and its basin. It discusses a wide range of parameters and pollutants, including pH, turbidity, dissolved oxygen, nutrients, chemical oxygen demand, heavy metals, microplastics and emerging organic pollutants.

The main lesson I took from this paper is that water-quality monitoring should not depend on only a few general indicators. Parameters such as pH, turbidity and dissolved oxygen are useful, but they do not identify all pollutants. 

### 3.2 Faustine et al. (2014)

**Paper:** *Wireless Sensor Networks for Water Quality Monitoring and Control within Lake Victoria Basin: Prototype Development.*
 
 This was majorly based on the archtecture of the sensors and the selection of wireless sensors. the fact that i have not interacted yet with circuit boad design this was challenging but i just based on the theory part and hope to lay hands on it in the future to gain that practical experience. But i was able to lay foundation on understanding the differnt types of sensors and how design is based on purpose.

 This paper helped me understand how water-quality measurements could be collected and transmitted using an embedded system and an IoT-style architecture. It gave me a starting point for thinking about sensor nodes, communication, power supply and remote monitoring.

# 4. Stage Three: Analysis of a real dataset

After the practice exercises and literature review, I moved to a real dataset: the **Winam Gulf Metagenomic Time Series**, available through the Biological and Chemical Oceanography Data Management Office (BCO-DMO).

- Dataset page: https://www.bco-dmo.org/dataset/931936/description
- DOI: https://doi.org/10.26008/1912/bco-dmo.931936.1

The dataset contains environmental measurements associated with metagenomic samples. It includes records from different water bodies, so I selected the records explicitly labelled `Lake Victoria` for my current analysis.

The selected Lake Victoria subset contains **40 records** and **28 site-date combinations**. The sampling dates fall into two short periods: 24–25 June 2022 and 29 May–3 June 2023. This means the dataset is useful for exploratory analysis, but it is not a year-round monitoring record and does not represent all of Lake Victoria.

## NB: The tools used are included in the requirements.txt   Most snippets were generated by an LLM chartGPT but i took time to practice and understand what i was generating and in the due process am improving on my coding skills through the interactions of these different libraries.