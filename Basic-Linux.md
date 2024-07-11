`bash` is the programming language used to interact with a Linux-based operating system.[^1] When you open a command prompt to interact with a Linux or Mac OS system, you will use `bash`.

## Filesystem
You are probably already familiar with the *tree* system of files and directories (folders) used to organize the contents of the filesystem. Each entity (file or directory) has exactly 1 "parent" directory. A directory may also contain 0 or more "child" entities. This architecture means that every entity is uniquely identified by its *path*, the chain of parent directories all the way up to the *root*. To locate an entity on the filesystem, you can either specify the *full path*, which starts with "/":
```
/full/path/to/parent/child
```
or the *relative path*, which is the path relative to your *current working directory*:
```
../parent/child
```
.

### Important locations
By convention, there are some files and directories that exist on every standard Linux installation.  
- `/bin/` contains executables available to every user.  
- `/home/myusername` is your *home directory*. Lots of files specific to the user live here. This is also a pretty good parent directory for all of your files, possibly organized in subdirectories.  
- `~/.bashrc` is a `bash` script which is run by default at the beginning of every interactive session. It often defines environment variables including `$PATH` (see below) and may call other related executables such as `~/.bash_profile`. **Edit your `.bashrc` file with care!**

## Environment variables
Variables are defined in `bash` using the syntax `myvar=value`.  
Variables only exist for your current session. If you want the definition to persist across all your login sessions in the future, add the line eg.
```
export lukas_home=/mnt/beegfs/shares/chavez_lab/expanse/
```
to your ~/.bashrc. This will define the variable `$lukas_home` for every login session.  
Some variables are predefined for you and the system to use:  
- `$HOME` aka `~` stores the path to `/home/myusername`.  
- `$PATH` holds all the paths the system will search, in order, to find an executable. For example, when you type `ls` into the command line, the OS will search $PATH for an executable named `ls` and execute it.  

## Useful one-liners
These are some common commands I use when interacting with a Linux system through the command line. Note that you can usually print the help info for a given command `command`, including a guide to syntax, using `command`, `command -h`, `command --help` or a quick google search.

### Navigating the filesystem
Print your current location:
```
pwd
```
Navigate to a new directory:
```
cd [mydirectory]
```
Navigate up one level to the parent directory:
```
cd ..
```
List files and directories in the current directory:
```
ls
```
Show details of files and directories (`-l`), including hidden files (`-a`), and print file sizes in human-readable format (`-h`):
```
ls -lah
```
Show recursively all files in [directory] and all subdirectories:
```
tree [directory]
```
Print contents of a file:
```
cat [myfile.txt]
```
### Modifying files
Edit a file:[^2]
```
nano [myfile.txt]
# or
vim [myfile.txt]
```
Copy a file or directory:
```
cp [source] [destination]
```
Move a file or directory:
```
mv [source] [destination]
```
Create a new directory:
```
mkdir [directory]
```
Delete a file:
```
rm [file.txt]
```
Delete a directory and all its contents:
```
rm -r [directory]
```
Grant members of Chavez lab permissions to read, write and edit a file or directory:
```
chmod -R ug+rwx [directory]
```
### File transfer
Download a file from an https url:
```
wget [url]
```
Transfer from `pines` to your local machine:
```
rsync -avhPe ssh pines:/full/path/to/remote/source /path/to/local/destination
```
Transfer from your local machine to `pines`
```
rsync -avhPe ssh /path/to/local/source pines:/full/path/to/remote/destination
```
### Where did I put that?
Print the path to an executable, eg. `python`:
```
which python
```
Find files ending in .SUFFIX:
```
find . -name ".SUFFIX"
```
Search a file for instances of TEXT:
```
grep "TEXT" myfile.txt
``` 
### Compression/decompression
Compress a tar.gz file:
```
tar -cvzf myarchive.tar.gz [files]
```
Decompress a tar.gz file:
```
tar -xvzf myarchive.tar.gz
```
Read the first lines of a compressed file:
```
zcat myfile.txt.gz | head
```

## Footnotes
[^1]: Mac OS is based on Linux and uses a closely-related language called zsh. In practice, there are very few differences besides substituting "zsh" anywhere you would use "bash".  
[^2]: `nano` and `vim` are two common text editors included with a Linux installation. `nano` has minimal features but a gentle learning curve; `vim` can do everything in very few keystrokes but has a steep learning curve. I prefer `nano` but most programmers prefer `vim`.