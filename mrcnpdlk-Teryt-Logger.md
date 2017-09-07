mrcnpdlk\Teryt\Logger
===============

Class Logger




* Class name: Logger
* Namespace: mrcnpdlk\Teryt





Properties
----------


### $_instance

    protected \mrcnpdlk\Teryt\Logger $_instance

Instance of Logger



* Visibility: **protected**
* This property is **static**.


### $oLogger

    private \Psr\Log\LoggerInterface $oLogger

External logger handler



* Visibility: **private**


Methods
-------


### __construct

    mixed mrcnpdlk\Teryt\Logger::__construct(\Psr\Log\LoggerInterface|null $oLogger)

Logger constructor.



* Visibility: **protected**


#### Arguments
* $oLogger **Psr\Log\LoggerInterface|null**



### create

    \mrcnpdlk\Teryt\Logger mrcnpdlk\Teryt\Logger::create(\Psr\Log\LoggerInterface|null $oLogger)

Retur Logger class instance

If not exists create it

* Visibility: **public**
* This method is **static**.


#### Arguments
* $oLogger **Psr\Log\LoggerInterface|null**



### debug

    mixed mrcnpdlk\Teryt\Logger::debug($message, array $context)

Debug item



* Visibility: **public**
* This method is **static**.


#### Arguments
* $message **mixed**
* $context **array**



### getLogger

    null|\Psr\Log\LoggerInterface mrcnpdlk\Teryt\Logger::getLogger()

Get external logger handler



* Visibility: **public**




### getInstance

    \mrcnpdlk\Teryt\Logger mrcnpdlk\Teryt\Logger::getInstance()

Retur Logger class instance



* Visibility: **public**
* This method is **static**.



