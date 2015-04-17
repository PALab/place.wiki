To install PLACE from the git repository on Linux, clone the PLACE repository from the source:
```bash
git clone https://github.com/PALab/PLACE.git /path/to/PLACE
```
```bash 
cd /path/to/PLACE
```

After ensuring the [dependencies](https://github.com/PALab/PLACE/wiki/Dependencies) are installed, install PLACE with the following: 
```bash
python setup.py develop -N -U --verbose
```

To install globally (for all users) on a Linux machine:
```bash
mkdir /usr/local/PLACE
git clone https://github.com/PALab/PLACE.git /usr/local/PLACE
```

In your ```~/.bash_profile``` append the following to your PATH:
```bash
:$HOME/usr/local/PLACE/bin
```
and save the file. 

Finally, execute the bash profile:
```bash
source ~/.bash_profile
```
and install as normal.
```bash
cd /usr/local/PLACE
python setup.py develop -N -U --verbose
```