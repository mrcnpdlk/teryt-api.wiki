mrcnpdlk\Teryt\Helper
===============

Class Helper




* Class name: Helper
* Namespace: mrcnpdlk\Teryt







Methods
-------


### convertToBoolean

    boolean mrcnpdlk\Teryt\Helper::convertToBoolean($exclude)

Converting value to boolean



* Visibility: **public**
* This method is **static**.


#### Arguments
* $exclude **mixed**



### handleException

    \mrcnpdlk\Teryt\Exception|\mrcnpdlk\Teryt\Exception\Connection|\Exception mrcnpdlk\Teryt\Helper::handleException(\Exception $e)

Catching and managment of exceptions



* Visibility: **public**
* This method is **static**.


#### Arguments
* $e **Exception**



### getKeyValues

    array mrcnpdlk\Teryt\Helper::getKeyValues(array $tItems, string $sKey, boolean $asUnique)

Return unique property/key values from array of object/array



* Visibility: **public**
* This method is **static**.


#### Arguments
* $tItems **array**
* $sKey **string**
* $asUnique **boolean**



### getPropertyAsArray

    array mrcnpdlk\Teryt\Helper::getPropertyAsArray(\stdClass $oObject, string $sPropertyName)

Fixing Teryt API bug

If only one item exists in response, returned property is not a array but object type

* Visibility: **public**
* This method is **static**.


#### Arguments
* $oObject **stdClass**
* $sPropertyName **string**



### getPropertyAsObject

    mixed mrcnpdlk\Teryt\Helper::getPropertyAsObject(\stdClass $oObject, string $sPropertyName)

Fixing Teryt API bug

If only one item exists in response, returned property is not a array but object type

* Visibility: **public**
* This method is **static**.


#### Arguments
* $oObject **stdClass**
* $sPropertyName **string**


