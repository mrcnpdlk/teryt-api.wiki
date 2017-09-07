mrcnpdlk\Teryt\Model\Province
===============

Class Province




* Class name: Province
* Namespace: mrcnpdlk\Teryt\Model





Properties
----------


### $id

    public string $id

Dwuznakowy symbol województwa



* Visibility: **public**


### $name

    public static $name

Nazwa województwa



* Visibility: **public**


Methods
-------


### __construct

    mixed mrcnpdlk\Teryt\Model\Province::__construct(string $id)

Province constructor.



* Visibility: **public**


#### Arguments
* $id **string** - &lt;p&gt;Dwuznakowy symbol województwa&lt;/p&gt;



### find

    \mrcnpdlk\Teryt\Model\Province mrcnpdlk\Teryt\Model\Province::find(string $id)

Utworzenie instancko klasy Province



* Visibility: **public**
* This method is **static**.


#### Arguments
* $id **string** - &lt;p&gt;Dwuznakowy symbol województwa&lt;/p&gt;



### searchDistricts

    array<mixed,\mrcnpdlk\Teryt\Model\District> mrcnpdlk\Teryt\Model\Province::searchDistricts(string|null $phrase)

Pełnokontekstowe wyszukiwanie powiatów w województwie



* Visibility: **public**


#### Arguments
* $phrase **string|null** - &lt;p&gt;Szukana fraza, gdy NULL zwraca wszystkie powiaty w województwie&lt;/p&gt;


