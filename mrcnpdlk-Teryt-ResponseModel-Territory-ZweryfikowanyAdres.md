mrcnpdlk\Teryt\ResponseModel\Territory\ZweryfikowanyAdres
===============

Class ZweryfikowanyAdres




* Class name: ZweryfikowanyAdres
* Namespace: mrcnpdlk\Teryt\ResponseModel\Territory
* Parent class: [mrcnpdlk\Teryt\ResponseModel\Territory\ZweryfikowanyAdresBezUlic](mrcnpdlk-Teryt-ResponseModel-Territory-ZweryfikowanyAdresBezUlic.md)





Properties
----------


### $streetName

    public string $streetName

Nazwa ulicy w pełnym brzemieniu



* Visibility: **public**


### $streetName_1

    public string $streetName_1

Część nazwy ulicy począwszy od słowa, które
decyduje o pozycji ulicy w układzie alfabetycznym, aż do końca nazwy



* Visibility: **public**


### $streetName_2

    public string $streetName_2

Pozostała część nazwy ulicy



* Visibility: **public**


### $streetId

    public string $streetId

Identyfikator ulicy



* Visibility: **public**


### $streetIdentityName

    public static $streetIdentityName

Nazwa cechy ulicy



* Visibility: **public**


### $cityName

    public string $cityName

Nazwa miejscowości



* Visibility: **public**


### $cityTypeName

    public string $cityTypeName

Nazwa rodzaju miejscowości



* Visibility: **public**


### $historicalCityType

    public string $historicalCityType

Poprzedni rodzaj miejscowości



* Visibility: **public**


### $cityId

    public string $cityId

7 znakowy identyfikator miejscowości



* Visibility: **public**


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
* This method is defined by [mrcnpdlk\Teryt\ResponseModel\Territory\AbstractResponseModel](mrcnpdlk-Teryt-ResponseModel-Territory-AbstractResponseModel.md)


#### Arguments
* $oData **stdClass|null**



### expandData

    \mrcnpdlk\Teryt\ResponseModel\Territory\AbstractResponseModel mrcnpdlk\Teryt\ResponseModel\Territory\AbstractResponseModel::expandData()

Dociągnięcie informacji na pozostałe pola obiektu



* Visibility: **public**
* This method is defined by [mrcnpdlk\Teryt\ResponseModel\Territory\AbstractResponseModel](mrcnpdlk-Teryt-ResponseModel-Territory-AbstractResponseModel.md)



