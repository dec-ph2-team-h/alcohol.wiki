## seederを作って，alcohols tableに必要なデータを一括挿入
1. seederを作成

`./vendor/bin/sail php artisan make:seeder AlcoholsSeeder` 

結果

`INFO seeder [database/seeders/AlcoholsSeeder.php] created successfully`

2. Factoryを作成

`./vendor/bin/sail php artisan make:factory AlcoholFactory --model=Alcohol`

結果

`INFO factory [~~~~] created successfully`

3. `AlcoholsSeeder.php`のrunメソッドにいろいろ追加記述する
```
<?php
// database\seeders\AlcoholsSeeder.php

namespace Database\Seeders;

use Illuminate\Database\Console\Seeds\WithoutModelEvents;
use Illuminate\Database\Seeder;
// 2行追加
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Str;
// 1行追加
use App\Models\Alcohol;

class AlcoholsSeeder extends Seeder
{
    /**
     * Run the database seeds.
     *
     * @return void
     */
    public function run()
    {
        // 1行追加
        Alcohol::factory()->count(10)->create();
    }
}

```

3. 作成したseederはメインとなるDatabaseSeederのrunメソッドに追加する
```
<?php
database\seeders\DatabaseSeeder.php

namespace Database\Seeders;

// use Illuminate\Database\Console\Seeds\WithoutModelEvents;
use Illuminate\Database\Seeder;

class DatabaseSeeder extends Seeder
{
    /**
     * Seed the application's database.
     *
     * @return void
     */
    public function run()
    {
        // \App\Models\User::factory(10)->create();
        // 1行追加
        $this->call([AlcoholsSeeder::class]);

        // \App\Models\User::factory()->create([
        //     'name' => 'Test User',
        //     'email' => 'test@example.com',
        // ]);
    }
}

```

4. Factoryを利用してシーディングを行う．`AlcoholsSeeder.php`を編集(すでに上記の手順3で記述済み)

5. デフォルトでは英語で名前やフレーズが生成されるので, `config/app.php`の`faker_locale`を`ja_JP`に変更

6. `./vendor/bin/sail php artisan db:seed`で10個のダミーデータがAlcohols tableに生成されるはず．．phpMyAdminで確認