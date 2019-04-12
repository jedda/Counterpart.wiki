## The quick explanation

This problem generally occurs when directories or files exist on the source that have an ACL (permissions) entry for a user or group that no longer exists.

The following command will find all files on your boot drive that have ACL entries for a user who no longer exists:

    find / -exec ls -lde {} \; | grep -E "[0-9]{1}: [0-9A-Z]{8}-[0-9A-Z]{4}-[0-9A-Z]{4}-[0-9A-Z]{4}-[0-9A-Z]{12}" -B 2

_**Note:** If you have a lot of ACL entries on offending files, you may need to increase the number supplied to the -B flag at the end of the command. This will change the number of lines of leading context in grep, meaning that you can actually see the offending file name when the list of ACL entries is longer than 2 lines._

Removing the offending ACL entries is generally easiest by removing ALL ACL entries from the offending file or directory, then setting up your permissive ACLs again from scratch. This can be achieved by running the following command (substituting in the path to the file or directory concerned):

    sudo chmod -R -N /path/to/dir

_**WARNING:** Be really careful with your usage of this command. The -R stands for recursive, so it will remove ACL entries from the supplied directory, and ALL files and directories within._

## The more detailed technical explanation

Permissions in OS X are generally handled by Access Control Lists attached to each file. Rsync attempts to copy these ACLs when transferring files, but will fail when it cannot map an ACL entry to a user that is known by the current system/directory. This is what you will see in Counterpart:

    Apr 14 16:38:56 Counterpart[5402]: Counterpart version 1.2 (6c4733).
    Apr 14 16:38:57 Counterpart[5402]: Logging to /Library/Logs/Counterpart/Counterpart_14-04-14_16-38-56.
    Apr 14 16:38:57 Counterpart[5402]: Running on sandbox.jedda.me (10.9.2) with rsync 3.0.9 at /usr/local/bin/rsync
    Apr 14 16:38:57 Counterpart[5402]: Initialising clone from / to /Volumes/Clone/.
    Apr 14 16:38:57 Counterpart[5402]: Running rsync clone...
    Apr 14 16:40:02 Counterpart[5402]: rsync partial transfer error!
    Apr 14 16:40:02 Counterpart[5402]: rsync errors: rsync: unpack_smb_acl: sys_acl_get_info(): Undefined error: 0 (0) IO error encountered -- skipping file deletion rsync: unpack_smb_acl: sys_acl_get_info(): Undefined error: 0 (0) rsync: unpack_smb_acl: sys_acl_get_info(): Undefined error: 0 (0) Number of files: 456138 Number of files transferred: 145 Total file size: 5956435542 bytes Total transferred file size: 163802794 bytes Literal data: 163802794 bytes Matched data: 0 bytes File list size: 29437229 File list generation time: 0.004 seconds File list transfer time: 0.000 seconds Total bytes sent: 193345412 Total bytes received: 82023 sent 193345412 bytes received 82023 bytes 2953090.61 bytes/sec total size is 5956435542 speedup is 30.79 rsync error: some files/attrs were not transferred (see previous errors) (code 23) at main.c(1122) [sender=3.0.9] 
    Apr 14 16:40:02 Counterpart[5402]: Saved rsync stats to /Volumes/Clone/.me.jedda.counterpart.stats
    Apr 14 16:40:02 Counterpart[5402]: rsync did not copy a file/directory with an ACE referencing an unknown user. (solution: http://jedda.me/aclfix)
    Apr 14 16:40:02 Counterpart[5402]: Counterpart exited with code 73.

Take note of the AFP share in the following screenshot:

![](http://jedda.me/assets/images/test_share_hulk.jpg)

It is a simple directory that has has an ACL entry allowing an Open Directory user "Hulk Hogan" read/write access. Now take note of the output of the command `ls -lse "/Shares/Test Share"`:

    drwxr-x---+ 2 user  wheel  68 14 Apr 15:44 /Shares/Test Share/
    0: user:hulkhogan allow list,add_file,search,add_subdirectory,delete_child,readattr,writeattr,readextattr,writeextattr,readsecurity,file_inherit,directory_inherit

Pretty simple. Now, 6 months down the track, Hulk Hogan leaves our organisation, and we delete his user record from Server.app. Check the Share now:

![](http://jedda.me/assets/images/test_share_acl.jpg)

Examine again the output of the command `ls -lse "/Shares/Test Share"`:

    drwxr-x---+ 2 user  wheel  68 14 Apr 15:44 /Shares/Test Share/
    0: 3E2A3959-B6B4-4570-AB62-D7EBDC0E05B1 allow list,add_file,search,add_subdirectory,delete_child,readattr,writeattr,readextattr,writeextattr,readsecurity,file_inherit,directory_inherit

As you can see, Hulk Hogan is no longer listed in the ACL, and is instead referenced by his GUID: `3E2A3959-B6B4-4570-AB62-D7EBDC0E05B`. This exact situation causes the problems that are stopping rsync in it's tracks when it attempts to transfer the file.

What we need to do is find and remove all offending ACL entries for these users or groups that no longer exist. Easy right?... Not so much, but we can make it a bit easier.

The following command will find all files on your boot drive that have ACL entries for a user who no longer exists:

    find / -exec ls -lde {} \; | grep -E "[0-9]{1}: [0-9A-Z]{8}-[0-9A-Z]{4}-[0-9A-Z]{4}-[0-9A-Z]{4}-[0-9A-Z]{12}" -B 2

_**Note:** If you have a lot of ACL entries on offending files, you may need to increase the number supplied to the -B flag at the end of the command. This will change the number of lines of leading context in grep, meaning that you can actually see the offending file name when the list of ACL entries is longer than 2 lines._

It works by VERY SLOWLY traversing through your files and directories, getting an output of their ACL entries, then searching that output for the format of a GUID. It's a super slow and frustrating process, but it eventually will get the job done.

In our example, the output is as follows:

    find: /dev/fd/3: Not a directory
    find: /dev/fd/4: Not a directory
    ls: /dev/fd/5: Bad file descriptor
    -rw-------@ 1 root  wheel  815 14 Apr 16:13 /private/var/log/asl/2014.04.14.U1025.asl
    0: 3E2A3959-B6B4-4570-AB62-D7EBDC0E05B1 allow read
    --
    drwxr-x---+ 2 user  wheel  68 14 Apr 15:44 /Shares/Test Share
    0: user:_spotlight inherited allow list,search,file_inherit,directory_inherit
    1: 3E2A3959-B6B4-4570-AB62-D7EBDC0E05B1 allow list,add_file,search,add_subdirectory,delete_child,readattr,writeattr,readextattr,writeextattr,readsecurity,file_inherit,directory_inherit
    --

We can see that two files are affected; a log file, and a directory in `/Shares`.

Removing the offending ACL entries is generally easiest by removing ALL ACL entries from the offending file or directory, then setting up your permissive ACLs again from scratch. This can be achieved by running the following command (substituting in the path to the file or directory concerned):

    sudo chmod -R -N /path/to/dir

_**WARNING:** Be really careful with your usage of this command. The -R stands for recursive, so it will remove ACL entries from the supplied directory, and ALL files and directories within._

In our Hulk Hogan example, we would use the following command to remove all ACL entries from the offending directory `/Shares/Test Share`:

    sudo chmod -R -N "/Shares/Test Share"

and another one to remove all ACL entries from the log file `/private/var/log/asl/2014.04.14.U1025.asl`:

    sudo chmod -R -N "/private/var/log/asl/2014.04.14.U1025.asl"

Running Counterpart again shows that rsync is now able to transfer the previously effected files, and we have great success!

    Apr 14 17:26:46 Counterpart[90218]: Counterpart version 1.2 (6c4733).
    Apr 14 17:26:46 Counterpart[90218]: Logging to /Library/Logs/Counterpart/Counterpart_14-04-14_17-26-46.
    Apr 14 17:26:46 Counterpart[90218]: Running on sandbox.jedda.me (10.9.2) with rsync 3.0.9 at /usr/local/bin/rsync
    Apr 14 17:26:46 Counterpart[90218]: Initialising clone from / to /Volumes/Clone/.
    Apr 14 17:26:46 Counterpart[90218]: Running rsync clone...
    Apr 14 17:27:54 Counterpart[90218]: rsync completed successfully!
    Apr 14 17:27:54 Counterpart[90218]: rsync results: Number of files: 456402 Number of files transferred: 130 Total file size: 5974902516 bytes Total transferred file size: 493065527 bytes Literal data: 493070005 bytes Matched data: 0 bytes File list size: 29455475 File list generation time: 0.003 seconds File list transfer time: 0.000 seconds Total bytes sent: 522670271 Total bytes received: 81670 sent 522670271 bytes received 81670 bytes 7631415.20 bytes/sec total size is 5974902516 speedup is 11.43 
    Apr 14 17:27:54 Counterpart[90218]: Saved rsync stats to /Volumes/Clone/.me.jedda.counterpart.stats
    Apr 14 17:27:54 Counterpart[90218]: Counterpart exited with code 0.

## A couple of suggestions to help you avoid this issue (and are just generally good practice anyway):

1. If you can avoid it, don't store your shared files with complex permissions on the boot drive of an OS X server. You are storing your important stuff on a good external RAID right?
2. If you can, build your permission model on groups, and not users. Assigning read/write permissions to the "Sales" group rather than individual users makes life a lot easier and cleaner when John and Sue from Sales both quit.

## Script to remove GUID
```bash
#!/bin/bash

_PATH="${1}"
_SCRIPT_NAME="$(basename ${0})"
_LOG_FILE="$(mktemp ~/${_SCRIPT_NAME}.XXXXX)" || exit 1

if [ -z "${_PATH}" ]; then
        printf "%s\n" "Please provide path as first argument"
        exit 1
fi

find "${_PATH%/}" -print0 | while IFS= read -r -d $'\0' _LINE; do

        _GUID_ACL_NRS=''

        if grep -qc -E "[0-9A-Z]{8}-[0-9A-Z]{4}-[0-9A-Z]{4}-[0-9A-Z]{4}-[0-9A-Z]{12}" <(ls -alde "${_LINE}" | tail +2); then
                ls -alde "${_LINE}" >> "${_LOG_FILE}"
                _GUID_ACL_NRS+=$(grep -E "[0-9]{1}: [0-9A-Z]{8}-[0-9A-Z]{4}-[0-9A-Z]{4}-[0-9A-Z]{4}-[0-9A-Z]{12}" <(ls -alde "${_LINE}") \
                        | awk '{print $1}' \
                        | tr -d ':')
        fi

        for _GUID_ACL_NR in ${_GUID_ACL_NRS}; do
                printf "chmod -a# %s %s\n" "${_GUID_ACL_NR}" "${_LINE}" >> "${_LOG_FILE}"

                # first test it and then activate it.
#               chmod -a# "${_GUID_ACL_NR}" "${_LINE}"
        done
done

mv "${_LOG_FILE}" "${_LOG_FILE}.log"
```