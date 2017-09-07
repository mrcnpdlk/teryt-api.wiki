mrcnpdlk\Teryt\Model\City
===============

Class City




* Class name: City
* Namespace: mrcnpdlk\Teryt\Model





Properties
----------


### $id

    public string $id

7 znakowy identyfikator miejscowości



* Visibility: **public**


### $parentId

    public string $parentId

7 znakowy identyfikator miejscowości nadrzędnej



* Visibility: **public**


### $rmId

    public string $rmId

Symbol rodzaju miejscowości



* Visibility: **public**


### $rmName

    public string $rmName

Nazwa rodzaju miejscowości



* Visibility: **public**


### $name

    public static $name

Nazwa miejscowości



* Visibility: **public**


### $commune

    public \mrcnpdlk\Teryt\Model\Commune $commune

Obiekt z danymi o gminie w której znajduje się miasto/miejscowość



* Visibility: **public**


Methods
-------


### __construct

    mixed mrcnpdlk\Teryt\Model\City::__construct(string $id)

City constructor.



* Visibility: **public**


#### Arguments
* $id **string** - &lt;p&gt;7-znakowy symbol miejscowosci&lt;/p&gt;



### find

    static mrcnpdlk\Teryt\Model\City::find(string $id)

Pobranie instancji klasy City



* Visibility: **public**
* This method is **static**.


#### Arguments
* $id **string**


