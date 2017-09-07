# mrcnpdlk/teryt-api

## Table of Contents

* [Api](#api)
    * [CzyZalogowany](#czyzalogowany)
    * [PobierzListeWojewodztw](#pobierzlistewojewodztw)
    * [PobierzListePowiatow](#pobierzlistepowiatow)
    * [PobierzListeGmin](#pobierzlistegmin)
    * [PobierzGminyiPowDlaWoj](#pobierzgminyipowdlawoj)
    * [PobierzListeUlicDlaMiejscowosci](#pobierzlisteulicdlamiejscowosci)
    * [PobierzListeMiejscowosciWGminie](#pobierzlistemiejscowosciwgminie)
    * [PobierzListeMiejscowosciWRodzajuGminy](#pobierzlistemiejscowosciwrodzajugminy)
    * [PobierzSlownikRodzajowJednostek](#pobierzslownikrodzajowjednostek)
    * [PobierzSlownikRodzajowSIMC](#pobierzslownikrodzajowsimc)
    * [PobierzSlownikCechULIC](#pobierzslownikcechulic)
    * [WeryfikujAdresDlaMiejscowosci](#weryfikujadresdlamiejscowosci)
    * [WeryfikujAdresDlaMiejscowosciAdresowy](#weryfikujadresdlamiejscowosciadresowy)
    * [WeryfikujAdresWmiejscowosci](#weryfikujadreswmiejscowosci)
    * [WeryfikujAdresWmiejscowosciAdresowy](#weryfikujadreswmiejscowosciadresowy)
    * [WeryfikujAdresDlaUlic](#weryfikujadresdlaulic)
    * [WeryfikujAdresDlaUlicAdresowy](#weryfikujadresdlaulicadresowy)
    * [WyszukajJPT](#wyszukajjpt)
    * [WyszukajMiejscowosc](#wyszukajmiejscowosc)
    * [WyszukajMiejscowoscWJPT](#wyszukajmiejscowoscwjpt)
    * [WyszukajUlice](#wyszukajulice)
    * [WyszukajJednostkeWRejestrze](#wyszukajjednostkewrejestrze)
    * [WyszukajMiejscowoscWRejestrze](#wyszukajmiejscowoscwrejestrze)
    * [WyszukajUliceWRejestrze](#wyszukajulicewrejestrze)
* [City](#city)
    * [__construct](#__construct)
    * [find](#find)
* [Client](#client)
    * [create](#create)
    * [getInstance](#getinstance)
    * [setTerytConfig](#setterytconfig)
    * [setLogger](#setlogger)
    * [setCacheInstance](#setcacheinstance)
    * [request](#request)
* [Commune](#commune)
    * [__construct](#__construct-1)
    * [find](#find-1)
* [Connection](#connection)
* [District](#district)
    * [__construct](#__construct-2)
    * [find](#find-2)
* [Exception](#exception)
* [Helper](#helper)
    * [convertToBoolean](#converttoboolean)
    * [handleException](#handleexception)
    * [getKeyValues](#getkeyvalues)
    * [getPropertyAsArray](#getpropertyasarray)
    * [getPropertyAsObject](#getpropertyasobject)
* [InvalidArgument](#invalidargument)
* [JednostkaNomenklaturyNTS](#jednostkanomenklaturynts)
    * [__construct](#__construct-3)
    * [expandData](#expanddata)
    * [create](#create-1)
* [JednostkaPodzialuTerytorialnego](#jednostkapodzialuterytorialnego)
    * [__construct](#__construct-4)
    * [expandData](#expanddata-1)
    * [create](#create-2)
* [JednostkaTerytorialna](#jednostkaterytorialna)
    * [__construct](#__construct-5)
    * [expandData](#expanddata-2)
    * [create](#create-3)
* [Logger](#logger)
    * [create](#create-4)
    * [debug](#debug)
    * [getLogger](#getlogger)
    * [getInstance](#getinstance-1)
* [Miejscowosc](#miejscowosc)
    * [__construct](#__construct-6)
    * [expandData](#expanddata-3)
    * [create](#create-5)
* [NotFound](#notfound)
* [NotImplemented](#notimplemented)
* [Province](#province)
    * [__construct](#__construct-7)
    * [find](#find-3)
    * [searchDistricts](#searchdistricts)
* [Request](#request-1)
* [Response](#response)
* [RodzajMiejscowosci](#rodzajmiejscowosci)
    * [create](#create-6)
* [Terc](#terc)
    * [setTercId](#settercid)
    * [setIds](#setids)
* [TerytSoapClient](#terytsoapclient)
    * [addUserToken](#addusertoken)
    * [__doRequest](#__dorequest)
* [Ulica](#ulica)
    * [__construct](#__construct-8)
    * [expandData](#expanddata-4)
    * [create](#create-7)
* [UlicaDrzewo](#ulicadrzewo)
    * [__construct](#__construct-9)
    * [expandData](#expanddata-5)
    * [create](#create-8)
* [WSASoap](#wsasoap)
    * [__construct](#__construct-10)
    * [addAction](#addaction)
    * [getDoc](#getdoc)
* [WyszukanaMiejscowosc](#wyszukanamiejscowosc)
    * [__construct](#__construct-11)
    * [expandData](#expanddata-6)
    * [create](#create-9)
* [WyszukanaUlica](#wyszukanaulica)
    * [__construct](#__construct-12)
    * [expandData](#expanddata-7)
    * [create](#create-10)
* [ZweryfikowanyAdres](#zweryfikowanyadres)
    * [__construct](#__construct-13)
    * [expandData](#expanddata-8)
    * [create](#create-11)
* [ZweryfikowanyAdresBezUlic](#zweryfikowanyadresbezulic)
    * [__construct](#__construct-14)
    * [expandData](#expanddata-9)
    * [create](#create-12)

## Api

Class Api



* Full name: \mrcnpdlk\Teryt\Api


### CzyZalogowany

Sprawdzenie czy użytkownik jest zalogowany

```php
Api::CzyZalogowany(  ): boolean
```



* This method is **static**.



---

### PobierzListeWojewodztw

Lista województw

```php
Api::PobierzListeWojewodztw(  ): array&lt;mixed,\mrcnpdlk\Teryt\ResponseModel\Territory\JednostkaTerytorialna&gt;
```



* This method is **static**.



---

### PobierzListePowiatow

Pobieranie listy powiatów dla danego województwa

```php
Api::PobierzListePowiatow( string $provinceId ): array&lt;mixed,\mrcnpdlk\Teryt\ResponseModel\Territory\JednostkaTerytorialna&gt;
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$provinceId` | **string** |  |




---

### PobierzListeGmin

Lista gmin we wskazanym powiecie

```php
Api::PobierzListeGmin( string $provinceId, string $districtId ): array&lt;mixed,\mrcnpdlk\Teryt\ResponseModel\Territory\JednostkaTerytorialna&gt;
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$provinceId` | **string** |  |
| `$districtId` | **string** |  |




---

### PobierzGminyiPowDlaWoj

Lista powiatów i gmin we wskazanym województwie

```php
Api::PobierzGminyiPowDlaWoj( string $provinceId ): array&lt;mixed,\mrcnpdlk\Teryt\ResponseModel\Territory\JednostkaTerytorialna&gt;
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$provinceId` | **string** |  |




---

### PobierzListeUlicDlaMiejscowosci

Lista ulic we wskazanej miejscowości

```php
Api::PobierzListeUlicDlaMiejscowosci( integer $tercId, string $cityId, boolean $asAddres = false ): array&lt;mixed,\mrcnpdlk\Teryt\ResponseModel\Territory\UlicaDrzewo&gt;
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$tercId` | **integer** |  |
| `$cityId` | **string** |  |
| `$asAddres` | **boolean** |  |




---

### PobierzListeMiejscowosciWGminie

Lista miejscowości znajdujących się we wskazanej gminie.

```php
Api::PobierzListeMiejscowosciWGminie( string $provinceName, string $districtName, string $communeName ): array&lt;mixed,\mrcnpdlk\Teryt\ResponseModel\Territory\Miejscowosc&gt;
```

Wyszukiwanie odbywa się z uwzględnieniem nazw

* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$provinceName` | **string** |  |
| `$districtName` | **string** |  |
| `$communeName` | **string** |  |




---

### PobierzListeMiejscowosciWRodzajuGminy

Lista miejscowości znajdujących się we wskazanej gminie.

```php
Api::PobierzListeMiejscowosciWRodzajuGminy( integer $tercId ): array&lt;mixed,\mrcnpdlk\Teryt\ResponseModel\Territory\Miejscowosc&gt;
```

Wyszukiwanie odbywa się z uwzględnieniem symboli

* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$tercId` | **integer** |  |




---

### PobierzSlownikRodzajowJednostek

Zwraca listę rodzajów jednostek

```php
Api::PobierzSlownikRodzajowJednostek(  ): array&lt;mixed,string&gt;
```



* This method is **static**.



---

### PobierzSlownikRodzajowSIMC

Zwraca listę rodzajów miejscowości

```php
Api::PobierzSlownikRodzajowSIMC(  ): array&lt;mixed,\mrcnpdlk\Teryt\ResponseModel\Dictionary\RodzajMiejscowosci&gt;
```



* This method is **static**.



---

### PobierzSlownikCechULIC

Zwraca listę cech obiektów z katalogu ulic

```php
Api::PobierzSlownikCechULIC(  ): array&lt;mixed,string&gt;
```



* This method is **static**.



---

### WeryfikujAdresDlaMiejscowosci

Weryfikuje istnienie wskazanego obiektu w bazie TERYT do poziomu
miejscowości. Weryfikacja odbywa się za pomoca identyfikatorów

```php
Api::WeryfikujAdresDlaMiejscowosci( string $cityId ): \mrcnpdlk\Teryt\ResponseModel\Territory\ZweryfikowanyAdresBezUlic
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$cityId` | **string** |  |




---

### WeryfikujAdresDlaMiejscowosciAdresowy

Weryfikuje istnienie wskazanego obiektu w bazie TERYT,w wersji
adresowej rejestru do poziomu miejscowości. Weryfikacja odbywa się za pomoca identyfikatorów

```php
Api::WeryfikujAdresDlaMiejscowosciAdresowy( string $cityId ): \mrcnpdlk\Teryt\ResponseModel\Territory\ZweryfikowanyAdresBezUlic
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$cityId` | **string** |  |




---

### WeryfikujAdresWmiejscowosci

Weryfikuje istnienie wskazanego obiektu w bazie TERYT do poziomu
miejscowości. Weryfikacja odbywa się za pomoca nazw

```php
Api::WeryfikujAdresWmiejscowosci( string $provinceName, string $districtName, string $communeName, string $cityName, string|null $cityTypeName = null )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$provinceName` | **string** |  |
| `$districtName` | **string** |  |
| `$communeName` | **string** |  |
| `$cityName` | **string** |  |
| `$cityTypeName` | **string&#124;null** |  |




---

### WeryfikujAdresWmiejscowosciAdresowy

Weryfikuje istnienie wskazanego obiektu w bazie TERYT w wersji adresowej do poziomu
miejscowości. Weryfikacja odbywa się za pomoca nazw

```php
Api::WeryfikujAdresWmiejscowosciAdresowy( string $provinceName, string $districtName, string $communeName, string $cityName, string|null $cityTypeName = null )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$provinceName` | **string** |  |
| `$districtName` | **string** |  |
| `$communeName` | **string** |  |
| `$cityName` | **string** |  |
| `$cityTypeName` | **string&#124;null** |  |




---

### WeryfikujAdresDlaUlic

Weryfikuje istnienie wskazanego obiektu w bazie
TERYT do poziomu ulic.Weryfikacja odbywa się za pomoca nazw

```php
Api::WeryfikujAdresDlaUlic( string $cityId, string $streetId ): \mrcnpdlk\Teryt\ResponseModel\Territory\ZweryfikowanyAdres
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$cityId` | **string** |  |
| `$streetId` | **string** |  |




---

### WeryfikujAdresDlaUlicAdresowy

Weryfikuje istnienie wskazanego obiektu w bazie
TERYT do poziomu ulic w wersji adresowej. Weryfikacja odbywa się za pomoca nazw

```php
Api::WeryfikujAdresDlaUlicAdresowy( string $cityId, string $streetId ): \mrcnpdlk\Teryt\ResponseModel\Territory\ZweryfikowanyAdres
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$cityId` | **string** |  |
| `$streetId` | **string** |  |




---

### WyszukajJPT

Zwraca listę znalezionych jednostek w katalagu TERC

```php
Api::WyszukajJPT( string $name ): mixed
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string** |  |




---

### WyszukajMiejscowosc

Zwaraca listę znalezionych miejscowości w katalogu SIMC.

```php
Api::WyszukajMiejscowosc( string|null $cityName = null, string|null $cityId = null ): array&lt;mixed,\mrcnpdlk\Teryt\ResponseModel\Territory\Miejscowosc&gt;
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$cityName` | **string&#124;null** |  |
| `$cityId` | **string&#124;null** |  |




---

### WyszukajMiejscowoscWJPT

Zwaraca listę znalezionych miejscowości we wskazanej
jednostce podziału terytorialnego

```php
Api::WyszukajMiejscowoscWJPT( string $provinceName, string $districtName, string $communeName, string $cityName, string $cityId )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$provinceName` | **string** |  |
| `$districtName` | **string** |  |
| `$communeName` | **string** |  |
| `$cityName` | **string** |  |
| `$cityId` | **string** |  |




---

### WyszukajUlice

Wyszukuje wskazaną ulicę w katalogu ULIC. Wyszukiwanie
odbywa się za pomoca nazw

```php
Api::WyszukajUlice( string|null $streetName = null, string|null $streetIdentityName = null, string|null $cityName = null ): array&lt;mixed,\mrcnpdlk\Teryt\ResponseModel\Territory\Ulica&gt;
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$streetName` | **string&#124;null** |  |
| `$streetIdentityName` | **string&#124;null** |  |
| `$cityName` | **string&#124;null** |  |




---

### WyszukajJednostkeWRejestrze

Zwraca listę znalezionych jednostek w katalagu TERC

```php
Api::WyszukajJednostkeWRejestrze( string|null $name = null, string|null $category = null, array&lt;mixed,string&gt; $tSimc = array(), array&lt;mixed,string&gt; $tTerc = array() ): array&lt;mixed,\mrcnpdlk\Teryt\ResponseModel\Territory\JednostkaPodzialuTerytorialnego&gt;
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string&#124;null** | zawiera nazwę wyszukiwanej jednostki |
| `$category` | **string&#124;null** | określa kategorię wyszukiwanych jednostek |
| `$tSimc` | **array<mixed,string>** | lista identyfikatorów SIMC (cityId) |
| `$tTerc` | **array<mixed,string>** | lista identyfikatorów TERC (tercId) |




---

### WyszukajMiejscowoscWRejestrze

Zwaraca listę znalezionych miejscowości we wskazanej
jednostcepodziału terytorialnego

```php
Api::WyszukajMiejscowoscWRejestrze( string|null $name = null, string|null $cityId = null, array $tSimc = array(), array $tTerc = array(), string $cityTypeName = \mrcnpdlk\Teryt\Api::SEARCH_CITY_TYPE_ALL ): array&lt;mixed,\mrcnpdlk\Teryt\ResponseModel\Territory\WyszukanaMiejscowosc&gt;
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string&#124;null** |  |
| `$cityId` | **string&#124;null** |  |
| `$tSimc` | **array** |  |
| `$tTerc` | **array** |  |
| `$cityTypeName` | **string** |  |




---

### WyszukajUliceWRejestrze

Wyszukuje wskazaną ulicę w katalogu ULIC

```php
Api::WyszukajUliceWRejestrze( string|null $name = null, string $identityName = &#039;ul.&#039;, string|null $streetId = null, array $tSimc = array(), array $tTerc = array() ): array&lt;mixed,\mrcnpdlk\Teryt\ResponseModel\Territory\WyszukanaUlica&gt;
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$name` | **string&#124;null** |  |
| `$identityName` | **string** |  |
| `$streetId` | **string&#124;null** |  |
| `$tSimc` | **array** |  |
| `$tTerc` | **array** |  |




---

## City

Class City



* Full name: \mrcnpdlk\Teryt\Model\City


### __construct

City constructor.

```php
City::__construct( string $id )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$id` | **string** | 7-znakowy symbol miejscowosci |




---

### find

Pobranie instancji klasy City

```php
City::find( string $id ): static
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$id` | **string** |  |




---

## Client

Class Client



* Full name: \mrcnpdlk\Teryt\Client


### create

Create class instance if not exists

```php
Client::create(  ): \mrcnpdlk\Teryt\Client
```



* This method is **static**.



---

### getInstance

Get class instance

```php
Client::getInstance(  ): \mrcnpdlk\Teryt\Client
```



* This method is **static**.

**Return Value:**

Instancja klasy



---

### setTerytConfig

Set Teryt configuration parameters

```php
Client::setTerytConfig( array $tConfig = array() ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$tConfig` | **array** |  |




---

### setLogger

Set Logger handler

```php
Client::setLogger( \Psr\Log\LoggerInterface|null $oLogger = null ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$oLogger` | **\Psr\Log\LoggerInterface&#124;null** |  |




---

### setCacheInstance

Set Cache handler

```php
Client::setCacheInstance( \phpFastCache\Core\Pool\ExtendedCacheItemPoolInterface|null $oCache = null ): $this
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$oCache` | **\phpFastCache\Core\Pool\ExtendedCacheItemPoolInterface&#124;null** |  |



**See Also:**

* \phpFastCache\CacheManager::setDefaultConfig(); * https://packagist.org/packages/phpfastcache/phpfastcache - Documentation od Phpfastcache

---

### request

Making request to Teryt WS1 API

```php
Client::request( string $method, array $args = array() ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$method` | **string** | Methid name |
| `$args` | **array** | Parameters |




---

## Commune

Class Commune



* Full name: \mrcnpdlk\Teryt\Model\Commune


### __construct

Commune constructor.

```php
Commune::__construct( string $id )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$id` | **string** | 6 lub 7-znakowy symbol gminy |




---

### find

Zwrócenie instancji klasy Commune

```php
Commune::find( string $id ): static
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$id` | **string** |  |




---

## Connection

Class Connection



* Full name: \mrcnpdlk\Teryt\Exception\Connection
* Parent class: \mrcnpdlk\Teryt\Exception


## District

Class District



* Full name: \mrcnpdlk\Teryt\Model\District


### __construct

District constructor.

```php
District::__construct( string $id )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$id` | **string** | 4-znakowy symbol powiatu |




---

### find

Pobranie instancji klasy District

```php
District::find( string $id ): static
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$id` | **string** |  |




---

## Exception

Class Exception



* Full name: \mrcnpdlk\Teryt\Exception
* Parent class: 


## Helper

Class Helper



* Full name: \mrcnpdlk\Teryt\Helper


### convertToBoolean

Converting value to boolean

```php
Helper::convertToBoolean(  $exclude ): boolean
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$exclude` | **** |  |




---

### handleException

Catching and managment of exceptions

```php
Helper::handleException( \Exception $e ): \mrcnpdlk\Teryt\Exception|\mrcnpdlk\Teryt\Exception\Connection|\Exception
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$e` | **\Exception** |  |




---

### getKeyValues

Return unique property/key values from array of object/array

```php
Helper::getKeyValues( array $tItems, string $sKey, boolean $asUnique = true ): array
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$tItems` | **array** |  |
| `$sKey` | **string** |  |
| `$asUnique` | **boolean** |  |




---

### getPropertyAsArray

Fixing Teryt API bug

```php
Helper::getPropertyAsArray( \stdClass $oObject, string $sPropertyName ): array
```

If only one item exists in response, returned property is not a array but object type

* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$oObject` | **\stdClass** |  |
| `$sPropertyName` | **string** |  |




---

### getPropertyAsObject

Fixing Teryt API bug

```php
Helper::getPropertyAsObject( \stdClass $oObject, string $sPropertyName ): mixed
```

If only one item exists in response, returned property is not a array but object type

* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$oObject` | **\stdClass** |  |
| `$sPropertyName` | **string** |  |




---

## InvalidArgument

Class InvalidArgument



* Full name: \mrcnpdlk\Teryt\Exception\InvalidArgument
* Parent class: \mrcnpdlk\Teryt\Exception


## JednostkaNomenklaturyNTS

Class JednostkaNomenklaturyNTS



* Full name: \mrcnpdlk\Teryt\ResponseModel\Territory\JednostkaNomenklaturyNTS
* Parent class: \mrcnpdlk\Teryt\ResponseModel\Territory\AbstractResponseModel


### __construct

AbstractResponseModel constructor.

```php
JednostkaNomenklaturyNTS::__construct( \stdClass|null $oData = null )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$oData` | **\stdClass&#124;null** |  |




---

### expandData

Dociągnięcie informacji na pozostałe pola obiektu

```php
JednostkaNomenklaturyNTS::expandData(  ): $this
```







---

### create

Create class instance

```php
JednostkaNomenklaturyNTS::create( \stdClass|null $oData = null ): static
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$oData` | **\stdClass&#124;null** |  |




---

## JednostkaPodzialuTerytorialnego

Class JednostkaPodzialuTerytorialnego



* Full name: \mrcnpdlk\Teryt\ResponseModel\Territory\JednostkaPodzialuTerytorialnego
* Parent class: \mrcnpdlk\Teryt\ResponseModel\Territory\AbstractResponseModel


### __construct

JednostkaPodzialuTerytorialnego constructor.

```php
JednostkaPodzialuTerytorialnego::__construct( \stdClass $oData )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$oData` | **\stdClass** | Obiekt zwrócony z TerytWS1 |




---

### expandData

Dociągnięcie informacji na pozostałe pola obiektu

```php
JednostkaPodzialuTerytorialnego::expandData(  ): $this
```







---

### create

Create class instance

```php
JednostkaPodzialuTerytorialnego::create( \stdClass|null $oData = null ): static
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$oData` | **\stdClass&#124;null** |  |




---

## JednostkaTerytorialna

Class JednostkaTerytorialna



* Full name: \mrcnpdlk\Teryt\ResponseModel\Territory\JednostkaTerytorialna
* Parent class: \mrcnpdlk\Teryt\ResponseModel\Territory\AbstractResponseModel


### __construct

JednostkaTerytorialna constructor.

```php
JednostkaTerytorialna::__construct( \stdClass $oData )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$oData` | **\stdClass** | Obiekt zwrócony z TerytWS1 |




---

### expandData

Dociągnięcie informacji na pozostałe pola obiektu

```php
JednostkaTerytorialna::expandData(  ): $this
```







---

### create

Create class instance

```php
JednostkaTerytorialna::create( \stdClass|null $oData = null ): static
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$oData` | **\stdClass&#124;null** |  |




---

## Logger

Class Logger



* Full name: \mrcnpdlk\Teryt\Logger


### create

Retur Logger class instance

```php
Logger::create( \Psr\Log\LoggerInterface|null $oLogger = null ): \mrcnpdlk\Teryt\Logger
```

If not exists create it

* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$oLogger` | **\Psr\Log\LoggerInterface&#124;null** |  |




---

### debug

Debug item

```php
Logger::debug(  $message, array $context = array() )
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$message` | **** |  |
| `$context` | **array** |  |




---

### getLogger

Get external logger handler

```php
Logger::getLogger(  ): null|\Psr\Log\LoggerInterface
```







---

### getInstance

Retur Logger class instance

```php
Logger::getInstance(  ): \mrcnpdlk\Teryt\Logger
```



* This method is **static**.



---

## Miejscowosc

Class Miejscowosc



* Full name: \mrcnpdlk\Teryt\ResponseModel\Territory\Miejscowosc
* Parent class: \mrcnpdlk\Teryt\ResponseModel\Territory\AbstractResponseModel


### __construct

Miejscowosc constructor.

```php
Miejscowosc::__construct( \stdClass|null $oData = null )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$oData` | **\stdClass&#124;null** | Obiekt zwrócony z TerytWS1 |




---

### expandData

Dociągnięcie informacji na pozostałe pola obiektu

```php
Miejscowosc::expandData(  ): $this
```







---

### create

Create class instance

```php
Miejscowosc::create( \stdClass|null $oData = null ): static
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$oData` | **\stdClass&#124;null** |  |




---

## NotFound

Class NotFound



* Full name: \mrcnpdlk\Teryt\Exception\NotFound
* Parent class: \mrcnpdlk\Teryt\Exception


## NotImplemented

Class NotImplemented



* Full name: \mrcnpdlk\Teryt\Exception\NotImplemented
* Parent class: \mrcnpdlk\Teryt\Exception


## Province

Class Province



* Full name: \mrcnpdlk\Teryt\Model\Province


### __construct

Province constructor.

```php
Province::__construct( string $id )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$id` | **string** | Dwuznakowy symbol województwa |




---

### find

Utworzenie instancko klasy Province

```php
Province::find( string $id ): \mrcnpdlk\Teryt\Model\Province
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$id` | **string** | Dwuznakowy symbol województwa |




---

### searchDistricts

Pełnokontekstowe wyszukiwanie powiatów w województwie

```php
Province::searchDistricts( string|null $phrase = null ): array&lt;mixed,\mrcnpdlk\Teryt\Model\District&gt;
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$phrase` | **string&#124;null** | Szukana fraza, gdy NULL zwraca wszystkie powiaty w województwie |




---

## Request

Class Request



* Full name: \mrcnpdlk\Teryt\Exception\Request
* Parent class: \mrcnpdlk\Teryt\Exception


## Response

Class Response



* Full name: \mrcnpdlk\Teryt\Exception\Response
* Parent class: \mrcnpdlk\Teryt\Exception


## RodzajMiejscowosci

Class RodzajMiejscowosci



* Full name: \mrcnpdlk\Teryt\ResponseModel\Dictionary\RodzajMiejscowosci


### create

Utworzenie instancji klasy RodzajMiejscowosci

```php
RodzajMiejscowosci::create( \stdClass $oData ): static
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$oData` | **\stdClass** | Obiekt zwrócony z TerytWS1 |




---

## Terc

Class Terc



* Full name: \mrcnpdlk\Teryt\Model\Terc


### setTercId

Ustawienie tercId
Pozostałe pola są generowanie w locie

```php
Terc::setTercId( integer|null $tercId = null ): static
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$tercId` | **integer&#124;null** |  |




---

### setIds

Ustawienie idk-ów
tercId jest generowany w locie

```php
Terc::setIds( string $provinceId, string $districtId, string $communeId, string $communeTypeId ): static
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$provinceId` | **string** |  |
| `$districtId` | **string** |  |
| `$communeId` | **string** |  |
| `$communeTypeId` | **string** |  |




---

## TerytSoapClient





* Full name: \mrcnpdlk\Teryt\TerytSoapClient
* Parent class: 


### addUserToken



```php
TerytSoapClient::addUserToken( string $username, string $password, boolean $digest = false )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$username` | **string** |  |
| `$password` | **string** |  |
| `$digest` | **boolean** |  |




---

### __doRequest



```php
TerytSoapClient::__doRequest( string $request, string $location, string $action, integer $version, integer $one_way ): string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$request` | **string** |  |
| `$location` | **string** |  |
| `$action` | **string** |  |
| `$version` | **integer** |  |
| `$one_way` | **integer** |  |




---

## Ulica

Class Ulica



* Full name: \mrcnpdlk\Teryt\ResponseModel\Territory\Ulica
* Parent class: \mrcnpdlk\Teryt\ResponseModel\Territory\AbstractResponseModel


### __construct

Ulica constructor.

```php
Ulica::__construct( \stdClass|null $oData = null )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$oData` | **\stdClass&#124;null** | Obiekt zwrócony z TerytWS1 |




---

### expandData

Dociągnięcie informacji na pozostałe pola obiektu

```php
Ulica::expandData(  ): $this
```







---

### create

Create class instance

```php
Ulica::create( \stdClass|null $oData = null ): static
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$oData` | **\stdClass&#124;null** |  |




---

## UlicaDrzewo

Class UlicaDrzewo



* Full name: \mrcnpdlk\Teryt\ResponseModel\Territory\UlicaDrzewo
* Parent class: \mrcnpdlk\Teryt\ResponseModel\Territory\Ulica


### __construct

UlicaDrzewo constructor.

```php
UlicaDrzewo::__construct( \stdClass $oData )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$oData` | **\stdClass** | Obiekt zwrócony z TerytWS1 |




---

### expandData

Dociągnięcie informacji na pozostałe pola obiektu

```php
UlicaDrzewo::expandData(  ): $this
```







---

### create

Create class instance

```php
UlicaDrzewo::create( \stdClass|null $oData = null ): static
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$oData` | **\stdClass&#124;null** |  |




---

## WSASoap





* Full name: \mrcnpdlk\Teryt\WSASoap

**See Also:**

* https://github.com/robrichards/wse-php/issues/31 

### __construct



```php
WSASoap::__construct( \DOMDocument $doc )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$doc` | **\DOMDocument** |  |




---

### addAction



```php
WSASoap::addAction(  $action )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$action` | **** |  |




---

### getDoc



```php
WSASoap::getDoc(  )
```







---

## WyszukanaMiejscowosc

Class WyszukanaMiejscowosc



* Full name: \mrcnpdlk\Teryt\ResponseModel\Territory\WyszukanaMiejscowosc
* Parent class: \mrcnpdlk\Teryt\ResponseModel\Territory\Miejscowosc


### __construct

WyszukanaMiejscowosc constructor.

```php
WyszukanaMiejscowosc::__construct( \stdClass $oData )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$oData` | **\stdClass** | Obiekt zwrócony z TerytWS1 |




---

### expandData

Dociągnięcie informacji na pozostałe pola obiektu

```php
WyszukanaMiejscowosc::expandData(  ): $this
```







---

### create

Create class instance

```php
WyszukanaMiejscowosc::create( \stdClass|null $oData = null ): static
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$oData` | **\stdClass&#124;null** |  |




---

## WyszukanaUlica

Class WyszukanaUlica



* Full name: \mrcnpdlk\Teryt\ResponseModel\Territory\WyszukanaUlica
* Parent class: \mrcnpdlk\Teryt\ResponseModel\Territory\Ulica


### __construct

WyszukanaUlica constructor.

```php
WyszukanaUlica::__construct( \stdClass|null $oData = null )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$oData` | **\stdClass&#124;null** | Obiekt zwrócony z TerytWS1 |




---

### expandData

Dociągnięcie informacji na pozostałe pola obiektu

```php
WyszukanaUlica::expandData(  ): $this
```







---

### create

Create class instance

```php
WyszukanaUlica::create( \stdClass|null $oData = null ): static
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$oData` | **\stdClass&#124;null** |  |




---

## ZweryfikowanyAdres

Class ZweryfikowanyAdres



* Full name: \mrcnpdlk\Teryt\ResponseModel\Territory\ZweryfikowanyAdres
* Parent class: \mrcnpdlk\Teryt\ResponseModel\Territory\ZweryfikowanyAdresBezUlic


### __construct

ZweryfikowanyAdres constructor.

```php
ZweryfikowanyAdres::__construct( \stdClass $oData )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$oData` | **\stdClass** | Obiekt zwrócony z TerytWS1 |




---

### expandData

Dociągnięcie informacji na pozostałe pola obiektu

```php
ZweryfikowanyAdres::expandData(  ): $this
```







---

### create

Create class instance

```php
ZweryfikowanyAdres::create( \stdClass|null $oData = null ): static
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$oData` | **\stdClass&#124;null** |  |




---

## ZweryfikowanyAdresBezUlic

Class ZweryfikowanyAdresBezUlic



* Full name: \mrcnpdlk\Teryt\ResponseModel\Territory\ZweryfikowanyAdresBezUlic
* Parent class: \mrcnpdlk\Teryt\ResponseModel\Territory\AbstractResponseModel


### __construct

ZweryfikowanyAdresBezUlic constructor.

```php
ZweryfikowanyAdresBezUlic::__construct( \stdClass $oData )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$oData` | **\stdClass** | Obiekt zwrócony z TerytWS1 |




---

### expandData

Dociągnięcie informacji na pozostałe pola obiektu

```php
ZweryfikowanyAdresBezUlic::expandData(  ): $this
```







---

### create

Create class instance

```php
ZweryfikowanyAdresBezUlic::create( \stdClass|null $oData = null ): static
```



* This method is **static**.
**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$oData` | **\stdClass&#124;null** |  |




---



--------
> This document was automatically generated from source code comments on 2017-09-07 using [phpDocumentor](http://www.phpdoc.org/) and [cvuorinen/phpdoc-markdown-public](https://github.com/cvuorinen/phpdoc-markdown-public)
