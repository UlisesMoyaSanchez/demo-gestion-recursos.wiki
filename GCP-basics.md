# Gcloud Basics

Google Cloud is a suite (set) of solutions, services and products on the Cloud. The main product is the Google Cloud Platform Console (CGPC) but the most useful is the use GC-SDK a command line interface.
[GCP_slides_v1_2.pdf](uploads/025c0a64abbbfc99719aecf669a7d3ff/GCP_slides_v1_2.pdf)

## 1. Gcloud SDK
To *install*  the gcloud sdk follow the instructions on next link: https://cloud.google.com/sdk/install  

Google Cloud Software Development Kit (GC-SDK)  is primary command-line interface for GC
*  Do “everything” via command line: Interact with your services, APIs, 
*  Go from BIG to small 
``gcloud | (service) | (subservice) | (action) | (action target) | --flags``

### 1.1  Basic Commands

```bash 
$ gcloud init 

```

*   gcloud init - initialize or reinitialize gcloud


## 2.- Create an Virtual Machine (VM) or Instance

To *create a basic instance*  (CPU and low cost), here named as `my-instance` using gcloud-sdk command line you ca use command `create` and  to see and check instance status you can use the command `list`. 
```bash 
$ gcloud compute instances create my-instance --zone us-central1-c
$ gcloud compute instances list
```
To create instance with 4 vCPUs and 5 GB memory (the number of  CPU and Memory have to be “proportional”)
```bash 
$ gcloud compute instances create my-instance --custom-cpu 4 --custom-memory 5
```
To *connect* to your VM using ssh
```bash 
$ gcloud compute ssh my-instance --zone us-central1-c
```
To *stop* your VM (only storage is billed)
```bash 
$  gcloud compute instances stop my-instance --zone us-central1-c
```
To *delete* your VM
```bash 
$  gcloud compute instances delete my-instance --zone us-central1-c
```
### 2.1 Create a VM for DL
To create  a CPU instance with some useful pre-instaled packages such as python, tensorflow, keras among others  use: 
```bash 
#!/bin/bash
export IMAGE_FAMILY="tf-latest-cpu"
export ZONE="us-west1-b"
export INSTANCE_NAME="my-instance"

gcloud compute instances create $INSTANCE_NAME \
  --zone=$ZONE \
  --image-family=$IMAGE_FAMILY \
  --image-project=deeplearning-platform-release
```
### 2.2 Launch a jupyter notebook with the instance
In order to work easy we need to display a `jupyter lab` using the previous machine as follows:
```bash 
$ gcloud compute ssh my-instance --zone=us-west1-b  -- -L 8080:localhost:8080
```
now, open in your local browser this direction http://localhost:8080  and open a python3 notebook.

### VM with accelerators

```bash 
#!/bin/bash

export IMAGE_FAMILY="tf-latest-gpu"
export ZONE="us-west1-b"
export INSTANCE_NAME="my-instance"

gcloud compute instances create $INSTANCE_NAME \
  --zone=$ZONE \
  --image-family=$IMAGE_FAMILY \
  --image-project=deeplearning-platform-release \
  --maintenance-policy=TERMINATE \
  --custom-cpu=8 --custom-memory=16 \
  --boot-disk-size=80GB \
  --accelerator="type=nvidia-tesla-k80,count=1" \
  --metadata="install-nvidia-driver=True"
```

To create a VM with the latest or a specific TensorFlow version enter the following parameter at the command line:

```bash
--image-family
   tf-latest-gpu
   tf-VERSION-CUDA_VERSION (for example, tf-1-13-cu100)
```

To create a VM with one or more attached GPUs enter the following at the following parameter at the command line:

```bash
--accelerator="type=TYPE,count=COUNT"  
    nvidia-tesla-v100 (count=1 or 8)
    nvidia-tesla-p100 (count=1, 2, or 4)
    nvidia-tesla-p4 (count=1, 2, or 4)
    nvidia-tesla-k80 (count=1, 2, 4, or 8)
```

Note: Visit [Creating a TensorFlow Deep Learning VM Instance](https://cloud.google.com/deep-learning-vm/docs/tensorflow_start_instance) for more information.

### Copy Files form your local machine to your VM
In order to copy some local file  to the VM write
```bash 
$ gcloud compute scp [LOCAL_FILE_PATH] [INSTANCE_NAME]:~ --zone [ZONE]

$ gcloud compute scp q.py my-instance:~/  --zone us-west1-b

```


## 3.- Bucket

Location considerations. Use a *regional* location to help optimize latency, availability, and network bandwidth for data consumers grouped in the same region.

In order to manage the bucket use the command  ``gsutil`` in same way as gcloud form big to small
```bash 
$ gsutil | (service) | (subservice) | (action) | (action target) | --flags
```
 Create a Bucket

```bash 
$ gsutil mb -p [PROJECT_NAME] -c [STORAGE_CLASS] -l [BUCKET_LOCATION] gs://[BUCKET_NAME]/
```

Upload data

```bash 
$ gsutil -m cp -r  [LOCAL_FILE_PATH] gs://[BUCKET_NAME]/[OBJECT_NAME]
```


Public Bucket 
To make  public (only READ) a bucket
```bash 
$ gsutil acl ch -r -u AllUsers:R gs://[BUCKET_NAME]/[OBJECT_NAME]
```

Also, you can download the file through wget command but the file(s) must be `public`.

```bash
$ wget http://BUCKET_NAME.storage.googleapis.com/OBJECT_NAME
or
$ wget http://storage.googleapis.com/BUCKET_NAME/OBJECT_NAME
```
