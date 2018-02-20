In order to share data among all attendees, we set up an Azure file share.

## File structure
You will find sensor data for the various rovers inside the respective folders:
```bash
❯ tree azure-storage 
azure-storage
├── appstacle-rover
├── formula-student
└── ros-ad-rover
```

## Credentials
The credentials for the file share will be provided at the venue.

We will provide 
* `username/password` credentials to mount the share via `cifs` and
*  a connection string for access with [StorageExplorer](https://azure.microsoft.com/en-us/features/storage-explorer/)

## Mounting the file share with `CIFS`

### Inside the VM
* Execute the script `azure_storage.mount.sh` in your home directory.
This will create a credentials file at `/shared/credentials/azure_bcw18_data_storage`.
* Fill in the provided credentials into `/shared/credentials/azure_bcw18_data_storage`.
* Repeat the mount command.
* Find the file share mounted at `$HOME/azure-storage/`.

### Manually
* Install the `cifs-utils` package.
* Run as `root`
```bash
mount -t cifs \
    //bcw18.file.core.windows.net/data \
    <MOUNT_POINT> \
    -o uid=vagrant \
    -o gid=vagrant \
    -o vers=3.0 \
    -o dir_mode=0777 \
    -o file_mode=0777 \
    -o serverino \
    -o rw \
    -o username=bcw18 \
    -o password=<PROVIDED_PASSWORD>
```

## Mounting the file share as Windows drive `Z`
```bash
net use Z: \\bcw18.file.core.windows.net\data /u:AZURE\bcw18 <PROVIDED_PASSWORD>
```
