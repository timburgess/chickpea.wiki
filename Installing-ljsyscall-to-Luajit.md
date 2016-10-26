Chickpea uses Justin Cormack's excellent `ljsyscall` which is a library that provides consistent calls to POSIX style operating system APIs. At present Chickpea uses `stat` and `mkdir` which although apparently simple, are implemented in very different ways in different OSes.

ljsyscall needs to be installed for your Luajit to access it. It mostly just a matter of copying a few files to the right place. So the proces is:

- `git clone https://github.com/justincormack/ljsyscall.git`

- determine where the Luajit package directory is by running Luajit and entering `print(package.path)`. This will show various directories. A /usr/local install would show a path like `/usr/local/luajit/share/luajit-2.1.0-beta2/?.lua`.

- cd to the package path

- copy the `syscall.lua` from the repo root directory e.g. `cp /path/to/ljsyscall/syscall.lua .`

- Make a subdir called syscall to keep the syscall subcomponents in `mkdir syscall`

- `cd syscall`

- copy the `syscall` subdirectory from the repo e.g. `cp -r /path/to/ljsyscall/syscall/* .`