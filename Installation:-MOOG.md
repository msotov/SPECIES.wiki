\subsection{MOOG}\label{MOOG}

\noindent We use MOOG (\url{http://www.as.utexas.edu/~chris/moog.html}) in order to solve the local thermodynamic equation, for a set of parameters. A version of MOOG is included in SPECIES, from the February 2017 release. The version included in SPECIES does not require for {\it SM} to be installed (MOOGSILENT), and it is the one used in SPECIES. 
In order to install it, first delete all the .o files (executables), and modify the following files:

\begin{itemize}
\item Makefile.XXsilent, where XX is the type of machine you are using (ie. Makefile.rh64silent or Makefile.macdesksilent).

Change the compilers and path to the libraries:

\begin{lstlisting}
CC = cc
FC = gfortran -w

# the following lines point to some needed libraries
X11LIB = /usr/X11R6/lib
SMLIB = /Applications/scisoft/i386/Packages/sm/lib
AQLIB = /usr/local/scisoft/lib
\end{lstlisting}

If you don't have \textit{SM} installed, then ignore the paths to \verb+SMLIB+ and \verb+AQLIB+.

\item Moogsilent.f

Change the path of MOOG

\begin{lstlisting}
moogpath = '/path/to/the/MOOG/folder'
\end{lstlisting}

Change the type of machine (possible values are mac, pcl and uni)

\begin{lstlisting}
machine = "mac" 
\end{lstlisting}

\end{itemize}

Once that is changed, type: \verb+make -f Makefile.XXsilent+, where XX is the type of machine.

\subsubsection{Working with another version of MOOG}

If you want to use a version of MOOG different from the one included in SPECIES, then in order to use it you will have to modify some other files, and check if some quantities agree with the values in SPECIES.

\bigskip 
\textbf{Files in MOOG}
\bigskip

If you don't have \textit{SM} installed, you'll have to modify the following files in the MOOG directory:
\begin{itemize}
\item \verb+Abundplot.f+, \verb+Binplot.f+, \verb+Cogplot.f+, \verb+Defcolor.f+, \verb+Drawcurs.f+, \verb+Fluxplot.f+, \verb+Makeplot.f+, \verb+Pointcurs.f+, \verb+Specplot.f+

Copy them into other files with different names (ie. \verb+file_old.f+), and modify the originals so that they all look like:

\begin{lstlisting}{language=fortran}
      subroutine XXX
c*****************************************************
c     Description of the subroutine
c*****************************************************

      end
\end{lstlisting}
with \verb+XXX+ is the name of each subroutine mentioned above. If you have questions, check those files in the \verb+MOOG+ file included in SPECIES.

\item In \verb+Makefile.XXsilent+ (with XX the type of machine), reaching the end of the file, comment the line that says\\
 \verb+-L$(SMLIB) -lplotsub -ldevices -lutils -L$(AQLIB) -laquaterm+, so that it will look like:

\begin{lstlisting}{language=fortran}
MOOGSILENT:  $(OBJECTS);
	$(FC) $(OBJECTS) -o MOOGSILENT -L$(X11LIB) -lX11 \
#	-L$(SMLIB) -lplotsub -ldevices -lutils -L$(AQLIB) -laquaterm
\end{lstlisting}

\end{itemize}

\bigskip
\textbf{Files outside the MOOG directory}
\bigskip

\begin{itemize}
\item \verb+calc_params.py+: In the function \verb+runMOOG_ab+, close to the end of the file, check that the abundances being subtracted to each elements agree with the ones in \verb+Batom.f+, in the MOOG directory. The ones used are from Asplund et al. 2009. Currently, it looks like this:

\begin{lstlisting}
    ab_NaI = abund['ab']['NaI'] - 6.24
    ab_MgI = abund['ab']['MgI'] - 7.60
    ab_AlI = abund['ab']['AlI'] - 6.45
    ab_SiI = abund['ab']['SiI'] - 7.51
    ab_CaI = abund['ab']['CaI']- 6.34
    ab_TiI = abund['ab']['TiI']- 4.95
    ab_TiII = abund['ab']['TiII']- 4.95
    ab_CrI = abund['ab']['CrI'] - 5.64
    ab_MnI = abund['ab']['MnI'] - 5.43
    ab_FeI = abund['ab']['FeI'] - 7.50
    ab_FeII = abund['ab']['FeII'] - 7.50
    ab_NiI = abund['ab']['NiI'] - 6.22
    ab_CuI = abund['ab']['CuI'] - 4.19
    ab_ZnI = abund['ab']['ZnI'] - 4.56
\end{lstlisting}

\item \verb+calc_params.py+: In the function \verb+runMOOG+ (at line $\sim$ 200), check that the abundance being subtracted to Fe agrees with the abundance for iron in \verb+Batom.f+, in the MOOG directory. Currently, it looks like this:

\begin{lstlisting}
    ab = ab - 7.50
\end{lstlisting}

\item \verb+interpol_function.py+: Close to the end of the file, check that the value being added to the iron abundance agrees with the one being subtracted in the \verb+runMOOG+ function, included in \verb+calc_params.py+. Currently, it looks like this:

\begin{lstlisting}
    logefe = 7.50 + xmetal
\end{lstlisting}

\item Verify the path to the MOOG directory in the functions \verb+run_iteration+ and \verb+calc_ab+, both included in \verb+calc_params.py+, and in \verb+run_moo.bash+ and \verb+run_moog_ab.bash+. 

\end{itemize}

\bigskip
Finally, do not forget to copy \verb+abfind.par+ from the MOOG directory in SPECIES, to your new MOOG directory, with its latest release.
\bigskip

The distribution in the results might also vary from the ones presented in Soto et al. 2017, so be careful when applying any kind of correction from the paper into your new results. The benchmark values we used to calibrate our results might also change, therefore if you're not sure about how the results will change when using another MOOG version, send me an email and I'll try to hep. 

\subsubsection{Create the MOOGPATH}\label{moogpath}

This new version of SPECIES does not use the .bash files from the previous version. Instead, the MOOG executable can be called from whatever directory you are working from. In order to do that, it is necessary to include in your $\sim$/.bash file the path to the MOOG directory. In my case, that bash file is called $\sim$/.bash\_profile (Mac Desktop machine, for Linux should be something like .bash or .bashrc). Include the following line:

\begin{lstlisting}
	export PATH="/full/path/to/MOOG:$PATH"
\end{lstlisting} 

Then, in the terminal type \verb+source ~/.bash_file+, where \verb+~/.bash_file+ is your .bash file.