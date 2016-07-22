All classes are under the `TPerformant\API` namespace, some even under nested namespaces.

There are 2 main ways to use the API:
- using structured classes and magic methods
- using the API query service and just receiving structured data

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

Check out the [class reference](https://github.com/2Parale/2Performant-php/wiki/Class-reference) for the full list of methods.