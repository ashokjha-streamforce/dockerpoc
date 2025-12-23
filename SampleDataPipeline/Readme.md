# Data
Data is the asset that drives our work as data professionals. Without proper data, we cannot perform our tasks, and our business will fail to gain a competitive advantage. Thus, securing suitable data is crucial for any data professional, and data pipelines are the systems designed for this purpose.

## Data Pipline
A data pipeline is a series of data processing steps that involve collecting, transforming, and storing data from various sources to make it available for analysis and reporting. Data pipelines can be simple or complex, depending on the volume and variety of data being processed.

## Building the Data Pipeline
- Extract data from various sources. 
- Transform data into a valid format. 
- Load data into an accessible storage location. 

## Step-1: Preparation
Overall, the simple data pipeline will have the following skeleton:

    SampleDataPipeline/
      - app/
        - pipeline.py
      - data/
          - raw/
              - Medicaldataset.csv
          - pocessed/
              - CleanedMedicaldataset.csv 
      - Dockerfile
      - requirements.txt
      - docker-compose.yml

## Executing the Pipeline
 From the project root folder and execute below command in command prompt to build the Docker image and execute the pipeline.

 
   `docker compose up --build`