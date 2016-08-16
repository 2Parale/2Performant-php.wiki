All classes are under the `TPerformant\API` namespace, some even under nested namespaces.

Using structured classes
===

Remember to `use` the class definitions you are going to actually use.

        // As an advertiser
        use TPerformant\API\HTTP\Advertiser;
        
        ...
        
        $me = new Advertiser('affiliate.manager@somecompany.com', 'password'); // fill in with your own credentials
        $commissions = $me->getCommissions();

        // or as an affiliate
        use TPerformant\API\HTTP\Affiliate;
        
        ...
        
        $me = new Affiliate('awesome.affiliate@affiliatesite.com', 'password'); // fill in with your own credentials
        $commissions = $me->getCommissions();

You can overwrite the default connection settings used internally by `Guzzle` by providing the `http` property of the `options` array in the `Api::init()` method.

        Api::init('https://api.2performant.com', [ 'http' => [ 'timeout' => 2.0 ] ]);

The line above sets the default timeout for requests to 2 seconds. You can check out all of [Guzzle's request-specific options here](http://docs.guzzlephp.org/en/latest/request-options.html).

Check out the [class reference](https://github.com/2Parale/2Performant-php/wiki/Class-reference) for the full list of methods.