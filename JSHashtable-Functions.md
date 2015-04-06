Phenogrid uses hashtables for multiple collections of data.  However javascript does not have native hashtable functionality, so the library JSHashtable is used.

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

**modelDataHash** - Used for stored matches on the grid.  Key is the IDs of the matching phenotype and model

`[xID,yID],[b_IC,b_id,b_label,subsumer_IC,subsumer_id,subsumer_label,[value[0],value[1],value[2],value[3]]`


**xAxis/yAxis** - phenotypeListHash or modelListHash after being mapped to an axis

**filteredXAxis/filteredYAxis** - xAxis/yAxis after being filtered for what is displayed


**hpoCacheHash** - Used to store all loaded hpo relations for HPO expansion

`[ID],[active,edges[[obj,pred,sub]]]`

**hpoCacheLabels** - Used to store all loaded hpo labels for HPO expansion

`[ID],[label]`

**expandedHash** - Used in the expand genotype functionality
