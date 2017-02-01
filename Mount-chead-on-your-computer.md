An alternative to access resources on `chead` via a terminal is to mount the `chead` as a volume on your computer. The advantage to this is that you will have direct access to these resources as if `chead` is an external drive on your computer. You no longer need to `scp` every time you need transfer files between your local computer, and can use local software (e.g. rstudio, matlab, etc etc) to directly process data and save the results right onto the cluster.

But first, you need to install some tools on your computer. Since I have a mac, I am only providing the method to realize this on a mac computer.

[MacFUSE](https://osxfuse.github.io/)

[sshfs](https://github.com/osxfuse/sshfs/releases)

Then you need to create a local folder to be mounted on.

Finally, run this line to mount the drive.

`sshfs [username]@chead:/data/joy/BBL [path to your local folder] -o volname=BBL,auto_cache,ssh_command='ssh -c arcfour',defer_permissions`

The above solution works for the latest macOS Sierra. If you have a previous macOS installed, you may be able to use [MacFusion](http://macfusionapp.org/), a GUI based process to mount chead.

