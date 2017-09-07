mrcnpdlk\Teryt\Model\Commune
===============

Class Commune




* Class name: Commune
* Namespace: mrcnpdlk\Teryt\Model





Properties
----------


### $id

    public string $id

6 (lub 7) znakowy symbol powiatu lub tercId
sklada sie z 2 cyfr województwa , 2 powiatu, 2 gminy i 1 rodzaj gminy (opcjonalny)



* Visibility: **public**


### $tercId

    public string $tercId

Pełen identyfikator gminy



* Visibility: **public**


### $name

    public static $name

Nazwa powiatu



* Visibility: **public**


### $typeId

    public string $typeId

ID typu gminy



* Visibility: **public**


### $typeName

    public string $typeName

Nazwa typu gminy



* Visibility: **public**


### $district

    public \mrcnpdlk\Teryt\Model\District $district

Obiekt z danymi o powiecie w którym znajduje się gmina



* Visibility: **public**


Methods
-------


### __construct

    mixed mrcnpdlk\Teryt\Model\Commune::__construct(string $id)

Commune constructor.



* Visibility: **public**


#### Arguments
* $id **string** - &lt;p&gt;6 lub 7-znakowy symbol gminy&lt;/p&gt;



### find

    static mrcnpdlk\Teryt\Model\Commune::find(string $id)

Zwrócenie instancji klasy Commune



* Visibility: **public**
* This method is **static**.


#### Arguments
* $id **string**


