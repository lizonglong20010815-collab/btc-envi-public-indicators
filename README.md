# BTC registry-linked environmental indicator databases

Release 1.0.1, 3 December 2026. Three derived indicator tables support *Global environmental and human-activity factors and biliary tract cancer burden: an integrated study of multinational registries and multiscale biological evidence*.

Version 1.0.1 clarifies the actual JRC source-version switch in the documentation and source register. All numerical data tables are unchanged from version 1.0.0.

Each table contains 2,300 registry-years: 92 registries, 1993–2017. `id_code` and `year` form the unique key. The numerical fields were compared with the exact input tables used by the environmental analyses. The tables contain no cancer-case records, HDI source data, account identifiers or local file locations. `registry_dictionary.csv` identifies the geographical units. These are registry-linked research indicators, not complete global raster products or individual exposure measurements.

## Climate–crop indicators

ERA5-Land monthly temperature, precipitation and upper-soil water were combined at the native 0.1-degree information scale. The trapezoidal temperature component uses 12, 25, 32 and 42°C; precipitation and soil-water stress use reference values of 100 mm and 0.45, weighted 0.6 and 0.4. Monthly components are weighted by calendar days. Fixed SPAM 2020 v2r2 physical-area fractions provide maize, groundnut and sorghum weights; they do not reconstruct historical crop planting. Coastal and source-support assignments are explicitly retained in the accompanying origin, assignment-share and distance fields. These are climatic suitability/stress indicators, not measured mycotoxin concentrations. Parent crop data are subject to the MapSPAM non-commercial terms.

## Freshwater-aquaculture indicative-domain water

The primary value is annual JRC mapped water within the intersection of the fixed registry and IUCN F3.4 class-2 indicative domain, divided by the full fixed registry sampled area. Annual classes use GSW v1.4 for 1993–2015 and the official corrected GSW v1.5 YearlyHistory_2016_2021 asset for 2016–2017, exactly as in the extraction code. The numerator and denominator use the original 16-position area sampling. The original pond calculation did not apply the GSHHG coastal-class restriction used for the separate general-water indicator. No numerical temporal filling is applied to this released primary field. A mapped zero does not demonstrate absence of real water or farming. The domain is indicative; the field is not annual observed aquaculture area, farm activity, or verified freshwater salinity. Domain and observation-support fields accompany every value.

## Lake-bloom indicators

HydroLAKES geometry defines mapped lake fraction and a fixed area-probability point frame. Registry-year bloom burden combines mapped lake fraction with the sampled annual bloom-frequency estimate from Landsat 5, 7 and 8 clear observations. Completion and structural-zero flags are retained: no-mapped-lake years are distinct from sampled years and temporally completed years. `direct_point_fraction`, temporal interpolation counts, endpoint-extension counts and largest temporal gaps must accompany interpretation. The published bloom-frequency benchmark file that failed the original integrity check was not used to construct these values.

## Files and reuse

The three named CSVs contain the analysis values and supporting fields. `field_dictionary.csv` reports numerical units and missingness; `source_register.csv` records parents, versions and source links. Field names retain the analysis identifiers for exact correspondence with the reproducibility code. Missing values are empty CSV cells. Use the original flags rather than treating all completed values as direct observations. There is no raw HDI redistribution in this release. See `LICENSE_DATA.md` for component-specific terms; no blanket licence supersedes a parent licence.
