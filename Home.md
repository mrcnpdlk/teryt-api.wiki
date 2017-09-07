mrcnpdlk\Teryt\Api
===============

Class Api




* Class name: Api
* Namespace: mrcnpdlk\Teryt



Constants
----------


### CATEGORY_ALL

    const CATEGORY_ALL = '0'





### CATEGORY_WOJ_ALL

    const CATEGORY_WOJ_ALL = '1'





### CATEGORY_POW_ALL

    const CATEGORY_POW_ALL = '2'





### CATEGORY_POW_ZIE

    const CATEGORY_POW_ZIE = '21'





### CATEGORY_POW_MIA

    const CATEGORY_POW_MIA = '22'





### CATEGORY_GMI_ALL

    const CATEGORY_GMI_ALL = '3'





### CATEGORY_GMI_MIA

    const CATEGORY_GMI_MIA = '31'





### CATEGORY_DELEG

    const CATEGORY_DELEG = '32'





### CATEGORY_GMI_WIE

    const CATEGORY_GMI_WIE = '33'





### CATEGORY_GMI_MIE_WIE

    const CATEGORY_GMI_MIE_WIE = '34'





### CATEGORY_MIA

    const CATEGORY_MIA = '341'





### CATEGORY_MIA_OBS

    const CATEGORY_MIA_OBS = '342'





### CATEGORY_MIA_ALL

    const CATEGORY_MIA_ALL = '35'





### CATEGORY_WIE

    const CATEGORY_WIE = '36'





### SEARCH_CITY_TYPE_ALL

    const SEARCH_CITY_TYPE_ALL = '000'





### SEARCH_CITY_TYPE_MAIN

    const SEARCH_CITY_TYPE_MAIN = '001'





### SEARCH_CITY_TYPE_ADD

    const SEARCH_CITY_TYPE_ADD = '002'







Methods
-------


### CzyZalogowany

    boolean mrcnpdlk\Teryt\Api::CzyZalogowany()

Sprawdzenie czy użytkownik jest zalogowany



* Visibility: **public**
* This method is **static**.




### PobierzListeWojewodztw

    array<mixed,\mrcnpdlk\Teryt\ResponseModel\Territory\JednostkaTerytorialna> mrcnpdlk\Teryt\Api::PobierzListeWojewodztw()

Lista województw



* Visibility: **public**
* This method is **static**.




### PobierzListePowiatow

    array<mixed,\mrcnpdlk\Teryt\ResponseModel\Territory\JednostkaTerytorialna> mrcnpdlk\Teryt\Api::PobierzListePowiatow(string $provinceId)

Pobieranie listy powiatów dla danego województwa



* Visibility: **public**
* This method is **static**.


#### Arguments
* $provinceId **string**



### PobierzListeGmin

    array<mixed,\mrcnpdlk\Teryt\ResponseModel\Territory\JednostkaTerytorialna> mrcnpdlk\Teryt\Api::PobierzListeGmin(string $provinceId, string $districtId)

Lista gmin we wskazanym powiecie



* Visibility: **public**
* This method is **static**.


#### Arguments
* $provinceId **string**
* $districtId **string**



### PobierzGminyiPowDlaWoj

    array<mixed,\mrcnpdlk\Teryt\ResponseModel\Territory\JednostkaTerytorialna> mrcnpdlk\Teryt\Api::PobierzGminyiPowDlaWoj(string $provinceId)

Lista powiatów i gmin we wskazanym województwie



* Visibility: **public**
* This method is **static**.


#### Arguments
* $provinceId **string**



### PobierzListeUlicDlaMiejscowosci

    array<mixed,\mrcnpdlk\Teryt\ResponseModel\Territory\UlicaDrzewo> mrcnpdlk\Teryt\Api::PobierzListeUlicDlaMiejscowosci(integer $tercId, string $cityId, boolean $asAddres)

Lista ulic we wskazanej miejscowości



* Visibility: **public**
* This method is **static**.


#### Arguments
* $tercId **integer**
* $cityId **string**
* $asAddres **boolean**



### PobierzListeMiejscowosciWGminie

    array<mixed,\mrcnpdlk\Teryt\ResponseModel\Territory\Miejscowosc> mrcnpdlk\Teryt\Api::PobierzListeMiejscowosciWGminie(string $provinceName, string $districtName, string $communeName)

Lista miejscowości znajdujących się we wskazanej gminie.

Wyszukiwanie odbywa się z uwzględnieniem nazw

* Visibility: **public**
* This method is **static**.


#### Arguments
* $provinceName **string**
* $districtName **string**
* $communeName **string**



### PobierzListeMiejscowosciWRodzajuGminy

    array<mixed,\mrcnpdlk\Teryt\ResponseModel\Territory\Miejscowosc> mrcnpdlk\Teryt\Api::PobierzListeMiejscowosciWRodzajuGminy(integer $tercId)

Lista miejscowości znajdujących się we wskazanej gminie.

Wyszukiwanie odbywa się z uwzględnieniem symboli

* Visibility: **public**
* This method is **static**.


#### Arguments
* $tercId **integer**



### PobierzSlownikRodzajowJednostek

    array<mixed,string> mrcnpdlk\Teryt\Api::PobierzSlownikRodzajowJednostek()

Zwraca listę rodzajów jednostek



* Visibility: **public**
* This method is **static**.




### PobierzSlownikRodzajowSIMC

    array<mixed,\mrcnpdlk\Teryt\ResponseModel\Dictionary\RodzajMiejscowosci> mrcnpdlk\Teryt\Api::PobierzSlownikRodzajowSIMC()

Zwraca listę rodzajów miejscowości



* Visibility: **public**
* This method is **static**.




### PobierzSlownikCechULIC

    array<mixed,string> mrcnpdlk\Teryt\Api::PobierzSlownikCechULIC()

Zwraca listę cech obiektów z katalogu ulic



* Visibility: **public**
* This method is **static**.




### WeryfikujAdresDlaMiejscowosci

    \mrcnpdlk\Teryt\ResponseModel\Territory\ZweryfikowanyAdresBezUlic mrcnpdlk\Teryt\Api::WeryfikujAdresDlaMiejscowosci(string $cityId)

Weryfikuje istnienie wskazanego obiektu w bazie TERYT do poziomu
miejscowości. Weryfikacja odbywa się za pomoca identyfikatorów



* Visibility: **public**
* This method is **static**.


#### Arguments
* $cityId **string**



### WeryfikujAdresDlaMiejscowosciAdresowy

    \mrcnpdlk\Teryt\ResponseModel\Territory\ZweryfikowanyAdresBezUlic mrcnpdlk\Teryt\Api::WeryfikujAdresDlaMiejscowosciAdresowy(string $cityId)

Weryfikuje istnienie wskazanego obiektu w bazie TERYT,w wersji
adresowej rejestru do poziomu miejscowości. Weryfikacja odbywa się za pomoca identyfikatorów



* Visibility: **public**
* This method is **static**.


#### Arguments
* $cityId **string**



### WeryfikujAdresWmiejscowosci

    mixed mrcnpdlk\Teryt\Api::WeryfikujAdresWmiejscowosci(string $provinceName, string $districtName, string $communeName, string $cityName, string|null $cityTypeName)

Weryfikuje istnienie wskazanego obiektu w bazie TERYT do poziomu
miejscowości. Weryfikacja odbywa się za pomoca nazw



* Visibility: **public**
* This method is **static**.


#### Arguments
* $provinceName **string**
* $districtName **string**
* $communeName **string**
* $cityName **string**
* $cityTypeName **string|null**



### WeryfikujAdresWmiejscowosciAdresowy

    mixed mrcnpdlk\Teryt\Api::WeryfikujAdresWmiejscowosciAdresowy(string $provinceName, string $districtName, string $communeName, string $cityName, string|null $cityTypeName)

Weryfikuje istnienie wskazanego obiektu w bazie TERYT w wersji adresowej do poziomu
miejscowości. Weryfikacja odbywa się za pomoca nazw



* Visibility: **public**
* This method is **static**.


#### Arguments
* $provinceName **string**
* $districtName **string**
* $communeName **string**
* $cityName **string**
* $cityTypeName **string|null**



### WeryfikujAdresDlaUlic

    \mrcnpdlk\Teryt\ResponseModel\Territory\ZweryfikowanyAdres mrcnpdlk\Teryt\Api::WeryfikujAdresDlaUlic(string $cityId, string $streetId)

Weryfikuje istnienie wskazanego obiektu w bazie
TERYT do poziomu ulic.Weryfikacja odbywa się za pomoca nazw



* Visibility: **public**
* This method is **static**.


#### Arguments
* $cityId **string**
* $streetId **string**



### WeryfikujAdresDlaUlicAdresowy

    \mrcnpdlk\Teryt\ResponseModel\Territory\ZweryfikowanyAdres mrcnpdlk\Teryt\Api::WeryfikujAdresDlaUlicAdresowy(string $cityId, string $streetId)

Weryfikuje istnienie wskazanego obiektu w bazie
TERYT do poziomu ulic w wersji adresowej. Weryfikacja odbywa się za pomoca nazw



* Visibility: **public**
* This method is **static**.


#### Arguments
* $cityId **string**
* $streetId **string**



### WyszukajJPT

    mixed mrcnpdlk\Teryt\Api::WyszukajJPT(string $name)

Zwraca listę znalezionych jednostek w katalagu TERC



* Visibility: **public**
* This method is **static**.


#### Arguments
* $name **string**



### WyszukajMiejscowosc

    array<mixed,\mrcnpdlk\Teryt\ResponseModel\Territory\Miejscowosc> mrcnpdlk\Teryt\Api::WyszukajMiejscowosc(string|null $cityName, string|null $cityId)

Zwaraca listę znalezionych miejscowości w katalogu SIMC.



* Visibility: **public**
* This method is **static**.


#### Arguments
* $cityName **string|null**
* $cityId **string|null**



### WyszukajMiejscowoscWJPT

    mixed mrcnpdlk\Teryt\Api::WyszukajMiejscowoscWJPT(string $provinceName, string $districtName, string $communeName, string $cityName, string $cityId)

Zwaraca listę znalezionych miejscowości we wskazanej
jednostce podziału terytorialnego



* Visibility: **public**
* This method is **static**.


#### Arguments
* $provinceName **string**
* $districtName **string**
* $communeName **string**
* $cityName **string**
* $cityId **string**



### WyszukajUlice

    array<mixed,\mrcnpdlk\Teryt\ResponseModel\Territory\Ulica> mrcnpdlk\Teryt\Api::WyszukajUlice(string|null $streetName, string|null $streetIdentityName, string|null $cityName)

Wyszukuje wskazaną ulicę w katalogu ULIC. Wyszukiwanie
odbywa się za pomoca nazw



* Visibility: **public**
* This method is **static**.


#### Arguments
* $streetName **string|null**
* $streetIdentityName **string|null**
* $cityName **string|null**



### WyszukajJednostkeWRejestrze

    array<mixed,\mrcnpdlk\Teryt\ResponseModel\Territory\JednostkaPodzialuTerytorialnego> mrcnpdlk\Teryt\Api::WyszukajJednostkeWRejestrze(string|null $name, string|null $category, array<mixed,string> $tSimc, array<mixed,string> $tTerc)

Zwraca listę znalezionych jednostek w katalagu TERC



* Visibility: **public**
* This method is **static**.


#### Arguments
* $name **string|null** - &lt;p&gt;zawiera nazwę wyszukiwanej jednostki&lt;/p&gt;
* $category **string|null** - &lt;p&gt;określa kategorię wyszukiwanych jednostek&lt;/p&gt;
* $tSimc **array&lt;mixed,string&gt;** - &lt;p&gt;lista identyfikatorów SIMC (cityId)&lt;/p&gt;
* $tTerc **array&lt;mixed,string&gt;** - &lt;p&gt;lista identyfikatorów TERC (tercId)&lt;/p&gt;



### WyszukajMiejscowoscWRejestrze

    array<mixed,\mrcnpdlk\Teryt\ResponseModel\Territory\WyszukanaMiejscowosc> mrcnpdlk\Teryt\Api::WyszukajMiejscowoscWRejestrze(string|null $name, string|null $cityId, array $tSimc, array $tTerc, string $cityTypeName)

Zwaraca listę znalezionych miejscowości we wskazanej
jednostcepodziału terytorialnego



* Visibility: **public**
* This method is **static**.


#### Arguments
* $name **string|null**
* $cityId **string|null**
* $tSimc **array**
* $tTerc **array**
* $cityTypeName **string**



### WyszukajUliceWRejestrze

    array<mixed,\mrcnpdlk\Teryt\ResponseModel\Territory\WyszukanaUlica> mrcnpdlk\Teryt\Api::WyszukajUliceWRejestrze(string|null $name, string $identityName, string|null $streetId, array $tSimc, array $tTerc)

Wyszukuje wskazaną ulicę w katalogu ULIC



* Visibility: **public**
* This method is **static**.


#### Arguments
* $name **string|null**
* $identityName **string**
* $streetId **string|null**
* $tSimc **array**
* $tTerc **array**


