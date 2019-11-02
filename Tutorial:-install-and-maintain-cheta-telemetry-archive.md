This tutorial will guide you through the steps of installing some or all of the
cheta (AKA Ska engineering archive) data archive to a local directory on a 
standalone laptop or desktop, followed by instructions on how to keep your 
cheta archive up to date.

**A quick word on sizes and speeds**

The data files that comprise the cheta archive take around 200 Gb circa late-2019. While
this is large, it is within the storage capability of modern laptops. 

In contrast, network speeds can present
a limitation for initial syncing: at 1 Mb/sec this would take 2.5 days, but if 10 Mb/sec can be
sustained it takes only about 6 hours.  VPN servers can limit bandwidth substantially, so it
is important to have an estimate of your transfer speed prior to diving in to copy the whole archive.

## Installing the cheta data archive files

At this time the tool for installing the cheta archive files is not available in the
Ska3 flight environment, so for this tutorial we will run use a development version of
cheta (Ska.engarchive) that is available on GitHub.  So the zeroth step to installing
the cheta archive is to install cheta 4.47 from GitHub.

**FOT MATLAB tools users**

This is already installed and available in the MATLAB tools `dev` branch. You should have
received and followed separate instructions for syncing and activating the `dev` branch.

**MacOSX and linux users**

A prerequisite for all of this is to have a standalone Ska3 environment installed and running
on your machine, with a `$SKA` environment variable defined
and pointing to a directory with a `data/` subdirectory. 
This is covered in the [Ska3 runtime environment for users](https://github.com/sot/skare3/wiki/Ska3-runtime-environment-for-users) wiki.

Now we will make a new conda environment just for doing cheta archive maintenance.  This shows a good
practice for doing development / experimental package updates with Ska3: leave your "flight Ska3"
in a clean state corresponding to the most recent official (tested!) release, and check out new
packages in a **clone** of the flight environment:
```
conda create --clone=ska3 --name ska3-cheta
source activate ska3-cheta
```
Now we will put the new version of cheta into our new environment by installing with `pip`
directly from a branch/tag on GitHub.  The old versions of the `conda` *package manager* and 
the `pip` *installer* that we use are not quite compatible, so we need to first uninstall
the Ska.engarchive conda package and then install the new version with `pip`:
```
conda uninstall --force ska.engarchive
pip install --egg --no-deps --ignore-installed git+https://github.com/sot/eng_archive.git@4.47
```
Finally, let's check it out to confirm that it all worked:
```
cheta_update_client_archive --version
# cheta_update_client_archive 4.47
```
