mrcnpdlk\Teryt\ResponseModel\Territory\AbstractResponseModel
===============

Class AbstractResponseModel




* Class name: AbstractResponseModel
* Namespace: mrcnpdlk\Teryt\ResponseModel\Territory
* This is an **abstract** class





Properties
----------


### $provinceId

    public string $provinceId

Dwuznakowy symbol województwa



* Visibility: **public**


### $districtId

    public string $districtId

Dwuznakowy symbol powiatu



* Visibility: **public**


### $communeId

    public string $communeId

Dwuznakowy symbol gminy



* Visibility: **public**


### $communeTypeId

    public string $communeTypeId

Jednoznakowy symbol gminy



* Visibility: **public**


### $provinceName

    public string $provinceName

Nazwa województwa



* Visibility: **public**


### $districtName

    public string $districtName

Nazwa powiatu



* Visibility: **public**


### $communeName

    public string $communeName

Nazwa gminy



* Visibility: **public**


### $communeTypeName

    public string $communeTypeName

Nazwa rodzaju gminy



* Visibility: **public**


### $statusDate

    public string $statusDate

Określa datę katalogu dla wskazanego stanu w formacie YYYY-MM-DD



* Visibility: **public**


### $tercId

    public integer $tercId

Identyfikator gminy wraz z RODZ



* Visibility: **public**


Methods
-------


### __construct

    mixed mrcnpdlk\Teryt\ResponseModel\Territory\AbstractResponseModel::__construct(\stdClass|null $oData)

AbstractResponseModel constructor.



* Visibility: **public**


#### Arguments
* $oData **stdClass|null**



### expandData

    \mrcnpdlk\Teryt\ResponseModel\Territory\AbstractResponseModel mrcnpdlk\Teryt\ResponseModel\Territory\AbstractResponseModel::expandData()

Dociągnięcie informacji na pozostałe pola obiektu



* Visibility: **public**



