mrcnpdlk\Teryt\WSASoap
===============






* Class name: WSASoap
* Namespace: mrcnpdlk\Teryt



Constants
----------


### WSANS

    const WSANS = 'http://www.w3.org/2005/08/addressing'





### WSAPFX

    const WSAPFX = 'wsa'





Properties
----------


### $soapNS

    private mixed $soapNS





* Visibility: **private**


### $soapPFX

    private mixed $soapPFX





* Visibility: **private**


### $soapDoc

    private mixed $soapDoc = null





* Visibility: **private**


### $envelope

    private mixed $envelope = null





* Visibility: **private**


### $SOAPXPath

    private mixed $SOAPXPath = null





* Visibility: **private**


### $header

    private mixed $header = null





* Visibility: **private**


Methods
-------


### __construct

    mixed mrcnpdlk\Teryt\WSASoap::__construct(\DOMDocument $doc)





* Visibility: **public**


#### Arguments
* $doc **DOMDocument**



### locateHeader

    mixed mrcnpdlk\Teryt\WSASoap::locateHeader()





* Visibility: **private**




### addAction

    mixed mrcnpdlk\Teryt\WSASoap::addAction($action)





* Visibility: **public**


#### Arguments
* $action **mixed**



### getDoc

    mixed mrcnpdlk\Teryt\WSASoap::getDoc()





* Visibility: **public**



