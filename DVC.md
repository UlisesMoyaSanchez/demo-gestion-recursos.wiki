
## Introduction
DVC is a tool for data science that takes advantage of existing software engineering toolset. It helps machine learning teams manage large datasets, make projects reproducible, and collaborate better.

DVC can be installed on Visual Studio Code, any system terminal, and used as a Python library.

## Warnings 

* Different Python or DVC versions could present conflicts (if you *push* with a certain DVC/python version you have to *pull* with the same version)
* We recommend adding the DVC doctor output in an md file to track 
* If you want to track several files, consider using a zip or tar file to make the pull/push faster


## Install
To [Install DVC](https://docs.google.com/document/d/1PDtxmU6OeVbLKRAIhXX03plywPlc_XsCmgE1CmBKXMw/edit?usp=sharing) possible `dvc` requirements  
```bash
sudo apt-get install -y \
libcairo2-dev libfontconfig-dev \
libgif-dev libjpeg-dev libpango1.0-dev librsvg2-dev
```
In addition  we need to  *install* the `gcloud sdk` or `gcloud cli`. Please  follow the instructions on next link: https://cloud.google.com/sdk/install

To install on Linux or Windows, you can use pip, Conda, Mamba or Choco

```bash
# to install with pip on Linux:
$ pip install dvc

# to install with pip on Windows:
py -m pip install dvc

# to install with Conda and Mamba:
conda install -c conda-forge mamba
mamba install -c conda-forge dvc

# to install with choco:
choco install dvc
```

Depending on the type of the remote storage you plan to use, you might need to install optional dependencies: dvc-s3, dvc-azure, dvc-gdrive, dvc-gs, dvc-oss, dvc-ssh

```bash
# to install on Linux:
$ pip install dvc-gdrive

# to install on Windows:
py -m pip install dvc-gdrive
```
to install dvc for `gcp bucket` (**this is the most important**)
```bash
# to install on Linux:
$ pip install dvc-gs

# to install on Windows:
py -m pip install dvc-gs
```
to see the health of your dvc you could run `dvc-doctor`

```bash
dvc doctor

DVC version: 3.0.0 (conda)
--------------------------
Platform: Python 3.11.4 on Linux-6.2.6-76060206-generic-x86_64-with-glibc2.35
Subprojects:
	dvc_data = 1.11.0
	dvc_objects = 0.23.0
	dvc_render = 0.5.3
	dvc_task = 0.3.0
	scmrepo = 1.0.4
Supports:
	http (aiohttp = 3.8.4, aiohttp-retry = 2.8.3),
	https (aiohttp = 3.8.4, aiohttp-retry = 2.8.3)
Config:
	Global: /home/hhh/.config/dvc
	System: /etc/xdg/dvc
Cache types: <https://error.dvc.org/no-dvc-cache>
Caches: local
Remotes: None
Workspace directory: ext4 on /dev/mapper/data-root
Repo: dvc, git
Repo.site_cache_dir: /var/tmp/dvc/repo/c10e505616e5af0f351a36f319b5b33f
```

## Config
Prerequisites:  

- have git project  
- Use the terminal in that folder
- Install gcloud sdk

 a DVC project  is initialized by running `dvc init` in the workspace (typically a Git repository). It will contain the .dvc/ directory, as well as dvc.yaml and .dvc files created with commands such as dvc add or dvc stage add

```bash
dvc init
```

### Add remote

[Add a bucket info](https://dvc.org/doc/command-reference/remote/add)

```bash
usage: dvc remote add [-h] [--global | --system | --project | --local]
                      [-q | -v] [-d] [-f]
                      name url

positional arguments:
  name           Name of the remote.
  url            (See supported URLs in the examples below.)
```



```bash
dvc remote add -d myremote gs://<mybucket>/<path>
```
Ask for your bucket with your project manager

Note that you need to install gcloud sdk and then run 
```bash
gcloud auth application-default login
```
Complete your login

### Cloud Versioning
**Requires Object versioning enabled on the bucket.** if you activate this option  `dvc` request for another commit after the push files to the bucket. 
```bash
dvc remote modify myremote version_aware true
```





## Get started example
Clone a repo or type `git init` in the terminal inside your folder

```bash
$  git clone ....
```
make a `git checkout to-your-branch`

or create a  new folder
```bash
$ mkdir test-dvc
$ cd test-dvc
$ git init
```
New internal files are created that should be add to git
See `git status`
```bash
$ dvc init
$ git commit -m "Initialize DVC"
```
Create a `data` folder

```bash
$ mkdir data 
$ dvc get https://github.com/iterative/dataset-registry \
          get-started/data.xml -o data/data.xml
```
create some folders and images as follows

```bash
data
├── data.xml
├── test
│   └── empty-test-2.jpg
├── train
│   └── empty.jpg
└── validation
    └── empty-test.jpg
```

```bash
$ dvc add data/
$ git add .gitignore data.dvc
$ git commit -m "Add raw data"
```
dvc add moved the data to the project's cache
```bash
.dvc/cache
└── 22??
    └── a1a2931c8370?????
```

```bash
$ cat data.dvc 
```

### Add remote
Add a bucket or a gdrive
```bash
$ dvc remote add -d myremote gs://<mybucket>/<path>
$ dvc remote add -d myremote gdrive://
```
Maybe you need to install gcp cli and then run 
```bash
$ gcloud auth application-default login
```
### Cloud Versioning
** Requires Object versioning enabled on the bucket. **
```bash
$ dvc remote modify myremote version_aware true
```

## DVC push 
dvc push copied the data cached locally to the remote storage we set up earlier.
```bash
$ dvc push 
```
## dvc pull
After running dvc push above, the dvc pull command afterwards was short-circuited by DVC for efficiency.
```bash
$ rm -r data/
```
Now we can run dvc pull to retrieve the data from the remote:

```bash
$ dvc pull
```
If you don't pull the data, and its detected as SPAM!!!
```bash
$ dvc remote modify storage gdrive_acknowledge_abuse true
```
Try again dvc pull.

## Local changes
Add a white image in train
```bash
$ convert -size 32x32 xc:white empty-train-2.jpg
```

```bash
$ dvc add data/
$ dvc push
$ git commit data.dvc -m "data update"
```

```bash
data
├── data.xml
├── test
│   └── empty-test-2.jpg
├── train
│   ├── empty.jpg
│   └── empty-train-2.jpg
└── validation
    └── empty-test.jpg
```

## Switching data versions
Let's go back to the original version of the data:
```bash
$ git checkout HEAD~1 data.dvc
$ dvc checkout
$ git commit data.dvc -m "Revert changes"
```
Use `git log`
If you work on  a local  folder, create git repo, and a new branch
```bash
$ cd local-folder
$ git remote add origin https://gitlab.com/XXXX/XXX
$ git branch -M new-branch
$ git push -uf origin new-branch
```