This is a very common task that you can accomplish. There are 2 ways you can achieve this effect.

**WARNING!** You cannot update the value of a processed commission. Please make sure to update it **before** accepting/rejecting it.

# Hook into your ecommerce app

The most efficient way to do this is to change a commission's status as soon as an order is processed. Assuming that you already have the order ID (in a variable called `$orderId`) and its status (in a variable called `$orderStatus`), you should do something like this.

    use TPerformant\API\HTTP\Advertiser;
    use TPerformant\API\Exception\TPException;

    ...

    $me = new Advertiser('affiliate.manager@example.com', 'password');

    // get all commissions with that order ID
    $commissions = $me->getTransaction($orderId);

    try {
        if($commissions) {
            foreach($commisions as $c) {
                if($c->getStatus() == 'pending') {
                    switch($orderStatus) {
                        // These are example statuses, you have to check the values
                        // that your ecommerce app uses
                        case 'finalized':
                            $c->accept();
                            break;
                        case 'cancelled':
                            $c->reject('Order cancelled');
                            break;
                        case 'customer_return':
                            $c->reject('Customer returned order');
                            break;
                        // case 'in_progress':
                            // Do not update anything
                    }
                }
            }
        }
    } catch(TPException $e) {
        // handle the error somehow
    }

# Process pending commissions once in a while

If, for some reason, you can't automatically call the code above everytime an order's status gets updated, you can cycle through your pending commissions and see if they need to be updated.

    use TPerformant\API\HTTP\Advertiser;
    use TPerformant\API\Filter\AdvertiserCommissionFilter;
    use TPerformant\API\Exception\TPException;

    ...

    $me = new Advertiser('affiliate.manager@example.com', 'password');

    do {
        $commissions = $me->getCommissions((new AdvertiserCommissionFilter)->status('pending'));

        foreach($commissions as $c) {
            // You have to replace the next line with some logic from your own
            // ecommerce app or database in order to get the order status
            $orderStatus = getOrderStatus($c->getTransactionId());

            try {
                switch($orderStatus) {
                    // These are example statuses, you have to check the values
                    // that your ecommerce app uses
                    case 'finalized':
                        $c->accept();
                        break;
                    case 'cancelled':
                        $c->reject('Order cancelled');
                        break;
                    case 'customer_return':
                        $c->reject('Customer returned order');
                        break;
                    // case: 'in_progress':
                        // Do not update anything
                }
            } catch (TPException $e) {
                // handle the error somehow
            }
        }
    } while($commissions)