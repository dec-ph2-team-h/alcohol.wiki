## seederを作って，alcohols tableに必要なデータを一括挿入
* seederを作成

`./vendor/bin/sail php artisan make:seeder AlcoholsSeeder` 

結果

`INFO seeder [database/seeders/AlcoholsSeeder.php] created successfully`

* Factoryを作成

`./vendor/bin/sail php artisan make:factory AlcoholFactory --model=Alcohol`

結果

`INFO factory [~~~~] created successfully`


