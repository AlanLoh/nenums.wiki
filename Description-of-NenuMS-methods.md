Here is a list of the main methods used in the package. They are sorted by Class:


***
XST.py
XST Class:
* _isXST():   Checks that self.xstfile is a proper XST observation
* _readXST():  Read XST fits file and fill the class attributes (headers, list of mini-arrays, frequencies, times and data)

***
MS.py
MS Class:
* createMS():   Performs the creation and filling of a Measurement Set.

***
utils/astro.py    # utility function for astrometry and positionning.
* nancay()   Create the astropy coordinates object corresponding to the Nançay station
* lightSpeed()   Return the light speed
* altaz2radec(az,alt,t)    Compute the (RA,DEC) coordinates from an (azimuth, elevation) at a specific time.

***
**utils/makeant.py**   # To produce the ANTENNA table in the Measurement Set data format.
depends on:  locationsSB2.dat   which contains antenna position of radiotelescope in ETRS X,Y,Z coordinates
requires:  Pyrap


***
**utils/ms.py**
* antTable(msname,miniarrays)    Create an ANTENNA table for a Measurement Set
        - **msname** : str Name of the Measurement Set
        - **miniarrays** : np.ndarray
            Mini-Arrays from a XST file (ext: 1, key: 'noMROn')

* emptyMS(msname, start, dt, bwidth, xstsbbands)     
Create an empty *Measurement Set* designed for NenuFAR XST observations. This function calls an external program `makems` which is a LOFAR soft.

Parameters
        ----------
        - **msname** : str
            Name of the Measurement Set
        - **start** : (str, Time)
            Beginning of the observation. XST cross-correlations are computed at the local zenith.
            It helps initializing the tracked RA / Dec.
        - **dt** : float
            Time step of the XST observation, in seconds
        - **bwidth** : float
            Spectral bandwidth in Hz
        - **sbpertime** : int
            Number of sub-bands per unit of time
        - **xstsbbands** : np.ndarray
            Sub-bands of a XST file (ext: 7, key: 'xstsubband')

* addInfos(msname, xstheader)
Add observation standard information to the Measurement Set. These infos are retrieved from the XST header.

Parameters
        ----------
        - **msname** : str
            Name of the Measurement Set
        - **xstheader** : fits.header
            XST file header (ext: 0)

* addFreq(msname, xstsbbands)
Fill the frequency / spectral windows columns of the MS

Parameters
        ----------
        - **msname** : str
            Name of the Measurement Set
        - **xstsbbands** : np.ndarray
            Sub-bands of a XST file (ext: 7, key: 'xstsubband')
* addTime(msname, xsttime):
Fill the TIME column of the MS based on XST times (in Julian Days)

Parameters
        ----------
        - **msname** : str
            Name of the Measurement Set
        - **xsttime** : np.ndarray
            Time array from a XST file (in JD)
* addDescId(msname, xstsbbands):
Fill the Data Description ID column of the MS based on XST subbands info 

Parameters
        ----------
        - **msname** : str
            Name of the Measurement Set
        - **xstsbbands** : np.ndarray

            Sub-bands of a XST file (ext: 7, key: 'xstsubband')

* addData(msname, builtma, xstdata):
Fill the DATA column of the MS based on XST cross-correlations

Parameters
        ----------
        - **msname** : str
            Name of the Measurement Set
        - **builtma** : np.ndarray
            Mini-Arrays on the field, from the XST file (ext: 1, key: 'noMR')
        - **xstdata** : np.ndarray
            Cross-correlations from the XST file (ext: 7, key: 'data')

* zenithUVW(msname):
Re-compute the UVW table of the Measurement Set. `emptyMS()` automatically creates a UVW table as if initial RA Dec (zenith at start) was tracked. However, XST are cross-correlations fixed at the local zenith. Therefore, the correct UVW table must be copied from the first time step.

Parameters
        ----------
        - **msname** : str
            Name of the Measurement Set

* rephaseData(msname, xsttime, ra_center, dec_center):
XST Cross-Correlations are phased at the local zenith. UVW are supposed to also be computed at the local zenith (`zenithUVW()`).bIn order to produce a tracking observation, this function recompute UVWband re-phase the visibilities towards a new phase center (`ra_center`, `dec_center`)

Parameters
        ----------
        - **msname** : str
            Name of the Measurement Set
        - **xsttime** : np.ndarray
            Time array from a XST file (in JD)
        - **ra_center** : float
            Right-Ascension of the tracked target (in radians)
        - **dec_center** : float
            Declination of the tracked target (in radians)

* addPointing(msname, ra_center, dec_center):
Add pointing informations to the MS

Parameters
        ----------
        - **msname** : str
            Name of the Measurement Set
        - **ra_center** : float
            Right-Ascension of the tracked target (in radians)
        - **dec_center** : float
            Declination of the tracked target (in radians)

* cleanDir(msname):
Remove unused sub-items created during the MS construction process

Parameters
        ----------
        - **msname** : str
            Name of the Measurement Set

* splitMS(msname, remove=False):
Split the MS by sub-bands, as LOFAR

Parameters
        ----------
        - **msname** : str
            Name of the Measurement Set
        - **remove** : bool, optional
            Remove the Measurement Set once it has correctly been split (default = False)

* updateHist(msname, message):
Keep track of the modifications. Store everything into the HISTORY table of the Measurment set

Parameters
        ----------
        - **msname** : str
            Name of the Measurement Set
        - **message** : str
            Message to be kept in HISTORY

* rotMatrix(ra, dec):
Compute a 3D rotation matrix
        
Parameters
        ----------
        - **ra** : float
            Right Ascension (in radians)
        - **dec** : float
            Declination (in radians)
Returns
        -------
        - **rot** : np.ndarray
            Rotation matrix
        - **w** : np.ndarray
            W vector

* isMS(msname):
Check that the MS exists

* checkAnt(miniarrays):
Check that all required Mini-Arrays are in the location file
        
Parameters
        ----------
        - **miniarrays** : np.ndarray
            Mini-Arrays from a XST file (ext: 1, key: 'noMROn')

* checkSum(msname):
Check that the sum of all auto-correlations imag( XY ) + imag( YX ) is 0. This method is completely independent from the way data are stored in the MS.

***
utils/progressbar.py  Display an eye-candy progress bar during the conversion.
