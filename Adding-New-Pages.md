### Creating Pages

**Naming Convention**

| Type | Convention | Example |
|:---- |:---------- |:------- |
| **Directory** | Lowercase, Hyphenated | `agency-requests/` |
| **Pages** | Lowercase, Underscored | `curriculum_view.php` |
| **Classes** | Upper Camel Case | `ViewLoader.php` |

**HTML/PHP Page Content**

Each page should follow the format below and placed in the `view/` directory. If there are multiple pages you are creating that should logically be grouped together, add them into a sub-folder within the `view/` directory.

```php
<?php include('header.php'); ?>

    <!-- Put Page Content Here -->

<?php include('footer.php'); ?>
```

**Require Login**

If you want to make a page one that requires a user to log in, put `authorizedPage();` above the header include. Ex:

```php
<?php 
authorizedPage();
include('header.php'); 
?>

...

```

**Page Authorization**

If you would like to be more specific in the user roles that can view the page, use the `requireRole()` function.
This example only will allow `Admin` and `SuperAdmin`:

```php
<?php 
requireRole(Role::Admin | Role::SuperAdmin);
include('header.php'); 
?>

...

```

Use the bitwise OR operator (`|`) to allow more roles to a page.

Similarly, you can use `preventRole()` to prevent the specified roles. (Helpful when `requireRole()` becomes long).

**Check for Role**

If you want to only display a chunk of HTML if the user has a specific role, use the `hasRole()` function.
This example will only allow `User` and `Admin`:

```php
<?php
if (hasRole(Role::User | Role::Admin)) {
    echo '<p>Has proper roles!</p>';
}
?>
```

**Routes**

Each page has a specific route assigned to it. This is located in the `routes.php` file. 
To add a new route add a line to the file like the following:

```php
$router->add('/new-page', 'new-page.php', 'New Page Title');
```
