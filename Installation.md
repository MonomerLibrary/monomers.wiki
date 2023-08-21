If you already have CCP4, in most cases you do not have to separately install the monomer library. You can find it in the `$CLIBD_MON` environment variable. Please just make sure to use the latest update of CCP4.

## Installation
To install the monomer library separately, follow these steps:

step 1. Clone the monomer library repository:
```sh
cd /where-you-want-to-install
git clone https://github.com/MonomerLibrary/monomers.git
```
step 2. Set the `$CLIBD_MON` environment variable to the path of the monomer library directory (for bash):
```sh
export CLIBD_MON=/where-you-installed/monomers/
```
Don't forget the trailing slash as some programs require it. You could write it in ~/.bashrc or whatever.

step 3. Check the installation by running the following command:
```sh
ls $CLIBD_MON/list/mon_lib_list.cif
```
This should show the path of the monomer library.

**Note**: some programs may override `$CLIBD_MON` inside the setup or startup script, particularly if the program has its own copy of the monomer library.

## Updating
```sh
cd /where-you-installed/monomers/
git pull
```