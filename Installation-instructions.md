It's recommended to install the library using [Composer](http://getcomposer.org/).

        curl -sS https://getcomposer.org/installer | php

Then, install the library (along with its dependencies)

        php composer.phar require 2Performant/2Performant-php

After that, use the composer autoloader in your PHP script

        <?php

        require 'vendor/autoload.php';

All done! Now you can use the classes provided, included in the `TPerformant\API` namespace.