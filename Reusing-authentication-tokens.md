Creating a new `\TPerformant\API\HTTP\Affiliate` or `\TPerformant\API\HTTP\Advertiser` object using `$email` and `$password` as parameters asks the API server for a new authentication token.

2Performant's API server creates a limited number of authentication tokens for each user and then replaces the oldest ones if new authentication requests are made. This means that there is a change that you can get deauthenticated from your web session if you make a large number of API authentication requests.

Every request made after that in the same script refreshes the authentication tokens with the new ones the server provides. That means that you should authenticate only once and then do all your data handling without further authentication.

    use TPerformant\API\HTTP\Advertiser;
    use TPerformant\API\Filter\AdvertiserCommissionFilter;

    $me = new Advertiser('advertiser@example.com', '12345');

    // get first 5 pages of commissions
    for($i = 1; $i <= 5; $i++) {
        $commissions = $me->getCommissions((new AdvertiserCommissionFilter)->page($i));
        // display commissions
    }

Moreover, for short periods of time, you can authenticate using an existing token that you have saved in a safe location. To do so, you need to pass a `\TPerformant\HTTP\SavedSession` object as the only parameter of the constructor function.

    use \TPerformant\HTTP\Affiliate;

    [$accessToken, $clientToken, $uid] = loadSessionFromDB();

    $me = null;

    if($accessToken && $clientToken && $uid) {
        $session = new \TPerformant\HTTP\SavedSession($accessToken, $clientToken, $uid);
        $me = new Affiliate($session);
    }

    if(!$me) {
        $me = new Affiliate($email, $password);
    }

    $me->getCommissions();

    saveSessionToDB($me->getAccessToken(), $me->getClientToken(), $me->getUid())