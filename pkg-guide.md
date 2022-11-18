<br>
<h2 align="center"> <a href="https://metislinux.org"> Metis Linux </a> repo contribution guide </h2>

A PKGBUILD is a shell script containing the build information required by [Metis Linux](https://metislinux.org) packages. Since metislinux is based on artix it has the package manager `pacman`. 
Read out the article on Archwiki 
1. [ PKGBUILD ](https://wiki.archlinux.org/title/PKGBUILD)
2. [ Makepkg ](https://wiki.archlinux.org/title/makepkg)

Once you understood , how `pacman` `PKGBUILD` and `makepkg` works, Then fork and clone [metis repo](https://github.com/metis-os/metis-repo) locally.
```sh
$ git clone --depth=1 https://github.com/metis-os/metis-repo
```
after cloning you'll see the directory structure something like below
```sh
-> tree .
├── CNAME
├── LICENSE
├── main.sh
├── README.md
└── x86_64
    ├── somepackages.pkg.tar.zst
```
We don't need to touch any files other than the `x86_64` directory and `main.sh`.
The `main.sh` script is to automate things but you can do that manually if you wish.
<br>

I believe you've already made a `PKGBUILD` file for your app/tool by following arch wiki.
Now create a `tar.zst` compression of your PKG binary by running..
```sh
$ makepkg
```
inside the `PKGBUILD` directory.

`main.sh` script has three arguments 
```sh
Usage : main.sh [-c] [-u] [-g ]
Options:
        -h          Show this help message
        -u          Update Repo
        -g          Add files to github repo.
        -c          Clean current repo
```
We just need to follow the sequence of `-c` `-u` `-g`.

First run 
```sh
$ ./main.sh -c
``` 
to clean the db files then move `yourpkg.tar.zst` file to `x86_64` directory and run 
```sh
$ ./main.sh -u
``` 
Updates the db files with your latest package binary.
Now the final step is to move it to github so that others can use it.
Just run
```sh
$ ./main.sh -g
```
It prompts for the commit message. <br>
Commit message should contain what `package` you added and the `version` itself.

Thanks for reading. <br>
Keep using Metis Linux chads :)
