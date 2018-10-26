Here is a list of the main methods used in the package:
  * [XST Class](https://github.com/AlanLoh/nenums/wiki/Description-of-NenuMS-methods#xst-class)
      - [_isXST()](https://github.com/AlanLoh/nenums/wiki/Description-of-NenuMS-methods#isxst)
      - [_readXST()](https://github.com/AlanLoh/nenums/wiki/Description-of-NenuMS-methods##readxst)
  * [MS Class](#ms-class)
      - [createMS()](https://github.com/AlanLoh/nenums/wiki/Description-of-NenuMS-methods##createms)
  * [Astrometry utility functions](https://github.com/AlanLoh/nenums/wiki/Description-of-NenuMS-methods#astrometry-utility-functions)
      - [nancay()](https://github.com/AlanLoh/nenums/wiki/Description-of-NenuMS-methods#nancay)
      - [lightSpeed()](https://github.com/AlanLoh/nenums/wiki/Description-of-NenuMS-methods#lightspeed)
      - [altaz2radec(az,alt,t)](https://github.com/AlanLoh/nenums/wiki/Description-of-NenuMS-methods#altaz2radecazaltt)
  * [ANTENNA Table creation](https://github.com/AlanLoh/nenums/wiki/Description-of-NenuMS-methods#antenna-table-creation)
      - [MS table creation and management](https://github.com/AlanLoh/nenums/wiki/Description-of-NenuMS-methods#ms-table-creation-and-management)
      - [antTable(msname,miniarrays)](https://github.com/AlanLoh/nenums/wiki/Description-of-NenuMS-methods#anttable-msname-miniarrays-)
      - [emptyMS(msname, start, dt, bwidth, xstsbbands)](https://github.com/AlanLoh/nenums/wiki/Description-of-NenuMS-methods#emptyms-msname--start--dt--bwidth--xstsbbands-)
      - [addInfos(msname, xstheader)](https://github.com/AlanLoh/nenums/wiki/Description-of-NenuMS-methods#addinfos-msname--xstheader-)
      - [addFreq(msname, xstsbbands)](https://github.com/AlanLoh/nenums/wiki/Description-of-NenuMS-methods#addfreq-msname--xstsbbands-)
      - [addTime(msname, xsttime)](https://github.com/AlanLoh/nenums/wiki/Description-of-NenuMS-methods#addtime-msname--xsttime--)
      - [addDescId(msname, xstsbbands)](https://github.com/AlanLoh/nenums/wiki/Description-of-NenuMS-methods#adddescid-msname--xstsbbands--)
      - [addData(msname, builtma, xstdata)](https://github.com/AlanLoh/nenums/wiki/Description-of-NenuMS-methods#adddata-msname--builtma--xstdata--)
      - [zenithUVW(msname)](#zenithuvw-msname--)
      - [rephaseData(msname, xsttime, ra_center, dec_center):](#rephasedata-msname--xsttime--ra-center--dec-center--)
      - [addPointing(msname, ra_center, dec_center):](#addpointing-msname--ra-center--dec-center--)
      - [cleanDir(msname)](#cleandir-msname--)
      - [splitMS(msname, remove=False)](#splitms-msname--remove-false--)
      - [updateHist(msname, message)](#updatehist-msname--message--)
      - [rotMatrix(ra, dec)](#rotmatrix-ra--dec--)
      - [isMS(msname)](#isms-msname--)
      - [checkAnt(miniarrays)](#checkant-miniarrays--)
      - [checkSum(msname)](#checksum-msname--)
  * [utils/progressbar.py](#utils-progressbarpy)

***
## XST Class
File: XST.py
#### _isXST()
Checks that self.xstfile is a proper XST observation

#### _readXST()
Read XST fits file and fill the class attributes (headers, list of mini-arrays, frequencies, times and data)

***
## MS Class
File: MS.py
#### createMS()
Performs the creation and filling of a Measurement Set.

***
## Astrometry utility functions
File: utils/astro.py    
utility functions for astrometry and positionning.
#### nancay()   
Create the astropy coordinates object corresponding to the Nançay station.

#### lightSpeed()
Return the light speed

#### altaz2radec(az,alt,t)    
Compute the (RA,DEC) coordinates from an (azimuth, elevation) at a specific time.

- **az** : _float_ azimuth in degrees (North = 0, increasing eastward)
- **alt** : _float_ altitude (elevation) in degrees
- **t** : _str_ or _Time_ time at which to compute the corresponding RA Dec 
Returns
- **ra** : _float_ Right Ascension in radians
- **dec** : _float_ Declination in radians

***
## ANTENNA Table creation
File: Utils/makeant.py
Program used to produce the ANTENNA table in the Measurement Set data format.
depends on:  locationsSB2.dat   which contains antenna position of radiotelescope in ETRS X,Y,Z coordinates
requires:  Pyrap


***
# MS table creation and management
File: utils/ms.py
Contains all required methods to process a MS.

#### antTable(msname,miniarrays)
Create an ANTENNA table for a Measurement Set

- **msname** : _str_ Name of the Measurement Set
- **miniarrays** : _np.ndarray_ Mini-Arrays from a XST file (ext: 1, key: 'noMROn')

#### emptyMS(msname, start, dt, bwidth, xstsbbands)     
Create an empty *Measurement Set* designed for NenuFAR XST observations. This function calls an external program `makems` which is a LOFAR soft.

- **msname** : _str_  Name of the Measurement Set
- **start** : _(str, Time)_  Beginning of the observation. XST cross-correlations are computed at the local zenith. It helps initializing the tracked RA / Dec.
- **dt** : _float_ Time step of the XST observation, in seconds
- **bwidth** : _float_ Spectral bandwidth in Hz
- **sbpertime** : _int_ Number of sub-bands per unit of time
**xstsbbands** : _np.ndarray_ Sub-bands of a XST file (ext: 7, key: 'xstsubband')

#### addInfos(msname, xstheader)
Add observation standard information to the Measurement Set. These infos are retrieved from the XST header.

- **msname** : _str_ Name of the Measurement Set
- **xstheader** : _fits.header_ XST file header (ext: 0)

#### addFreq(msname, xstsbbands)
Fill the frequency / spectral windows columns of the MS

- **msname** : _str_ Name of the Measurement Set
- **xstsbbands** : _np.ndarray_ Sub-bands of a XST file (ext: 7, key: 'xstsubband')

#### addTime(msname, xsttime)
Fill the TIME column of the MS based on XST times (in Julian Days)

- **msname** : _str_ Name of the Measurement Set
- **xsttime** : _np.ndarray_ Time array from a XST file (in JD)

#### addDescId(msname, xstsbbands)
Fill the Data Description ID column of the MS based on XST subbands info 

- **msname** : _str_ Name of the Measurement Set
- **xstsbbands** : _np.ndarray_ Sub-bands of a XST file (ext: 7, key: 'xstsubband')

#### addData(msname, builtma, xstdata)
Fill the DATA column of the MS based on XST cross-correlations

- **msname** : _str_ Name of the Measurement Set
- **builtma** : _np.ndarray_ Mini-Arrays on the field, from the XST file (ext: 1, key: 'noMR')
- **xstdata** : _np.ndarray_ Cross-correlations from the XST file (ext: 7, key: 'data')

#### zenithUVW(msname)
Re-compute the UVW table of the Measurement Set. `emptyMS()` automatically creates a UVW table as if initial RA Dec (zenith at start) was tracked. However, XST are cross-correlations fixed at the local zenith. Therefore, the correct UVW table must be copied from the first time step.

- **msname** : _str_ Name of the Measurement Set

#### rephaseData(msname, xsttime, ra_center, dec_center)
XST Cross-Correlations are phased at the local zenith. UVW are supposed to also be computed at the local zenith (`zenithUVW()`).bIn order to produce a tracking observation, this function recompute UVWband re-phase the visibilities towards a new phase center (`ra_center`, `dec_center`)

- **msname** : _str_ Name of the Measurement Set
- **xsttime** : _np.ndarray_ Time array from a XST file (in JD)
- **ra_center** : _float_ Right-Ascension of the tracked target (in radians)
- **dec_center** : _float_ Declination of the tracked target (in radians)

#### addPointing(msname, ra_center, dec_center):
Add pointing informations to the MS

- **msname** : _str_ Name of the Measurement Set
- **ra_center** : _float_ Right-Ascension of the tracked target (in radians)
- **dec_center** : _float_ Declination of the tracked target (in radians)

#### cleanDir(msname)
Remove unused sub-items created during the MS construction process

- **msname** : _str_ Name of the Measurement Set

#### splitMS(msname, remove=False)
Split the MS by sub-bands, as LOFAR

- **msname** : _str_ Name of the Measurement Set
- **remove** : _bool, optional_ Remove the Measurement Set once it has correctly been split (default = False)

#### updateHist(msname, message)
Keep track of the modifications. Store everything into the HISTORY table of the Measurment set

- **msname** : _str_ Name of the Measurement Set
- **message** : _str_ Message to be kept in HISTORY

#### rotMatrix(ra, dec)
Compute a 3D rotation matrix
        
- **ra** : _float_ Right Ascension (in radians)
- **dec** : _float_ Declination (in radians)
Returns
- **rot** : _np.ndarray_ Rotation matrix
- **w** : _np.ndarray_ W vector

#### isMS(msname)
Check that the MS exists

#### checkAnt(miniarrays)
Check that all required Mini-Arrays are in the location file
        
- **miniarrays** : _np.ndarray_ Mini-Arrays from a XST file (ext: 1, key: 'noMROn')

#### checkSum(msname)
Check that the sum of all auto-correlations imag( XY ) + imag( YX ) is 0. This method is completely independent from the way data are stored in the MS.

***
## utils/progressbar.py
Display an eye-candy progress bar during the conversion.
