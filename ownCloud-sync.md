# ownCloud mount point for syncing
Even when backupd doesn't come with cloud-ready capabilities, it isn't that hard to integrate with some services. One of them is ownCloud through its built-in WebDAV implementation.
## Requirements
* An account on an ownCloud service (some providers offers free or super cheap plans)
* davfs2 - needed to mounting the network folder on your PC
## Procedure
For this example, I used the _Cloud_ that [OpenMailBox](http://openmailbox.org/) includes with their email accounts (it's free!).
1. Install the davfs2 module
2. Add yourself to network group (where username is replaced with your username): ```usermod -a -G network username ```
3. Edit ```/etc/fstab```, adding your mount point:
   E.g., 
```bash
https://cloud.openmailbox.org/remote.php/webdav/    $HOME/Backup davfs   user,noauto,uid=myUserName,file_mode=600,dir_mode=700 0 1
```
where

```https://cloud.openmailbox.org/remote.php/webdav/ ```

**ownCloud URL**

***

```$HOME/Backup ```

**The directory where you want ownCloud be mounted**

***

```davfs ```

**The mount type**

***

```user,noauto,uid=myUserName,file_mode=600,dir_mode=700 ```

**Mouth parameters**

You must replace ```myUserName ``` with your actual username! (I'm watching you, copypasters...)

Save ```/etc/fstab ``` (with root privileges, of course).

4. Create secrets file in your home: 
```bash
mkdir ~/.davfs2/
echo "https://cloud.openmailbox.org/remote.php/webdav/" >> ~/.davfs2/secrets 
chmod 0600 ~/.davfs2/secrets 
```

5. Mount the folder:
```bash
mount $HOME/Backup 
```

6. If you previously ran the ```backupd ``` command and didn't enable WebDAV, run it again with ```backupd --config ``` or just edit the ```~/.config/backupd.conf ``` file and set ```webDav=y```.

And that's it! The program will be check whether the directory is mounted or not and act accordingly, but you still can do it manually with the ```mount ``` command.

### Notes:
* Be sure the ownCloud mounted folder is the same that you specify in the **backupd** config file.
* Do NOT change ```noauto ``` to ```auto ``` in the fstab line. The system would try to mount it at the beginning of the boot process, before the network could be activated, and being an Internet location...