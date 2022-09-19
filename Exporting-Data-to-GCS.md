In this guide, we assume that Google Cloud Storage is the storage platform of your choice. Follow the following steps to send data to a GCS bucket.

1. [Create](https://cloudone.trendmicro.com/docs/workload-security/gcp-account-create/) a GCS Account and a project to be used in your measurement Project
3. [Create](https://cloud.google.com/storage/docs/creating-buckets#prereq-cli) a storage bucket
4. Create a BigQuery Dataset that will house your tables
* The creation of the bucket, dataset and BigQuery schema can be automated using [this](https://github.com/m-lab/murakami/blob/main/docs/GCLOUD-DEMO.md) guide

To run the scripts found in [Murakami's](https://github.com/m-lab/murakami) `utilities/` folder, do the following:
* To Create the BigQuery dataset type following command in the CLI (Assuming you have already set up gsutil on your client machine):

        cd utilities/
        ./setup_bq.sh <project-name> <bucket-name> <dataset-name>

* To load data from thr bucket into BigQuery tables, run the following

       ./bq_load_murakami.sh <project-name> <bucket-name> <dataset-name>

* To provision new Murakami devices in your Balena Cloud fleet, run the following command:
      
       ./setup_balena_device.sh <project-name> <bucket-name> <dataset-name>

**Note:** It requires the balena-cli to be installed and authorized. Run each time a new device needs to be added to a fleet.

        