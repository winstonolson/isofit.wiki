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
    
    >   - **measured\_radiance\_file**: The measured radiance at sensor.
    >     If a text file with the suffix '.txt', this is assumed to be a
    >     text file with two space-separated columns representing
    >     wavelength (in nm) and radiance (in uW nm-1 sr-1 cm-2)
    >     respectively. If the file does not end in '.txt', it is
    >     treated as an binary data cube of 4 byte floating point values
    >     in Band Interleaved by Line format. In the case of binary
    >     files, ISOFIT will determine dimensions based on an
    >     ENVI-format human readable ASCII header. The header file name
    >     is the same as the dataset, but with the suffix ".hdr"
    >     appended.
    >   - **reference\_reflectance\_file**: (optional) An independent
    >     measurement of reflectance at the surface used for
    >     visualization, error reporting, debugging and diagnosis. A
    >     text file with two space-separated columns representing
    >     wavelength (in nm) and surface reflectance respectively.
    >   - **obs\_file**: (optional) Observation geometric metadata. If a
    >     text file, a list of 12 values, one per line, indicating Path
    >     length (m), To-sensor azimuth (0 to 360 degrees cw from N),
    >     To-sensor zenith (0 to 90 degrees from zenith), To-sun azimuth
    >     (0 to 360 degrees cw from N), To-sun zenith (0 to 90 degrees
    >     from zenith), Solar phase, Slope, Aspect, Cosine(i), UTC Time,
    >     and Earth-sun distance (AU). If a binary file, an 11-channel
    >     Band Interleaved by Line format image containing the same
    >     quantities, with a detached human readable ENVI-format ASCII
    >     header. The header file name is the same as the dataset, but
    >     with the suffix ".hdr" appended.
    >   - **glt\_file**: (optional) Observation line, column metadata.
    >     This option is useful for associating spectra in a data cube
    >     with specific elements of a Focal Plane Array for instrument
    >     noise and radiometric models. If a text file, a list of 2
    >     values, one per line, indicating the column and row of the
    >     rectangular source image for a pushbroom instrument. If a
    >     binary file, a 2 channel Band Interleaved by Pixel format
    >     image containing the same quantities, with a detached human
    >     readable ENVI-format ASCII header. The header file name is the
    >     same as the dataset, but with the suffix ".hdr" appended.
    >   - **loc\_file**: (optional) Observation geographic metadata. If
    >     a text file, a list of 3 values, one per line, indicating the
    >     latitude, longitude, and elevation (in meters) of the
    >     corresponding location on the Earth's surface. If a binary
    >     file, a 3 channel binary data cube in Band Interleaved by
    >     Pixel format containing the same quantities, with a detached
    >     human readable ENVI-format ASCII header. The header file name
    >     is the same as the dataset, but with the suffix ".hdr"
    >     appended.