ArcGIS datasets can be queried just by the data, or by using spatial features and spatial queries.  The bad news is that the API system is NOT well documented, and not very intuitive; it can be difficult because there are some formalities that are not obvious about which parameters are required.  It usually takes a lot of frustrating trial-and-error to write an API call correctly.  Here is a fairly simple non-spatial example with 6 parameters:

    const url = `//services.arcgis.com/fLeGjb7u4uXqeF9q/ArcGIS/rest/services/RTT_SUMMARY/FeatureServer/0/query`;
              
    const theWhereClause = "(((ADDRESS_LOW >= " + address_low + " AND ADDRESS_LOW <= " + addressCeil + ")"
              + " OR (ADDRESS_LOW >= " + address_floor + " AND ADDRESS_LOW <= " + addressCeil + " AND ADDRESS_HIGH >= " + address_remainder + " ))"
              + " AND STREET_NAME = '" + geocode.street_name
              + "' AND STREET_SUFFIX = '" + geocode.street_suffix
              + "' AND (MOD(ADDRESS_LOW,2) = MOD( " + address_low + ",2))";

    const params = {
      where: theWhereClause,
      outFields: "DOCUMENT_ID, DISPLAY_DATE, DOCUMENT_TYPE, GRANTORS, GRANTEES, UNIT_NUM, MATCHED_REGMAP, REG_MAP_ID",
      returnDistinctValues: 'true',
      returnGeometry: 'false',
      f: 'json',
      sqlFormat: 'standard',
    }

    const response = await axios(url, { params });

One of the issues that you trip up on a lot is that even if you do not need to include a WHERE clause, you still HAVE TO add one like "1=1", or the call will break.  You can use a dataset's service page for help writing a query.  Go to a service page such as

    [https://services.arcgis.com/fLeGjb7u4uXqeF9q/ArcGIS/rest/services/RTT_SUMMARY/FeatureServer/0](https://vue3-app-images.s3.amazonaws.com/vue3-atlas/arcgisOnline_query_01.png)

<img src="https://vue3-app-images.s3.amazonaws.com/vue3-atlas/arcgisOnline_query_01.png" alt="atlas-intro" width="650"/>

