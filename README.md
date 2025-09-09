# Address Data Normalization with NLP

## Project Overview
This project focuses on developing a **natural language processing (NLP) tool** to extract structured location information (city, district, and neighborhood) from raw address data. The solution leverages transformer-based language models to enhance accuracy in entity recognition and address normalization.

## Key Features
- **Entity Extraction:** Used the `dbmdz/bert-base-turkish-cased` model to identify and extract city, district, and neighborhood entities.  
- **Automatic Labeling & Mapping:** Implemented automatic labeling of extracted entities and mapped them to structured formats for dataset normalization.  
- **Data Preprocessing:** Prepared raw address datasets for training and inference.  
- **Hackathon Contribution:** Contributed to model integration and automation of entity labeling under time-constrained hackathon conditions.  

## Tools & Technologies
- **Programming Language:** Python  
- **Libraries & Frameworks:** Hugging Face Transformers, SpaCy, Pandas, NumPy  

## Usage
1. Preprocess raw address data into text format.  
2. Run the BERT-based NLP model to extract city, district, and neighborhood information.  
3. Automatically label and map entities into normalized dataset format.  
4. Use the structured dataset for downstream applications such as geospatial analysis or logistics optimization.  

## Expected Impact
This system provides a scalable and automated solution for **address data structuring and normalization**, which can significantly improve data quality for:  
- **E-commerce platforms** (accurate shipping addresses)  
- **Logistics companies** (route optimization)  
- **Urban planning and analytics** (hackathon datasets)  
