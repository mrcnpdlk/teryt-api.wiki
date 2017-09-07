mrcnpdlk\Teryt\Client
===============

Class Client




* Class name: Client
* Namespace: mrcnpdlk\Teryt





Properties
----------


### $_instance

    protected \mrcnpdlk\Teryt\Client $_instance

Client instance



* Visibility: **protected**
* This property is **static**.


### $soapClient

    private \mrcnpdlk\Teryt\TerytSoapClient $soapClient

SoapClient handler



* Visibility: **private**


### $oCache

    private \phpFastCache\Core\Pool\ExtendedCacheItemPoolInterface $oCache

Cache handler



* Visibility: **private**


### $tTerytConfig

    private array $tTerytConfig = array()

Teryt auth configuration



* Visibility: **private**


### $tDefTerytConfig

    private array $tDefTerytConfig = array('url' => 'https://uslugaterytws1test.stat.gov.pl/wsdl/terytws1.wsdl', 'username' => 'TestPubliczny', 'password' => '1234abcd')

Default Teryt auth configuration



* Visibility: **private**


Methods
-------


### __construct

    mixed mrcnpdlk\Teryt\Client::__construct()

Client constructor.



* Visibility: **protected**




### create

    \mrcnpdlk\Teryt\Client mrcnpdlk\Teryt\Client::create()

Create class instance if not exists



* Visibility: **public**
* This method is **static**.




### getInstance

    \mrcnpdlk\Teryt\Client mrcnpdlk\Teryt\Client::getInstance()

Get class instance



* Visibility: **public**
* This method is **static**.




### setTerytConfig

    \mrcnpdlk\Teryt\Client mrcnpdlk\Teryt\Client::setTerytConfig(array $tConfig)

Set Teryt configuration parameters



* Visibility: **public**


#### Arguments
* $tConfig **array**



### getSoap

    \mrcnpdlk\Teryt\TerytSoapClient mrcnpdlk\Teryt\Client::getSoap(boolean $bReinit)

Get SoapClient



* Visibility: **private**


#### Arguments
* $bReinit **boolean**



### setLogger

    \mrcnpdlk\Teryt\Client mrcnpdlk\Teryt\Client::setLogger(\Psr\Log\LoggerInterface|null $oLogger)

Set Logger handler



* Visibility: **public**


#### Arguments
* $oLogger **Psr\Log\LoggerInterface|null**



### setCacheInstance

    \mrcnpdlk\Teryt\Client mrcnpdlk\Teryt\Client::setCacheInstance(\phpFastCache\Core\Pool\ExtendedCacheItemPoolInterface|null $oCache)

Set Cache handler



* Visibility: **public**


#### Arguments
* $oCache **phpFastCache\Core\Pool\ExtendedCacheItemPoolInterface|null**



### request

    mixed mrcnpdlk\Teryt\Client::request(string $method, array $args)

Making request to Teryt WS1 API



* Visibility: **public**


#### Arguments
* $method **string** - &lt;p&gt;Methid name&lt;/p&gt;
* $args **array** - &lt;p&gt;Parameters&lt;/p&gt;



### useCache

    mixed mrcnpdlk\Teryt\Client::useCache(\Closure $closure, mixed $hashKey, integer|null $ttl)

Caching things



* Visibility: **private**


#### Arguments
* $closure **Closure** - &lt;p&gt;Function callinh wheen cache is empty or not valid&lt;/p&gt;
* $hashKey **mixed** - &lt;p&gt;Cach key of item&lt;/p&gt;
* $ttl **integer|null** - &lt;p&gt;Time to live for item&lt;/p&gt;


