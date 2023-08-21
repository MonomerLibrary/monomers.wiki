If you already have CCP4, in most cases you do not have to separately install the monomer library. You can find it in `$CLIBD_MON`. Please just make sure to use the latest update of CCP4.

## Installation
Clone the monomer library:
```sh
cd /where-you-want-to-install
git clone https://github.com/MonomerLibrary/monomers.git
```
The programs usually expect that the monomer library is available in `$CLIBD_MON`. So you need to set the environment variable. For bash, run the following command or write it in ~/.bashrc or whatever.
```sh
export CLIBD_MON=/where-you-installed/monomers/
```
Don't forget the trailing slash as some programs requires it. You can check installation by
```sh
ls $CLIBD_MON/list/mon_lib_list.cif
```
and making sure it shows the path you installed.

Note that some programs may override `$CLIBD_MON` inside the setup/startup script, particularly when the program has its own copy of the monomer library.

## Updating
```sh
cd /where-you-installed/monomers/
git pull
```