This section presents a high-level introduction to the main ISOFIT
modules and utilities as well as a description of the file format used
to run the examples. The top level ISOFIT script is found in
isofit/isofit.py - it takes only a single argument, the path to a
configuration file. You can run it with the syntax:

``` sourceCode bash
python3 surfmodel.py <configuration_file.json>
```

## Explanation of Python Files

The main ISOFIT codebase is located in the top-level "isofit/"
directory. In this directory you will find the following:

  - isofit.py - Top level executable used to perform surface and
    atmosphere fitting on individual spectra or imaging spectroscopy
    data cubes.
  - inverse.py - Inversion via Rodgers et al. optimal estimation.
  - inverse\_mcmc.py - Markov Chain Monte Carlo samples from the
    posterior distribution.
  - forward.py - Forward model that calculates radiance at sensor from a
    state vector.
  - geometry.py - Geometry metadata for a single spectrum.
  - instrument.py - Instrument model including noise models.
  - [rt]()\*.py - Different radiative transfer options.
  - [surf]()\*.py - Different surface model options suitable for water
    and land spectra
  - common.py - Shared functions
  - sunposition.py - A third-party addition authored separately and
    included here for convenience (MIT License)

## ISOFIT Configuration Files

Each example spectrum requires a well-formatted JSON configuration file
in order to run properly. Several example configuration files have been
provided in the "examples/20171108\_Pasadena/configs". Below is an
explanation of the fields in each (field names are in bold). If the
"input" block is omitted, the system will run in simulation mode,
forward-propagating the initial state vector to calculate a radiance
prediction but not attempting to refine that state vector. Input and
output files are either binary data cubes in floating-point
representation, or as individual spectra as ASCII-format text files
(recognized by the suffix '.txt'). All filepaths are relative to the
configuration directory unless they begin with the root directory '/.'
They generally follow UNIX-like file path conventions.

  - **ISOFIT\_BASE**: Path to the root directory of the isofit
    installation
  - **input**: (optional) Information about the measurement.
    
    - **measured\_radiance\_file**: The measured radiance at sensor.
      If a text file with the suffix '.txt', this is assumed to be a
      text file with two space-separated columns representing
      wavelength (in nm) and radiance (in uW nm-1 sr-1 cm-2)
      respectively. If the file does not end in '.txt', it is
      treated as an binary data cube of 4 byte floating point values
      in Band Interleaved by Line format. In the case of binary
      files, ISOFIT will determine dimensions based on an
      ENVI-format human readable ASCII header. The header file name
      is the same as the dataset, but with the suffix ".hdr"
      appended.
    - **reference\_reflectance\_file**: (optional) An independent
      measurement of reflectance at the surface used for
      visualization, error reporting, debugging and diagnosis. A
      text file with two space-separated columns representing
      wavelength (in nm) and surface reflectance respectively.
    - **obs\_file**: (optional) Observation geometric metadata. If a
      text file, a list of 12 values, one per line, indicating Path
      length (m), To-sensor azimuth (0 to 360 degrees cw from N),
      To-sensor zenith (0 to 90 degrees from zenith), To-sun azimuth
      (0 to 360 degrees cw from N), To-sun zenith (0 to 90 degrees
      from zenith), Solar phase, Slope, Aspect, Cosine(i), UTC Time,
      and Earth-sun distance (AU). If a binary file, an 11-channel
      Band Interleaved by Line format image containing the same
      quantities, with a detached human readable ENVI-format ASCII
      header. The header file name is the same as the dataset, but
      with the suffix ".hdr" appended.
    - **glt\_file**: (optional) Observation line, column metadata.
      This option is useful for associating spectra in a data cube
      with specific elements of a Focal Plane Array for instrument
      noise and radiometric models. If a text file, a list of 2
      values, one per line, indicating the column and row of the
      rectangular source image for a pushbroom instrument. If a
      binary file, a 2 channel Band Interleaved by Pixel format
      image containing the same quantities, with a detached human
      readable ENVI-format ASCII header. The header file name is the
      same as the dataset, but with the suffix ".hdr" appended.
    - **loc\_file**: (optional) Observation geographic metadata. If
      a text file, a list of 3 values, one per line, indicating the
      latitude, longitude, and elevation (in meters) of the
      corresponding location on the Earth's surface. If a binary
      file, a 3 channel binary data cube in Band Interleaved by
      Pixel format containing the same quantities, with a detached
      human readable ENVI-format ASCII header. The header file name
      is the same as the dataset, but with the suffix ".hdr"
      appended.
  - **output**:
    
    - **estimated\_reflectance\_file**: (optional) Retrieved surface
      reflectance. In text mode, this is assumed to be an ASCII
      format file with two space-separated columns representing
      wavelength (in nm) and Lambertian-equivalent surface
      reflectance. If the input radiance is a binary file, this will
      also be a binary file of similar dimensions and formatting.
      Note that the reflectance does not include any specular or
      emissive component of the estimated reflectance, such as sun
      glint or (for example) burnging emissive energy from an active
      fire.
    - **algebraic\_inverse\_file**: (optional) The initial solution
      to surface reflectance, following similar formatting
      conventions to the estimated reflectance file. This initial
      guess solution is derived from an algebraic inverse of the
      radiance spectrum, based on atmosphere parameters derived from
      heuristics and properties of the radiance spectrum such as
      continuum-interpolated band ratios.
    - **modeled\_radiance\_file**: (optional) The model prediction
      of radiance at sensor, following the same formatting as the
      input radiance measurement. The difference between the two is
      the residual fitting error.
    - **data\_dump\_file**: (optional) A MATLAB-format file, which
      contiains a great deal of diagnostic data on the inversion
      solution near the final state, including the posterior
      uncerainties, partial derivatives of the error function, Clive
      Rodgers-esque "Averaging Kernels," et cetera.
    - **posterior\_errors\_file**: (optional) Posterior predicted
      uncertaintyat the retrieval location. In text mode, a single
      column ASCII-formatted file containing the marginal standard
      deviations, with one state vector element per line. For binary
      mode, a binary file with similar spatial dimensions as the
      input cube, but a number of channels equal to the state vector
      size and one marginal standard deviation per channel. If you
      desire the full covariance, use the matrix "S\_hat" embedded
      in the "data\_dump\_file" above.
    - **estimated\_state\_file**: (optional) Posterior predicted
      state vector. In text mode, a single column ASCII-formatted
      file containing one state vector element per line. For binary
      mode, a binary file with similar spatial dimensions as the
      input cube, but a number of channels equal to the state vector
      size and one state vector element per channel. Similar to the
      vector "x" embedded in the "data\_dump\_file" above.
    - **plot\_directory**: (optional) A path to a directory that, if
      specified, will fill with diagnostic images showing radiance
      fits and reflectance retrievals - one per iteration.

  - **forward\_model**: Parameters of the forward model.
    
    - **instrument**: Parameters of the instrument including the
      noise model.
      
      - **wavelength\_file**: Instrument spectral sampling. A
        three column space-delimited ASCII file, with columns
        containing channel number, channel center wavelength in
        microns, and Full Width at Half Maximum (FWHM) of the
        Gaussian spectral response function in microns,
        respectively. Currently only Gaussian response functions
        are supported.
      - **unknowns**: (optional) Unknown instrument parameters
        treated as random variables in the retrieval. Each
        sub-item in this dictionary is either a floating point
        value, in which case it represents the standard
        deviation of the unknown parameter that manifests as
        additional uniform radiance noise in every channel, or a
        filename, in which case it represents the path to a two
        column space separated ASCII text file. The text file is
        assumed to have two columns with the first representing
        wavelength and the second representing the standard
        deviation of the unknown parameter in that channel. The
        channels must match those in the wavelength file
        (above). Unknown parameters are handled as if they were
        additive noise in radiance.
      - **integrations**: Integer representing the number of
        integrations that contribute to this observation. The
        most typical imaging spectroscopy case is 1 for a
        spectrum drawn from a single image pixel, in which case
        the instrument noise model is applied directly. Multiple
        integrations are appropriate for spectra that are
        spatial or downtrack averages, and reduce the total
        noise by the square root of N.
      - **SNR**: (optional) The instrument signal to noise
        level, as a single integer. The configuration must
        specify either this value or a noise file (below)
        containing a complete noise model.
      - **noise\_file**: (optional) The instrument noise model in radiance
        units (uW nm-1 sr-1 cm-2). This can be either a MATLAB-format file
        (recognized by the ".mat" suffix) or a text file (recognized by
        the ".txt" suffix). Text files represent the signal-dependent
        uncertainty in radiance measurements due to photon noise, dark
        current, and read noise effects. The effects are taken to be
        independent in each channel. The file is formatted as a five
        column space-separated ASCII text file, with one row per
        instrument channel. The first column represents instrument
        wavelength in nanometers. The second, third, and fourth columns
        represent instrument noise model coefficients a, b, and c for that
        channel. These coefficients relate the observed radiance L to the
        noise-equivalent change in radiance NEdL via the expression: NEdL
        = (a \* sqrt(b+L) + c). NEdL is a standard deviation. The fourth
        column represents the Root Mean Squared Error of the model itself,
        based on the fit to calibration data. The fourth column is a
        helpful diagnostic, but ISOFIT ignores it. If the noise file is a
        MATLAB file, it represents the noise as covariances across
        channels, calculated independently for in each column of a
        pushbroom instrument. It contains three fields: "bands", the
        number of instrument bands, "columns", the number of pushbroom
        columns, and "covariances", a three-dimensional array of
        covariances sized \[columns x bands x bands\].

    - **surface**: (optional) Constant surface, one of several surface
      model options.
        
      - **surface\_file**: The basic surface model represents the
        Lambertian-equivalent Hemispherical Directed Reflectance
        Function (HRDF) as a single spectrum, with no free
        parameters (i.e. no surface parameters in the state vector).
        This is useful for simulations with the "simulation mode"
        described above, or for retrieving atmospheric parameters
        over a known surface. A two-column space delimited ASCII
        text file with columns representing wavelength (in
        nanometers) and reflectance.

    - **multicomponent\_surface**: (optional) A surface model composed
        of one or more multivariate Gaussian components. The reflectance
        measurement for each channel is a separate element in the surface
        state vector, so there is one free parameter in the retrieval
        associated with each instrument channel. For more information on
        the multicomponent surface option, see the chapter on surfmodel.py
        below - this is the utility we use to generate the model. In
        brief, it represents the surface prior as a collection of
        multivariate Gaussian means and covariance matrices. During each
        retrieval iteration, it selects the component closest to the
        current state to serve as the prior.
        
      - **surface\_file**: The file containing surface model
      information. We construct these models using the utility
      "surfmodel.py", described below.