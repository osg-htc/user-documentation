---
ospool:
  path: htc_workloads/managing_data/scp.md
---

# Upload and download files to the Access Point

This guide shows you how to upload and download files to the Access Point from your computer. We'll walk through common `scp` commands, as well as other options for uploads/downloads.

## Upload files to the Access Point

To upload a file, navigate to the file's location on your computer, then use the following command on the computer where the file exists on:

```
scp <file> <username>@apXX.uw.osg-htc.org:<path/to/upload/to>
```

For example:

```
cd Documents/
scp input.txt username@ap40.uw.osg-htc.org:/home/username/workflow/
```

### Transfer directories to the Access Point

To copy directories using `scp`, add the (recursive) `-r` option to your scp command.

For example:

    scp -r my_Dir username@apXX.xx.osg-htc.org:/home/username/

## Download files from the Access Point

To download files form the Access Point, navigate to the location on your computer where you'd like to save the file, then use the `scp` command:

    scp <username>@apXX.xx.osg-htc.org:/home/username/output.txt ./

where `./` sets the destination of the copy to your current location on your computer. 

## Transfer Files Directly Between Access Point and Another Server

`scp` can be used to transfer files between the Access Point and another server that you have 
`ssh` access to. This means that files don't have to first be transferred to your 
personal computer which can save a lot of time and effort! For example, to transfer 
a file from another server to your access point login node `/home` directory:

    scp username@serverhostname:/path/to/my_file.txt username@lapXX.xx.osg-htc.org:/home/username

Be sure to use the username assigned to you on the other server and to provide the 
full path on the other server to your file. To transfer files **from** the OSG Access 
Point **to** the other server, just reverse the order of the two server statements. 

## Other Graphical User Interface (GUI) Tools for transferring files and folders
Other GUI software such as- [WinSCP](https://winscp.net/eng/index.php), [FileZilla](https://filezilla-project.org/), [Cyberduck](https://cyberduck.io/) can be used for transferring files and folders from and to the Access Point. Please remember to add your [private 
key](https://portal.osg-htc.org/documentation/overview/account_setup/generate-add-sshkey/#generate-ssh-keys) for the authentication method.
