In order to test if SPECIES was correctly installed, we have included one of the sun's spectra used in our paper. It's located in `Spectra/sun01_harps.fits`. The idea is to execute SPECIES using that spectra, and see if it runs smoothly, or if there was any error or missing file. Move to the SPECIES directory and type the following in your terminal:

```
python SPECIES.py -starlist sun01 -output sun01
```

If you don't encounter problems, then the files `output/{sun01.fits, sun01.dat, sun01_full.dat}` should have been created. They included the final results from SPECIES for that certain spectrum. A description of the input commands is described in the next section, and the files received and created by SPECIES are described in the next pages.

If you do encounter problems, please check if MOOG was correctly installed. In your terminal, you could type `MOOGSILENT` in the command line. If it recognizes the command, then MOOG is correctly installed. If you cannot solve your problem, please post it on the GitHub repository for SPECIES, or send an email to marisotov@gmail.com