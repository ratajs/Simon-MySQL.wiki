**_This feature will not work in smysql-old-1.php_**

***

You can also define your own methods:


`$obj->selectUser = "SELECT * FROM users WHERE name LIKE '%0' AND password LIKE '%1'";`

And then call it:

`$obj->selectUser($_POST['name'], hash("sha256", $_POST['password']));`

Or with text variables:

`$obj->selectUser = "SELECT * FROM users WHERE name LIKE '%name' AND password LIKE '%pass'";`

Then, call it as an array:


`$obj->selectUser(['name' => $_POST['name'], 'pass' => hash("sha256", $_POST['password'])]);`

The parameters will escape automaticaly.