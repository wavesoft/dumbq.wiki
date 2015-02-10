The following guide will help you get your project running in DumbQ environment.

## Step 1 - Put it in CVMFS

Before you can even consider using volunteering computing, you must ensure you have a way of delivering up-to-date software to your workers with the minimum hassle. If you don't know it already, [CernVM Filesystem](http://cernvm.cern.ch/portal/filesystem) is the ideal solution for this.

Major experiments at CERN have their own CVMFS repository, so if you are at CERN contact the repository maintainer in order to put your software there.

## Step 2 - Write a bootstrap

Your bootstrap is an "init" script that will be called when the environment is ready for your job agent to start. You will be running in a full SLC6 distribution (CernVM 3.0 Flavor) with just the network started. If you need any additional service (ex. crond) you will have to start it yourself.