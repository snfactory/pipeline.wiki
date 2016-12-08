This page tracks a rough mapping from the existing pipeline system to the new one. (Note that there are links to a password-protected page, http://snovae.in2p3.fr/snprod/doc/SNfCodeDoc.html that describes the existing pipeline steps in more detail.)

- [x] [Data transfer and summit cleaning](http://snovae.in2p3.fr/snprod/doc/SNfCodeDoc.html#data-transfer-and-summit-cleaning)  
      
      **Old:** (Includes `export_sync`, `hsi_import` and `"summit cleaning"`)

      **New:** we're pulling data from the CC rather than the summit, so we skip a lot of this. The scripts `snf-pull-raw-data` fetches a subset of data from CC, writing to the `/project` filesystem at NERSC. The scripts `snf-archive-raw-images` and `snf-archive-raw-logs` back that data up to the HPSS tape system.

- [x] [`snf_header`](http://snovae.in2p3.fr/snprod/doc/SNfCodeDoc.html#snf-header)

      **Old:** This step writes every keyword of every FITS file header (matching a certain pattern) to a `process_header` table in a Postgres database (user/host defined in `SnfDjangoMigr2.py`). Table columns are added as needed by the FITS header.

      **New:** The `snf-sync-db` script synchronizes *select* keywords of every FITS file to a `rawimages` table in a SQLite3 database on `/project/.../processing/db/images.db`.

- [ ] [`snf_db_make`](http://snovae.in2p3.fr/snprod/doc/SNfCodeDoc.html#snf-db-make)

      **Old:** `Meteo` and `FetchIAUC` get external weather and supernova metadata and do some data munging.  
      **New:** `snf-pull-raw-weather-and-iauc` fetches to `/project/.../raw/[weather,iauc]`; no data munging.

      **Old:** `SnfUpdate` reads log files for Run, Exposure, Pose information.     

- [ ] [`snf_db_fill`](http://snovae.in2p3.fr/snprod/doc/SNfCodeDoc.html#snf-db-fill)

- [ ] [`SyncTarget.py`](http://snovae.in2p3.fr/snprod/doc/SNfCodeDoc.html#synctarget-py)

- [ ] [`FlagRunKind.py`](http://snovae.in2p3.fr/snprod/doc/SNfCodeDoc.html#flagrunkind-py)

- [ ] [`plan_synthetic_arcs`](http://snovae.in2p3.fr/snprod/doc/SNfCodeDoc.html#plan-synthetic-arcs)

- [ ] [`plan_file_quality`](http://snovae.in2p3.fr/snprod/doc/SNfCodeDoc.html#plan-file-quality)

- [ ] [`plan_cube_generation`](http://snovae.in2p3.fr/snprod/doc/SNfCodeDoc.html#plan-cube-generation)

- [ ] [`plan_extract_star`](http://snovae.in2p3.fr/snprod/doc/SNfCodeDoc.html#plan-extract-star)

- [ ] [`plan_multi_standard`](http://snovae.in2p3.fr/snprod/doc/SNfCodeDoc.html#plan-multi-standard)

- [ ] [`plan_photometric_ratios` A](http://snovae.in2p3.fr/snprod/doc/SNfCodeDoc.html#plan-photometric-ratios-a)

- [ ] [`plan_photometric_ratios` B](http://snovae.in2p3.fr/snprod/doc/SNfCodeDoc.html#plan-photometric-ratios-b)

- [ ] [`tabphotometricity`](http://snovae.in2p3.fr/snprod/doc/SNfCodeDoc.html#tabphotometricity)

- [ ] [`plan_flux_solution`](http://snovae.in2p3.fr/snprod/doc/SNfCodeDoc.html#plan-flux-solution)

- [ ] [`plan_flux_calibration`](http://snovae.in2p3.fr/snprod/doc/SNfCodeDoc.html#plan-flux-calibration)

- [ ] [`plan_gs_psf`](http://snovae.in2p3.fr/snprod/doc/SNfCodeDoc.html#plan-gs-psf)

- [ ] [`plan_cubefit`](http://snovae.in2p3.fr/snprod/doc/SNfCodeDoc.html#plan-cubefit)

- [ ] [`plan_analyse_timeseries`](http://snovae.in2p3.fr/snprod/doc/SNfCodeDoc.html#plan-analyse-timeseries)

- [ ] [`study_flux_quality`](http://snovae.in2p3.fr/snprod/doc/SNfCodeDoc.html#study-flux-quality)

- [ ] [`update_idr_config`](http://snovae.in2p3.fr/snprod/doc/SNfCodeDoc.html#update-idr-config)

- [ ] [`build_idr`](http://snovae.in2p3.fr/snprod/doc/SNfCodeDoc.html#build-idr)
