# Steps to initialize with git and dvc

## First steps
_**You need to have installed the dependencies to use the cli with [dvc](https://dvc.org/doc/install/windows#:~:text=Install%20with%20pip,-We%20strongly%20recommend), [dvc-gs](https://dvc.org/doc/install/windows#:~:text=gdrive%5D%2C%20%5B-,gs,-%5D%2C%20%5Boss), [git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) and [gcloud-sdk](https://cloud.google.com/sdk/docs/install-sdk?hl=es-419)**_

1. Once you have created your repository, you have to use the command `clone` to install the repository on local
```bash
git clone 'url of your repository'
```

2. Now, to initialize `dvc`, this command will create all the files needed to use dvc in this repository, all folders will apear in '.gitignore' in case you add them to the bucket:
```bash
dvc init
```

3. Now you need to add all the data you need into the repository, like this case:
```bash
// before you add the data

'Your repository'/
│───.dvc/
│───.git/
│───.dvcignore  //in this file dvc will config all the files that doesnt need to be in the bucket
│───.gitignore  //in this file dvc will config all the files that doesnt need to be in git like the data
└───code/
    │───app.py
    └───test.py

// after you add the data

'Your repository'
│───.dvc/
│───.git/
│───.dvcignore
│───.gitignore
│───code/
│   │───app.py
│   └───test.py
└───data
    │───images/
    │   └───image1.jpg
    └───tests/
        └───test1.jpg
```
### **IMPORTANT**
4. Use the command `status` to see all the changes on the repository, this command will show you all the files that are tracked in the git changes, so use the command everytime you add something:
```bash
git status // this will tell you that you have new files like 'data/', '.dvc/' and '.gitignore'
``` 

5. Now you need to add the folders of data to dvc with the command add, it will automatically add 'data/' to the file '.gitignore' and will create a file named 'data.dvc', this file will have the control of all the control of the data when you `pull` or `push` to the bucket:
```bash
dvc add data
```

6. Use the command `status` to see the changes tracked:
```bash
git status
```

7. Use the command `add`, `commit` and `tag` to upload the changes to the repository:
```bash
git add .gitignore data.dvc .dvc/
git commit -m "first upload of data"
git tag -a v0 -m "v0"
```

8. Push the changes to the repository with the command `push`:
```bash
git push origin main
```

9. See if the repository is up to date:
```bash
git status
```

10. Now login to your google account to access the bucket in your cloud with the command `auth`:
```bash
gcloud auth login
gcloud auth application-default login
```

11. To see if the account was updated, use the command `auth`:
```bash
gcloud auth list
```

12. Now use the command `remote` to set the reference to the bucket:
```bash
dvc remote add -d <'name that you want for the remote'> <'url to the bucket starting with gs://'>
```

13. Use the command `modify` just once to set the version_aware:
```bash
dvc remote modify storage version_aware true
```

14. Push the data to the bucket with `push`:
```bash
dvc push -r <'name of the remote'>
```

15. See the changes with `status`, the command `push` modified the data.dvc so it will will show that file:
```bash
git status
```

16. Upload the changes to git:
```bash
git add .dvc/ data.dvc
git commit -m "first upload of data"
git tag -a v0 -m "v0"
```

### Now all of the files are on the bucket and everything is functional, every time you change the data, you need to follow the steps 5-9 and 14-16

* To pull the data from the bucket use the command pull:
```bash
dvc pull
```

* To change versions of the data it will be this way:
> 1. Pull the data.dvc from the version you want:
> ```bash
> git checkout <'name or id of the commit you want to restore'> data.dvc
> ```
> 2. Now pull the data from the bucket:
> ```bash
> dvc pull
> ```
