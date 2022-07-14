# GEOS-5 Chemistry Transport Model User's Guide

#### Abstract

The Goddard Earth Observing System version 5 (GEOS-5) General Circulation Model (GCM) makes use of the 
Earth System Modeling Framework (ESMF) to enable model configurations with many functions. 
One of the options of the GEOS-5 GCM is the GEOS-5 Chemistry Transport Model (GEOS-5 CTM), 
which is an offline simulation of chemistry
and constituent transport driven by a specified meteorology and other model output fields. 
This document describes the basic components of the GEOS-5 CTM, and is a user's guide on to how to
obtain and run simulations on the NCCS `Discover` platform. 
In addition, we provide information on how to change the model configuration input files to meet users' needs.

## Background

The GEOS-5 Chemistry Transport Model (CTM) integrates one configurable CTM with options for running any chemistry module 
currently available within the GEOS-5 GCM code base.
It uses the GEOS-5 Earth System Modeling Framework (ESMF) infrastructure 
(MAPL, the `History` component and the `ExtData` component) and the GEOS-5 advection component (`AdvCore`)
to drive the GEOS-5 Chemistry component (that includes options for
the Global Modeling Initiative (GMI) [Logan et al., 2003], the Global Ozone Chemistry Aerosol Radiation and Transport (GOCART)
[Chin et al., 2000], GEOS-Chem [Bey et al., 2001], etc.).
Detailed information about the GEOS-5 CTM is available in [Kouatchou et al., 2015].

The main components of GEOS-5 CTM are:

- **AdvCore**: the transport component which source code is part of the GEOS-5 directory `@FVdycoreCubed_GridComp/`.
- **Chemistry**: the GEOS-5 Chemistry component which contains all the options for chemistry models available in GEOS-5 GCM, such as GOCART, GMI, GEOS-Chem, etc. The entire GEOS-5 `@GEOSchem\_GridComp/` defines this component.
- **Diffusion**: component where various diffusion methods are implemented.
- **Convection**: component where various convection methods are implemented.
- **GEOS-5 CTM Cinderella**: a component which primary role is to provide services to the other components. For instance, it will compute the courant numbers or derive variables needed for RAS calculations.
- **CTM Hist**: works along with the Cinderella component only to derive fields for HISTORY.

### Bibliography

[Bey et al., 2001] Bey, I., Jacob, D. J., M.Yantosca, R., Logan, J. A., Filed, B. D., Fiore, A. M., Li, Q., Liu, H. Y., Mickley, L. J., and Schiltz, M. G. (2001). Global modeling of tropospheric chemistry with assimilated meteorology: Model description and evaluation,. J. Geophys. Res., 106:23073–23095.

[Chin et al., 2000] Chin, M., Rood, R. B., Lin, S.-J., Muller, J., and Thompson, A. (2000). At- mospheric sulfur cycle simulated in the global model GOCART: model description and global properties. J. Geophys. Res., 105:24671–24687.

[Kouatchou et al., 2015] Kouatchou, J., A. Molod, J. E. Nielsen, B. Auer, W. Putman and T. Clune, GEOS-5 Chemistry Transport Model User’s Guide. GMAO Office Note No. 8 (Version 1.0), 26 pp, available from http://gmao.gsfc.nasa.gov/pubs/office_notes.

[Logan et al., 2003] Logan, J. A., Bergmann, D., Rodriguez, J., Chatfield, R., Considine, D., Wang, Y., Jacob, D., Prather, M., Rotman, D., and Cameron-Smith, P. (2003). Evaluation of tropo- spheric chemistry simulations for the Global Modeling Initiative (GMI). Geophysical Research Abstracts, 5.

