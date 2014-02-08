# Creating your own stage image

A stage image is what I call a raspbian image that is clean and set up to test the deployment of the software.

My preference is to have:

* A fixed ip address, that is the same every time
* The default editor is set to vi, so that I can edit crontab easily
* There is a "bootstrap.sh" script in the home directory, so that I can run predefined commands the first time I log in
* My id_dsa.pub key is put into ~/.ssh/authorized_keys
* A set of ssh keys are already put into the .ssh directory, so that I don't have to add a new key to github every time I reinstall a stage system

This is a cookbook recipe on how I do it:

# Prereqs

This is what you need to create your own image:

* A linux system, where you can edit the files
* A plain vanilla image from raspberrypi.org, for example [Raspbian](http://downloads.raspberrypi.org/raspbian_latest)

# Steps

## Fetch the image

```
wget -O myStageImage.img.gz http://downloads.raspberrypi.org/raspbian_latest
gunzip myStageImage.img.gz
```