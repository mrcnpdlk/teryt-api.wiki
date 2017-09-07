mrcnpdlk\Teryt\Model\District
===============

Class District




* Class name: District
* Namespace: mrcnpdlk\Teryt\Model





Properties
----------


### $id

    public string $id

4 znakowy symbol powiatu
sklada sie z 2 cyfr województwa i 2 powiatu



* Visibility: **public**


### $name

    public static $name

Nazwa powiatu



* Visibility: **public**


### $typeName

    public string $typeName

Nazwa typu powiatu



* Visibility: **public**


### $province

    public \mrcnpdlk\Teryt\Model\Province $province

Obiekt z informacjami o wojewodztwie



* Visibility: **public**


Methods
-------


### __construct

    mixed mrcnpdlk\Teryt\Model\District::__construct(string $id)

District constructor.



* Visibility: **public**


#### Arguments
* $id **string** - &lt;p&gt;4-znakowy symbol powiatu&lt;/p&gt;



### find

    static mrcnpdlk\Teryt\Model\District::find(string $id)

Pobranie instancji klasy District



* Visibility: **public**
* This method is **static**.


#### Arguments
* $id **string**


