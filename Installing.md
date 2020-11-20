# Installing the SinchImport plugin

To install this plugin, from your Magento installation's root folder (as the Magento/PHP user), run:

`composer require stockinthechannel/import`

Then, once complete, upgrade your Magento installation as usual with `bin/magento setup:upgrade`, etc.

For the import to function, this plugin requires the PDO option `PDO::MYSQL_ATTR_LOCAL_INFILE` to be set on the database connection.

To do this, edit _app/etc/env.php_ and add `'driver_options' => [1001 => 1]` below the lines (but within the same block):

    'initStatements' => 'SET NAMES utf8;',
    'active' => '1',

**Please make sure to backup _app/etc/env.php_ prior to doing this as it is critical to Magento's operation**. The resulting block should look something like:

    'db' => [
        'table_prefix' => '',
        'connection' => [
            'default' => [
                'host' => 'localhost',
                'dbname' => '<redacted>',
                'username' => '<redacted>',
                'password' => '<redacted>',
                'model' => 'mysql4',
                'engine' => 'innodb',
                'initStatements' => 'SET NAMES utf8;',
                'active' => '1',
                'driver_options' => [1001 => 1]
            ]
        ]
    ],


**If installing an import version 3.0.0 or above, and you are using MSI functionality, you need to navigate to _Stores -> Stocks -> "Sinch"_, and under the "_Sales Channels_" section, select which websites you want the stock assigned to**