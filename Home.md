```shell
php artisan make:auth

Created View: D:\phpStudy\WWW\learnlaravel5\resources/views/auth/login.blade.php
Created View: D:\phpStudy\WWW\learnlaravel5\resources/views/auth/register.blade.php
Created View: D:\phpStudy\WWW\learnlaravel5\resources/views/auth/passwords/email.blade.php
Created View: D:\phpStudy\WWW\learnlaravel5\resources/views/auth/passwords/reset.blade.php
Created View: D:\phpStudy\WWW\learnlaravel5\resources/views/auth/emails/password.blade.php
Created View: D:\phpStudy\WWW\learnlaravel5\resources/views/layouts/app.blade.php
Created View: D:\phpStudy\WWW\learnlaravel5\resources/views/home.blade.php
Created View: D:\phpStudy\WWW\learnlaravel5\resources/views/welcome.blade.php
Installed HomeController.
Updated Routes File.
Authentication scaffolding generated successfully!

```
```shell
php artisan migrate

Migration table created successfully.
Migrated: 2014_10_12_000000_create_users_table
Migrated: 2014_10_12_100000_create_password_resets_table

```
```shell
php artisan make:model Article

Model created successfully.

```
```shell
php artisan make:migration create_articles_table
                                             
Created Migration: 2017_02_06_140923_create_articles_table

```
```shell
php artisan make:seeder ArticlesSeeder

Seeder created successfully.

```
```shell
php composer.phar dump-autoload

Generating autoload files

```
```shell
php artisan db:seed

Seeded: ArticlesSeeder

```
```shell
php artisan make:controller Admin/HomeController

Controller created successfully.

```