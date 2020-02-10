# Context

Creating a new `\TPerformant\API\HTTP\Affiliate` or `\TPerformant\API\HTTP\Advertiser` object using `$email` and `$password` as parameters asks the API server to create a new authentication token.

2Performant's API server stores a limited number of authentication tokens for each user; it destroys the oldest ones if new authentication requests are made. 

This means that there is a chance that you can get logged from your web session if you make a large number of API authentication requests at once.

# Solution

You should **authenticate once** and then do all your data handling without further authentication. This API refreshes the authentication tokens with the new ones the server provides, automatically, keeping you logged in.

Example: 

    use TPerformant\API\HTTP\Advertiser;
    use TPerformant\API\Filter\AdvertiserCommissionFilter;

    $me = new Advertiser('affiliate.manager@example.com', 'secretpassword');

    // get first 5 pages of commissions
    for($i = 1; $i <= 5; $i++) {
        $commissions = $me->getCommissions((new AdvertiserCommissionFilter)->page($i));
        // display commissions
    }
