# About the Configuration Object

This library uses a configuration object which you could build into your application as project-wide settings storage. If you're committing to a Nether based application then this is highly suggested.

```php
// get a default config object if this is your first Nether lib.
$Config = Nether\Avenue\Library::PrepareDefaultConfig();

// if you wish to pass in your own and have the default settings applied.
$Config = new Nether\Object\Datastore;
Nether\Avenue\Library::PrepareDefaultConfig($Config);
```

Valid configuration values have constants which are defined on the `Library` class to help avoid typos that the IDE won't help you with.

```php
public const
ConfRouteFile = 'Nether.Avenue.RouteFile',
ConfRouteRoot = 'Nether.Avenue.RouteRoot',
ConfWebRoot   = 'Nether.Avenue.WebRoot',
ConfDomainLvl = 'Nether.Avenue.DomainLvl',
ConfDomainSep = 'Nether.Avenue.DomainSep';
```

```php
// do your trust your own eyes?
var_dump($Config['Nether.Avenue.RouteFile']);

// or let the ide yell at you for messing up a const.
var_dump($Config[Nether\Avenue\Library::ConfRouteFile]);
```
