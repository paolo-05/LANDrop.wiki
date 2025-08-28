# Here you will find useful instructions and tips for a working Linux application.

This may change in the future, right now it's a bit of a crappy installation process.

## Step 1

Make sure you have installed a package named `make`. To check that, just open an empty folder (or create a new one) and run
```bash
$> make
```

If the output is something like:

```bash
make: *** No targets specified and no makefile found.  Stop.
```

You are good to go! You can now go to [step 2](https://github.com/paolo-05/LANDrop/wiki/_new#step-2).

If you get `command not found` you need to install `make` 


## Step 2 

1) Now you need to download the supported LAN Drop version based on your system, currently there is the legacy x64 release and the arm64. There is no current release for x86.
Visit this [page](https://landrop.bianchessipaolo.works/en/changelog) to get latest version.


2) Extract the dowloaded folder and open a terminal instance in the extracted folder.

3) Inside the terminal launch one of the following commands

```bash
make user-install       # to install locally for the current user only
sudo make install       # to install on the system for all users (requires super user auth)
```

## Step 3

LAN Drop provides some customizable settings to perfectly tailor your needs.

- Change the location of the uploads folder
- Change the default web server port (8080)
- Toggle the `auto-open upload folder` when a file is received.

 Now you are ready to use LAN Drop on your Linux device!

<!-- ## Step 4

 Uninstalling LAN Drop is something you should also -->

