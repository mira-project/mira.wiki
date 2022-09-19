In this guide, we assume that Google Cloud Storage is the storage platform of your choice. Follow the following steps to send data to a GCS bucket.

## Step 1: Create a GCS Account for your Project
## Step 2: Create a project under your account
## Step 3: Create a storage bucket
## Step 4: Create a BigQuery Dataset that will house your tables

The creation of the bucket, dataset and BigQuery schema can be automated using [this](https://github.com/m-lab/murakami/blob/main/docs/GCLOUD-DEMO.md) guide

To run the scripts found in [Murakami's](https://github.com/m-lab/murakami) `utilities/` folder, do the following:
* To Create the BigQuery dataset type following command in the CLI (Assuming you have already set up gsutil on your client machine):

        cd utilities/
        ./setup_bq.sh <project-name> <bucket-name> <dataset-name>

* To load data from thr bucket into BigQuery tables, run the following

       ./bq_load_murakami.sh <project-name> <bucket-name> <dataset-name>

* To provision new Murakami devices in your Balena Cloud fleet, run the following command:
      
       ./setup_balena_device.sh <project-name> <bucket-name> <dataset-name>

**Note:** It requires the balena-cli to be installed and authorized. Run each time a new device needs to be added to a fleet.

        