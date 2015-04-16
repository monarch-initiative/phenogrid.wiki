Phenogrid uses hashtables for multiple collections of data.  However javascript does not have native hashtable functionality, so the library JSHashtable is used.

## Why

In the original build of Phenogrid, in order to select a individual match or a row/column, you would need to iterate through all matches stored in the filteredModelData array.  This could sometimes mean going through 900 entries to just find 1-30 matches.  Instead by using the unique ID of the phenotype/model as the key, it allows us to get a direct match on an instant.  

Javascript does allow for associative arrays but does not when the key is an object.  So with the modelDataHash structure, which uses an object made up of both IDs as x/y coordinates, you use the ID of both the phenotype and model as the key.  For phenotypes and models, you use the ID as a key.  At this point the axis could just use an associative array, but for future implementation, when you have variants that share the same ID, you will need a second primary key value, such as an variant number, to separate the two

## Basic Library Documentation

The following are the JSHashtable functions used by Phenogrid.

### Constructors
`var Hashtable = new Hashtable();` is the default constructor used when the key is a standard object.

`var Hashtable = new Hashtable({hashCode: hashingFunction, equals: equalityFunction});` is the constructor used when the key is a custom made object.  For example, if the object has two primary keys that must match, you must have two additional functions for how to print the object as well as how to find determine if two objects are equal.

### Methods

`Hashtable.put(key,value);` is used to put a new value into the hashtable.  If there is a value with a matching key already in the hashtable, it will overwrite.

`value = Hashtable.get(key);` is used to pull a value from the hashtable, where it matches with the key.  If there is no match, it will return NULL.

`value = Hashtable.containsKey(key);` will determine if the hashtable contains the key and return a boolean value

`Hashtable.clear();` will empty the hashtable.

`Hashtable.entries();` will return an array, split into two objects. One is for all the keys and the other is the matching values.

Extra documentation on JSHashtable can be found here: http://www.timdown.co.uk/jshashtable/

## Phenogrid Hashtables

**phenotypeListHash** - Used for stored phenotypes on one of the axis.  Key is the ID

`[ID],[IC,count,label,pos,sum]`

**modelListHash** - Used for stored models on one of the axis.  Key is the ID

`[ID],[label,pos,rank,score,species,taxon,type]`

**cellDataHash** - Used for storing the data for the individual cells on the grid.  Key is the IDs of the matching phenotype and model

`[xID,yID],[b_IC,b_id,b_label,subsumer_IC,subsumer_id,subsumer_label,[value[0],value[1],value[2],value[3]]`


**xAxis/yAxis** - phenotypeListHash or modelListHash after being mapped to an axis (now contained in axisGroup)

**filteredXAxis/filteredYAxis** - xAxis/yAxis after being filtered for what is displayed.  The filter is based off a start and end point related to the 'pos' value.  So if you want to have the 10th-40th items displayed, it will store everything from xAxis with pos => 10 & pos < 40 into filteredXAxis


**hpoCacheHash** - Used to store all loaded hpo relations for HPO expansion

`[ID],[active,edges[[obj,pred,sub]]]`

**hpoCacheLabels** - Used to store all loaded hpo labels for HPO expansion

`[ID],[label]`

**expandedHash** - Used in the expand genotype functionality

`[ID],[expanded, genoTypes]`

## Phenogrid Hashtable Functions

**_setAxisValues** - Depending on Axis status, will set xAxis/yAxis with either phenotypeListHash or modelListHash

**_returnID** - Returns the position of an object based on the hashtable and position on axis sent

**_mergeHashEntries** - Returns a merged array of the results of an hashtables.entries() array

**_getSortedIDList** - Returns a sorted array of IDs from an hashtable based off hashtable length.  If first value has a position of 7, it will count the first value in the new array as starting at 7

**_getSortedIDListStrict** - Returns a sorted array of IDs from an hashtable based off hashtable length.  If first value has a position of 7, it will count the first value in the new array as starting at 0

**_updatePhenoPos** - Updates the position of a phenotype based on the passed ranking

**_setYPosHash** - Sets the ypos value for yAxis based on value passed to

**_updateSortVals** - Sets the count and sum values used for sorting phenotypeListHash

**_getCellData** - Returns the value from cellDataHash based on a specific point

**_getAxisData** - Returns the value from either xAxis/yAxis depending on what one is storing the key

**_getIDType** - Returns the type based on the key passed and what hashtable is storing it

**_filterHashTables** - Loads filteredModelData array based on what filteredXAxis/filteredYAxis contain and match on within modelDataHash

**_filterListHash** - Returns a filtered Hashtable based on hashtable passed to and within the start and end point provided

**_sortPhenotypeHash** - Sorts the phenotypeListHash based on selectedSort and the sort values attached to phenotypeListHash values

**_getMatchingModels** - Returns a full row or column of modelData values based on where one ID matches in cellDataHash

**_getHPO** - Loads HPO relationship information either from cache or API Call

**_loadData** - Initialization of majority of the hashtables

**_finishLoad/_finishOverviewLoad** - Loads the modelListHash

**_loadDataForModel** - Loads modelDataHash and phenotypeListHash