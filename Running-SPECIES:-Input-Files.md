As mentioned previously, the input files needed to run SPECIES are a high resolution echelle spectra (.fits file) and a set of auxiliary files, which are not mandatory. 

## Input spectra

SPECIES currently accepts spectra from several instruments, mainly HARPS, FEROS, UVES, HIRES, AAT, CORALIE, and LCO-NRES. The files have to be placed in the `Spectra/` directory, and are explained as follow:

* **HARPS**: The HARPS spectra can be retrieved from the Phase 3 data retrieval in the ESO archive. SPECIES uses the s1d fits file, for the A fibre, and consist of the spectra from all the orders already combined. The file has to be called `starname_harps.fits`. It also accepts spectra reduced using the [ceres](https://github.com/rabrahm/ceres) pipeline. In those cases, the spectra will be divided by orders, which SPECIES will identify and treat the data accordingly (see the **FEROS** file handling).

* **FEROS**: The FEROS spectra can be retrieved from the Phase 3 data retrieval in the ESO archive, reduced by the ESO pipeline, or can be reduced data from other pipelines. The difference between both files is that, for the case of the data processed with the ESO pipeline, its format is very similar to the HARPS one, that is, all the orders are already combined. The spectra from other pipelines usually comes with each spectral order separated, in which case SPECIES will combine to create a 1D spectrum, which will be used to estimate the stellar RV and correct it to restframe. When combining the spectral orders, if two consecutive orders overlap in wavelength, then SPECIES will select the data from the red order (that is because the performance of FEROS improves in the red part of the spectrum, increasing the signal-to-noise of the data). The FEROS files has to be called `starname_feros.fits`.

* **UVES**: The UVES spectra can be retrieved from the Phase 3 data retrieval in the ESO archive. SPECIES will accept two versions of the data: the full spectrum combined (in which case the file has to be called `starname_uves.fits`), or with the red and blue parts separated. In the latter case, then SPECIES will take both files and combine the spectra. If there is overlap in wavelength between the red and blue parts, then SPECIES will select the data from the highest signal-to-noise (S/N) part. The files have to be called `starname_uves_red.fits` and `starname_uves_blue.fits`.

* **HIRES**: The HIRES spectra can be obtained from the [KOA data archive](http://www2.keck.hawaii.edu/koa/public/koa.php). The spectra has to be already reduced, and without the iodine cell. Before downloading the files, make sure that the spectra is present in most of the spectral orders. It is not necessary to include the calibration files. SPECIES will combine the spectra from the different spectral orders, taken the data with the highest signal to noise (S/N) for the case when the orders overlap. The resulting spectra will be placed in `Spectra/starname_hires.fits`. The folder with the files has to be called `starname_hires/`, and be placed in the `Spectra/` directory. 

* **Other instruments**: Spectra from other instruments can be handled by SPECIES, as long as it has been reduced already, and has good spectral coverage within the 5000-6500 A region. Make sure the data is in .fits format, and follows at least one of the following formats: 1) file data showing the flux array in 1D format, and with the header containing the information necessary to construct the wave array, or 2) the wave and flux arrays contained within the data section of the file. In the latter case, the data can be 1D or separated by spectral orders. If there're problems when processing the spectra (usually errors arising from the `Spectra.py`, `Instruments.py`, and/or `Ccf.py` modules), please contact me and I'll try to find the correct format to use. 

## Auxiliary files

These files contain additional information for SPECIES. They are described as follows:

* **file params**: This file contains information about the atmospheric parameters, as well as broadening, macroturbulence and rotational velocities. You can specify initial values for the parameters, and whether you want to keep that value uncharged through the computation of not. The file must have a header with the names of the columns, and each column has to be separated by spaces or tabs. They are as follow:

\begin{enumerate}
\item \verb+Starname+: \verb+Starname_inst+, with \verb+inst+ is the instrument used to obtain the spectra.
\item \verb+hold+: Name (or list of names) of the parameters you wish to hold to a certain value during the computation. The names have to be comma-limited and with no spaces in between. Accepted names are \verb+temperature+, \verb+metallicity+, \verb+pressure+, and \verb+velocity+.
\item \verb+T+: value for the temperature. If \verb+temperature+ is not in hold, then this will be taken as the initial value. If none if given, replace the number with \verb+no+.
\item\verb+ logg+: value for the surface gravity. If \verb+pressure+ is not in hold, then this will be taken as the initial value. If none if given, replace the number with \verb+no+.
\item \verb+met+: value for the metallicity. If \verb+metallicity+ is not in hold, then this will be taken as the initial value. If none if given, replace the number with \verb+no+.
\item \verb+micro+: value for the microturbulence velocity. If \verb+velocity+ is not in hold, then this will be taken as the initial value. If none if given, replace the number with \verb+no+.
\item \verb+broadening+: no longer used, replace with \verb+no+.
\item \verb+err_broad+: no longer used, replace with \verb+no+.
\item \verb+vsini+: value for the rotational velocity. If none is given, replace the number with \verb+no+.
\item \verb+err_vsini+: error for the rotational velocity. If none is given, replace the number with \verb+no+.
\item \verb+vmac+: value for the macroturbulence velocity. If none is given, replace the number with \verb+no+.
\item \verb+err_vmac+: error for the macroturbulence velocity. If none is given, replace the number with \verb+no+.
\end{enumerate}

For example:
\begin{lstlisting}
Starname    hold                     T       logg met    micro  broadening   err_broad    vsini   err_vsini  vmac  err_vmac 
HD55_harps  temperature,metallicity  4760.1  no   -0.72  1.123        no         no         1.38    0.44       2.33  0.54 
\end{lstlisting}


\item \textbf{file with boundaries}: File with the ranges accepted for the atmospheric parameters. The file must have a header with the names of the columns, and each column has to be separated by spaces or tabs. They are as follow:

\begin{enumerate}
\item \verb+Starname+: \verb+Starname_inst+, with \verb+inst+ is the instrument used to obtain the spectra.
\item \verb+temperature+: Minimum and maximum accepted values for the temperature, separated by commas. If none is given, replace it with \verb+no+.
\item \verb+metallicity+: Minimum and maximum accepted values for the metallicity, separated by commas. If none is given, replace it with \verb+no+.
\item \verb+gravity+: Minimum and maximum accepted values for the surface gravity, separated by commas. If none is given, replace it with \verb+no+.
\item \verb+velocity+: Minimum and maximum accepted values for the microturbulence velocity, separated by commas. If none is given, replace it with \verb+no+.
\end{enumerate}

For example:

\begin{lstlisting}
Starname  temperature  metallicity  gravity  velocity
NG021676  no           no           4.0,5.0  no
\end{lstlisting}

\item \textbf{file colors}: File with photometric information for each star. The file must have a header with the names of the columns, and each column has to be separated by spaces or tabs. They are as follow:

\begin{enumerate}
\item \verb+Starname+: Name of the star, without the instrument.
\item Apparent magnitudes: Magnitude in several bands for each star. If no magnitude is known, replace it with \verb+no+. Magnitudes are: $B$, $V$, $R$, $I$,  $J$, $H$, $K$, $B_t$, $V_t$, $b$, $y$.
\end{enumerate}

For example:

\begin{lstlisting}
Starname	B	V	R	I	J	H	K	Bt	Vt	b	y
star01	12.19	11.60	no	no	10.51	10.27	10.22	no	no	no	no
\end{lstlisting}

\item \textbf{file coords}: File with coordinates for each star, in \verb+deg+. The columns are \verb+Starname+, \verb+RA+, and \verb+DEC+, all separated by spaces or tabs. The file header must include the name of the columns.
\end{itemize}