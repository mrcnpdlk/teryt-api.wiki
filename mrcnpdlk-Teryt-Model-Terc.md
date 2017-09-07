mrcnpdlk\Teryt\Model\Terc
===============

Class Terc




* Class name: Terc
* Namespace: mrcnpdlk\Teryt\Model





Properties
----------


### $provinceId

    public string $provinceId

Dwuznakowy id wojewodztwa



* Visibility: **public**


### $districtId

    public string $districtId

Dwuznakowy id powiatu



* Visibility: **public**


### $communeId

    public string $communeId

dwuznakowy id gminy



* Visibility: **public**


### $communeTypeId

    public string $communeTypeId

Jednoznakowy id rodzaju gminy



* Visibility: **public**


### $tercId

    public integer $tercId

Identyfikator gminy wraz z RODZ



* Visibility: **public**


Methods
-------


### setTercId

    static mrcnpdlk\Teryt\Model\Terc::setTercId(integer|null $tercId)

Ustawienie tercId
Pozostałe pola są generowanie w locie



* Visibility: **public**
* This method is **static**.


#### Arguments
* $tercId **integer|null**



### setIds

    static mrcnpdlk\Teryt\Model\Terc::setIds(string $provinceId, string $districtId, string $communeId, string $communeTypeId)

Ustawienie idk-ów
tercId jest generowany w locie



* Visibility: **public**
* This method is **static**.


#### Arguments
* $provinceId **string**
* $districtId **string**
* $communeId **string**
* $communeTypeId **string**


