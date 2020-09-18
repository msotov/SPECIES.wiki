We use MOOG (http://www.as.utexas.edu/~chris/moog.html) in order to solve the local thermodynamic equation, for a set of parameters. A version of MOOG is included in SPECIES, from the February 2017 release. The version included in SPECIES does not require for *SM* to be installed (MOOGSILENT), and it is the one used in SPECIES. 
In order to install it, first delete all the .o files (executables), and modify the following files:

* Makefile.XXsilent, where XX is the type of machine you are using (ie. Makefile.rh64silent or Makefile.macdesksilent).

Change the compilers and path to the libraries:

```
CC = cc
FC = gfortran -w

# the following lines point to some needed libraries
X11LIB = /usr/X11R6/lib
SMLIB = /Applications/scisoft/i386/Packages/sm/lib
AQLIB = /usr/local/scisoft/lib
```

If you don't have *SM* installed, then ignore the paths to `SMLIB` and `AQLIB`.

* Moogsilent.f

Change the path of MOOG

```
moogpath = '/path/to/the/MOOG/folder'
```

Change the type of machine (possible values are mac, pcl and uni)

```
machine = "mac" 
```

Once that is changed, type: `make -f Makefile.XXsilent`, where XX is the type of machine.

## Working with another version of MOOG

If you want to use a version of MOOG different from the one included in SPECIES, then in order to use it you will have to modify some other files, and check if some quantities agree with the values in SPECIES.

### Files in MOOG

If you don't have *SM* installed, you'll have to modify the following files in the MOOG directory:

1. `Abundplot.f`, `Binplot.f`, `Cogplot.f`, `Defcolor.f`, `Drawcurs.f`, `Fluxplot.f`, `Makeplot.f`, `Pointcurs.f`, `Specplot.f`.

Copy them into other files with different names (ie. `file_old.f`), and modify the originals so that they all look like:

```fortran
      subroutine XXX
c*****************************************************
c     Description of the subroutine
c*****************************************************

      end
```

with `XXX` is the name of each subroutine mentioned above. If you have questions, check those files in the `MOOG` file included in SPECIES.

2. In `Makefile.XXsilent` (with XX the type of machine), reaching the end of the file, comment the line that says
```
-L$(SMLIB) -lplotsub -ldevices -lutils -L$(AQLIB) -laquaterm
```
so that it will look like:

```fortran
MOOGSILENT:  $(OBJECTS);
	$(FC) $(OBJECTS) -o MOOGSILENT -L$(X11LIB) -lX11 \
#	-L$(SMLIB) -lplotsub -ldevices -lutils -L$(AQLIB) -laquaterm
```

### Files outside the MOOG directory

1. Verify the path to the MOOG directory in the functions `runMOOG` and `runMOOG_ab`, both included in `Atmos.py` (search for `def runMOOG`, you should have three results). 

2. Verify the path to the MOOG directory in the `Driver.run` function, included in `CalcBroadening.py`.

Finally, do not forget to copy `abfind.par` from the MOOG directory in SPECIES, to your new MOOG directory, with its latest release.

The distribution in the results might also vary from the ones presented in Soto et al. 2018, so be careful when applying any kind of correction from the paper into your new results. The benchmark values we used to calibrate our results might also change, therefore if you're not sure about how the results will change when using another MOOG version, send me an email and I'll try to hep. 

## Create the MOOGPATH

This new version of SPECIES does not use the .bash files from the previous version. Instead, the MOOG executable can be called from whatever directory you are working from. In order to do that, it is necessary to include in your `~/.bash` file the path to the MOOG directory. Include the following line:

```
export PATH="/full/path/to/MOOG:$PATH"
```

Then, in the terminal type `source ~/.bash_file`, where `~/.bash_file` is your .bash file.