With your PLACE package installed, running a scan is easy.

From the command line, the `scan` program can be run anywhere.  

```scan --help``` will list all of the options available for acquisition.

Then execute the scan by defining all of your desired options, and click enter! For example:
```bash 
scan --n testing --scan 1D --s1 rot --sr 10M --tm 400 --ch A --av 200 --i1 0 --d1 10 --f1 360 --rv polytec --dd VD-09 --rg 5mm --comments='This scan will run a 1D rotation scan taking 200 averaged measurements every 10 degrees. It will record 400us each trace with a sampling rate of 10MS/s.  The Polytec vibrometer receiver is used with decoder VD-09 and a range of 5mm/s/V. Happy scanning.'
```
NOTE: ```scan``` must often be run as ```sudo``` to access the communication ports, like RS-232.