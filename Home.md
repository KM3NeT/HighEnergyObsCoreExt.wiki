## Obscore standard

https://github.com/ivoa-std/ObsCore

<table>
<tr>
<th>Key</th>
<th>Description</th>
<th>Values</th>
<th>Example</th>
<th>Comment</th>
</tr>
<tr>
<td>obs_publisher_did/obs_id</td>
<td>Internal identifier</td>
<td>any string</td>
<td>ANT_2007_2022_DIFFUSE_1</td>
<td></td>
</tr>
<tr>
<td>dataproduct_type</td>
<td>Primary dataproduct type</td>
<td>event-bundle, event-list, response-function</td>
<td>event-bundle</td>
<td>each sub-product in event bundle is also listed separately, but no separate events</td>
</tr>
<tr>
<td>dataproduct_subtype</td>
<td>subtype for IRFs</td>
<td>aeff, psf, edisp, bkgrate</td>
<td></td>
<td></td>
</tr>
<tr>
<td>calib_level</td>
<td>Calibration level</td>
<td>2</td>
<td>2</td>
<td></td>
</tr>
<tr>
<td>access_url</td>
<td>File or Datalink service</td>
<td>IVOA product or https://opendata.km3net.de ...</td>
<td></td>
<td></td>
</tr>
<tr>
<td>access_format</td>
<td>MIME type or similar</td>
<td>

* bundle: application/x-votable+xml;content=datalink
* list: application/x-votable+xml
* irfs: x-fits-vodf
</td>
<td></td>
<td></td>
</tr>
<tr>
<td>s_ra/s_dec</td>
<td>Center of detector FOV</td>
<td>about -35, 300 for time integrated searches (ANTARES/KM3NeT)</td>
<td></td>
<td>roughly center of integrated FOV</td>
</tr>
<tr>
<td>s_fov</td>
<td>radius of FOV</td>
<td>about 140 deg for time integrated data sets</td>
<td></td>
<td></td>
</tr>
<tr>
<td>o_ucd</td>
<td>observational axis UCD: particle detection</td>
<td>instr.event</td>
<td></td>
<td>this is not well defined - should be mostly 'events'?</td>
</tr>
<tr>
<td>proposal_id</td>
<td></td>
<td>transnational access ID?</td>
<td></td>
<td>currently not relevant</td>
</tr>
<tr>
<td>t_exptime</td>
<td>exposure time</td>
<td></td>
<td></td>
<td>usually several years</td>
</tr>
<tr>
<td>access_estsize</td>
<td>Download size</td>
<td>in kB</td>
<td></td>
<td></td>
</tr>
<tr>
<td>s_region</td>
<td>Spatial coverage in more detail</td>
<td>tbd</td>
<td></td>
<td></td>
</tr>
<tr>
<td>s_resolution</td>
<td>spatial resolution in arcsec</td>
<td>e.g. 1800</td>
<td></td>
<td>order of 0.1-1 deg</td>
</tr>
<tr>
<td>t_min/t_max</td>
<td>time boundaries of observation in MJD</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>t_exptime</td>
<td>livetime in s</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td>t_resolution</td>
<td>minimum time interval between two events (s?)</td>
<td>0.00001?</td>
<td></td>
<td>

is at order of \< ms
</td>
</tr>
</table>

## Obscore HEIG extension

https://github.com/KM3NeT/HighEnergyObsCoreExt

| Key | Description | Values | Example | Comment |
|-----|-------------|--------|---------|---------|
| energy_min/energy_max | Energy boundaries in GeV (how to define magnitude?) | 100-100 000 000 |  | How is the magnitude of this entry defined (eV, MeV, GeV?) |
| ev_xel | number of events in list | int or -1 for irfs |  |  |
| t_intervals | observational time intervals | MOC, tbd. (currently not relevant) |  |  |
| obs_mode | significantly impact the structure and characteristics of the resulting observation datasets | ? |  | unclear |
| analysis_mode | processing impact | diffuse, pointsource, atmospheric |  | under which aspect the sample was analysed |
| event_type | filtering of signatures | track, shower, tau |  | filtering for specific event signatures |

## Unused keys

Keys without relevance in neutrino data

| Key | Comment |
|-----|---------|
| s_calib_status | no varying calibration |
| t_calib_status |  |
| em_calib_status |  |
| Observation axes |  |
| em_min/max | energy boundaries (electromagnet, in m) |
| em_res_power | electromagnetic |
| pol_states |  |
| tracking_type | extension gamma |
| scan_mode | extension gamma |
| pointing_mode | extension gamma |