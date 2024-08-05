Fetching data from the ArcGIS Online API can be difficult because there are some formalities that are not obvious about which parameters are required.  Here is a fairly simple example with 6 parameters:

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

For instance, if you do not need to include a WHERE clause, you still HAVE TO add one like "1=1", or it will break.