An alternative to access resources on `chead` via a terminal is to mount the `chead` as a volume on your computer. The advantage to this is that you will have direct access to these resources as if `chead` is an external drive on your computer. You no longer need to `scp` every time you need transfer files between your local computer, and can use local software (e.g. rstudio, matlab, etc etc) to directly process data and save the results right onto the cluster.

But first, you need to install some tools on your computer. Since I have a mac, I am only providing the method to realize this on a mac computer.

[MacFUSE](https://osxfuse.github.io/)

[sshfs](https://github.com/osxfuse/sshfs/releases)

Then you need to create a local folder to be mounted on (make sure that the local mount point be owned and writeable by the user who is connecting)

Finally, run this line to mount the drive.

`sshfs [username]@chead:/data/joy/BBL [path to your local folder] -o volname=BBL,auto_cache,ssh_command='ssh -c arcfour',defer_permissions`

The above solution works for the latest macOS Sierra. If you have a previous macOS installed, you may be able to use [MacFusion](http://macfusionapp.org/), a GUI based process to mount chead.

Notes:
* adding `-o reconnect` will attempt to reconnect if the connection is interrupted. If your login is not authenticated for some reason, it will keep trying and the IP will be banned from chead.

* be mindful that you are accessing a network drive, so minimize large or repetitive file transfers that could be done locally. And make sure that Spotlight indexing is turned off. You can check this with:

`mdutil /path/to/mount -s`


