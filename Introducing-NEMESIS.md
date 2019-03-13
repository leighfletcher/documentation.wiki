# Overview

NEMESIS is the name of our suite of radiative transfer and spectral inversion software.  Some of the underlying forward model (e.g., the code that calculates the spectrum) dates back to the 1980s and is known as Radtrans.  The inverse model (which iteratively fits data)  was coded by Professor Patrick Irwin at Oxford in the 1990s/2000s, and is known as NEMESIS.  Full details can be accessed in the following paper:

[Irwin et al. (2008), JQSRT](http://dx.doi.org/10.1016/j.jqsrt.2007.11.006 )

Also see the manuals located in radtrancode/manuals.

In 2016 the NEMESIS software project moved from version control under SVN to version control under GIT.  As a new user, you may find that the code is already available to you, but these instructions are recorded here for any authorised users of the code.  

If you are an experienced NEMESIS user, follow the GITHUB instructions.  Otherwise, see below to simply copy across from our central repository and install.

## GITHUB Repository

https://gitlab.physics.ox.ac.uk/planetary/radtrancode 

This project is the development area for the Radtrans and Nemesis codes for radiative transfer calculations and retrievals, written in Oxford. If you are new to the system and want to check out the radtrancode repository onto your local system, please do the following steps:

First create a ‘key pair’ on your system:

To do this (Linux or OSX) type:
`ssh-keygen –t rsa`

It will default to writing to `~/.ssh/id_rsa`. If a key already exists it will ask if you want to overwrite this or make a new key pair somewhere else. It will then ask you for a passphrase. Please enter one to make the system more secure. The public part of the key is written (default) to `~/.ssh/id_rsa.pub`

Now log on to the physics gitlab system at https://gitlab.physics.ox.ac.uk (you’ll need to have authorised access via Oxford to do this). 

Click on the icon at top right to access ‘profile settings’. Go to ‘SSH keys’. Copy and paste the contents of to `~/.ssh/id_rsa.pub` into the box, give the key a title such as ‘Key on oxpln20’ and then click ‘add key’.

Download and initial setup:
* Now, on your system go to the directory where you want to put the radtrancode git repository (it is advised that you do this on your homespace), then type
* `git clone git@gitlab.physics.ox.ac.uk:planetary/radtrancode.git`
* You should now have the current git repository in your safe directory.
* Now on your system type the command: 
* `git config --global --list`
* If you don’t see something like:
* `user.name=User Name` {obviously your name here}
* `user.email=user@le.ac.uk` {obviously your email address here}
* then you should add them before checking anything in or out. To do this type:
* `git config --global user.name “User Name" `
* `git config --global user.email “user@le.ac.uk“`
* Also, if you want to change the default git editor from “vi” or “vim” type something like: 
* `git config --global core.editor “nano"`
* Finally, if you want the system to give you colour-coded git status messages (which do look quite pretty) type:
* `git config --global color.ui "auto"`

To update your copy with the latest version on github the command is:

`git pull origin` (updates the default branch master)

This has to be executed within the radtrancode directory.

To check in your updates to github you type 
`git push origin`

If you are a git 'master' you can push your copy of the master branch onto the repository. If you are a 'developer' you can only push branches with a different name. I can then choose to merge them with the master branch from within github.  Note that if you get weird arcane error messages when you try to 'push' it's probably because the repository has since changed and you need to type 'git pull origin' first to make sure everything is in sync.

# Directory Structure

The directories are:

* `frecipes/` Numerical recipes Fortran programs. A makefile is included.

* `raddata/` Reference spectral data for use by Radtrans/Nemesis, including CIA tables, solar/stellar reference spectra, gas continuum spectra, lineshape factors, SVP curves and last, but definitely not least, a list of the current planets defined, together with their mass and radius, etc.

* `radtran/` Main Radtrans directory, containing a number of sub-directories. Several executables are defined, including Radtrans itself and a number of line data and correlated-k processing programs. The subdirectory makefiles/ includes shell scripts for making  the libraries in one go and for making all the Radtrans executables. The makefiles for each sub-directory are also included.

* `nemesis/` The Nemesis subroutines and programs. The Nemesis programs are built upon the Radtrans libraries in radtran/ so these must be compiled first.

* `idl/` Useful IDL programs for reading and plotting Radtrans/Nemesis calculations.

* `manuals/` The Radtrans and Nemesis manuals.

* `FOVgreg/` Library of routines for defining MCS Field of View. Only needs compiling if you're going to run NemesisMCS or GenerateMCSspx.

 
# Compiling the Code
Note that you only need to follow these instructions if you will be using the NEMESIS code.

Full instructions for compiling the code yourself can be found here: `radtrancode/AACOMPILE.txt`

On Leicester’s ALICE and SPECTRE systems, I’ve found that compilation with gfortran (rather than intel) gives the best results.  

If you haven’t got access to GITHUB, then copy the code into your home directory first:
`cp -R /data/nemesis/radtrancode ~/`

The following should all be set up by the .bashrc file, and assumes that you have all the code in `$HOME/radtrancode`

`module load gcc `

`export RADSRC=$HOME/radtrancode/radtran`

`export SVN_EDITOR="nano"`

`export FCOMP="gfortran"`

`export STATIC_FLAG=""`

`export FCFLAGS1=""`

`export FCFLAGS1_FOVGREG="-ffree-form"`

`export FCFLAGS1="-g -fcheck=all -mcmodel=medium"`

`export CC='gcc'`


`export BIN=$HOME/bin/gfort`

`export OBJ=$HOME/obj/gfort`

`export LIB=$HOME/lib/gfort`

For the latter three directories, make sure that you have set up the directories in advance, 
e.g. `mkdir bin`
e.g. `mkdir bin/gfort`

There’s a particular variable called ISYS which sets record lengths for different flavours of Linux systems.  This is set in `$RADSRC/rtm_util/isys.f`, and need to be set to ISYS=4 for gfortran.

The code will look in the directory defined by `radtrancode/radtran/rtm_util/datarchive.f `
for the a whole load of reference files during a run. Hence, you need to update 
`datarchive.f` to point to the right place before compiling.  Look for the ‘tname’ variable and point it to your own copy of raddata.

To compile the whole code you need to follow the procedure:
* change directory to FOVgreg/ and type 'make lib'
* change directory to frecipes/ and type 'make lib'
* change directory to radtran/makefiles/ and type './makeradtranlib'
* change directory to nemesis/ and type 'make lib'
* change directory to radtran/makefiles/ and type './makeradtranbin'
* change directory to nemesis/ and type 'make bin'

Note 1: if you're not doing MCS calculations you can skip step 1.

Note 2: if you've already compiled the Fortran recipes library, you can
        skip step 2.

For additional debugging on MacOSX with gfortran try:

`setenv FCFLAGS1 "-O -finit-local-zero -m64 -fcheck=bounds -fcheck=mem -fbacktrace -Wconversion -mcmodel=medium"`

`setenv FCFLAGS1_FOVGREG "-O -ffree-form -finit-local-zero -m64 -fcheck=bounds -fcheck=mem -fbacktrace -Wconversion -mcmodel=medium"`

To find out whether you’re pointed at the correct version of NEMESIS, type:
	`> which Nemesis`

# Template Files for NEMESIS

NEMESIS requires a large number of input files before it can run successfully.  These are fully explained in the NEMESIS manual, but a series of templates have been set up as follows.  Copy the directories over, and type:
	`Nemesis < nemesis.nam > run.prc &`
...to execute.  Then check out the nemesis.mre file, which contains the spectral fit and the retrieved profiles.  The run.prc file contains cd r	information about the progress of the iteration, and a calculation of the chi-squared value, indicating goodness of fit.  Remember, only run NEMESIS on a compute node, and not a login node.

Play with the NEMESIS retrievals to develop an understanding of how the code works:
* Try increasing and decreasing the size of the a priori error on the temperature profile in tempapr.dat
* Try adding and removing forward modelling error in the fmerror.dat file
* Try editing the *spx file to reduce the uncertainty on the data or to cut out different regions of the spectrum.
* Try setting the number of iterations to zero in the nemesis.inp file to calculate a forward model rather than performing a full retrieval.
* Try setting the distribution of NH3, PH3 or CH4 to zero in the nemesis.ref file to see the resulting effect on the calculated spectrum.
* Try removing all cloud opacity by setting the column in aerosol.ref to zero.

The spectrum and retrieved profiles can be extracted from the output *mre file, which can be plotted using `idl/subroutines/zscanmre.pro`
Try plotting the profiles in the `nemesis.prf` file (these are the retrieved profiles at the end of the retrieval).

### Jupiter CIRS
Using data from the 2000 flyby of Jupiter by Cassini.  Cassini data must be downloaded via vanilla and processed via idl to produce the input *spx files. Examples of the codes used to manipulate CIRS data can be found in `/data/nemesis/idl/read_vanilla/`

### Jupiter VISIR
Using ground-based imaging data from the VLT/VISIR instrument.  These data are generated by stacking together cylindrical maps (cmap files) in various different ways to form crude spectra using `GB_make_spx.pro`.  Zonal average or square grids can be output from this code, and then used as inputs to NEMESIS.  

