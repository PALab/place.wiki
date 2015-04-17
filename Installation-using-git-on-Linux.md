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
mkdir /usr/local/lib/python2.7/site-packages/
git clone https://github.com/PALab/PLACE.git /usr/local/lib/python2.7/site-packages/
```

and install as normal.
```bash
cd /usr/local/lib/python2.7/site-packages/
python setup.py develop -N -U --verbose
```