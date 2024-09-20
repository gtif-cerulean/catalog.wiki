This is a specialized page for CIF Catalog based on the [original eodash-catalog wiki](https://github.com/eurodatacube/eodash-catalog/wiki). Please checkc it for more details on individual topics.

In this page we try to cover potential data sources and what options for integration can be explored independently.
Following sections cover different ways that data is provided.

## Data is provided as service

If the service is supported as described in the [Resource section](https://github.com/eurodatacube/eodash-catalog/wiki/Resource) a branch can be created in the [catalog repository](https://github.com/gtif-cerulean/catalog/) adding a new collection `.yaml` file as described in the wiki. Assets linked in the yaml file need to be added to the [assets repository](https://github.com/eurodatacube/eodash-assets).

As quick non extensive reference here is a list with examples yaml files:
* Dataset available through SentinelHub - [example](https://github.com/eurodatacube/eodash-catalog/blob/main/collections/N1_SO2.yaml)
* Dataset available through WMS (with time dimension) - [example](https://github.com/eurodatacube/eodash-catalog/blob/main/collections/N1_NO2_jaxa.yaml)
* Dataset available through VEDA (NASA) - [example for tiles](https://github.com/eurodatacube/eodash-catalog/blob/main/collections/NLK_lake_aral.yaml); [example for cogs](https://github.com/eurodatacube/eodash-catalog/blob/main/collections/N2_CO2_diff.yaml)
* Data available through XCube Server - [example](https://github.com/eurodatacube/eodash-catalog/blob/main/collections/ESDL_Hydrology_SM.yaml)
* Data available through Marine Copernicus Data Store - [example](https://github.com/gtif-cerulean/catalog/blob/main/collections/TOPAZ4_P1D_SITHICK.yaml)

## Data is provided raw
If the data is not provided through a service but is accessible publicly and is small or in cloud optimized format and allows cross origin requests, integration can potentially be done by EOX and can be discussed. If one of these points does not apply the data needs to be copied (potentially reprocessed) and hosted through a supported service. Afterwards it can be integrated as any other supported endpoint.

* Data available raw with a style - [example](https://github.com/gtif-cerulean/catalog/blob/main/collections/Polartep_DN_s1_morphed_demo.yaml) using [OpenLayers style expressions](https://openlayers.org/en/latest/apidoc/module-ol_expr_expression.html). [Sample style](https://github.com/eurodatacube/eodash-assets/blob/main/collections/test_assets/cog_style.json)
 

## Integration testing
In order to independently test data integration following steps can be done.
1. Create a branch in the [catalog repository](https://github.com/gtif-cerulean/catalog).
2. Create one or more new collection yamls or update existing ones.
3. Add the collection file names (without .yaml extension) to the [corresponding catalog definition](https://github.com/gtif-cerulean/catalog/tree/main/catalogs) under [list of contained collections](https://github.com/gtif-cerulean/catalog/blob/main/catalogs/cerulean.yaml#L8).
4. Make sure any referenced assets have been added to the [assets repository](https://github.com/eurodatacube/eodash-assets)
5. Create a pull request for the branch where the pull request description text has to be (a space separated list) of the filename(s) (without .yaml extension) for the collections to be tested. For example for [4D Greenland Meltmap](https://github.com/gtif-cerulean/catalog/blob/main/collections/4D_Greenland_Meltmap.yaml) and [TOPAZ4 Sea Ice Thickness](https://github.com/gtif-cerulean/catalog/blob/main/collections/TOPAZ4_P1D_SITHICK.yaml) it would be `4D_Greenland_Meltmap TOPAZ4_P1D_SITHICK`
6. Check the automatic action was triggered and runs through successfully (it is referenced in the pull request but can also be found in the [Actions](https://github.com/gtif-cerulean/catalog/actions) page.
7. Go to the polar dashboard instance where you want to test the integration and add `?catalog=pr-10` where 10 needs to be replaced by the number of the pull request. For example `https://gtif-cerulean.github.io/eodash-client/uc1dashboard/?catalog=pr-10`.
8. If all looks as expected request [@EOX](https://github.com/santilland) or [@David Arthurs](https://github.com/DavidArthurs) to merge the pull request

## Example workflow in [GitHub online editor](https://github.dev/gtif-cerulean/catalog)