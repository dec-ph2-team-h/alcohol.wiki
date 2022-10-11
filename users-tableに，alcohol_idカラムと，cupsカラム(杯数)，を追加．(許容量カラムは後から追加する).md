6.13のマイグレーションの作成を参考にしている

## usersテーブルにalcohol_idを追加
```
./vendor/bin/sail php artisan make:migration add_alcohol_id_to_users_table
```
### 結果
`
Info Created Migration
`
### 作成したマイグレーションファイルを編集
``` 
// database\migrations\2022_10_11_151218_add_alcohol_id_to_users_table.php

<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     *
     * @return void
     */
    public function up()
    {
        Schema::table('users', function (Blueprint $table) {
            // 1行追加
            $table->foreignId('alcohol_id')->after('name')->nullable()->constrained()->cascadeOnDelete();
        });
    }

    /**
     * Reverse the migrations.
     *
     * @return void
     */
    public function down()
    {
        Schema::table('users', function (Blueprint $table) {
            // 2行追加
            $table->dropForeign(['alcohol_id']);
            $table->dropColumn(['alcohol_id']);
        });
    }
};

```
### マイグレーション実行
```
./vendor/bin/sail php artisan migrate
```
### 結果
`
INFO  Running migrations.
2022_10_11_154847_add_alcohol_id_to_users_table ...................................................................... 904ms DONE
`
### 動作確認
phpmyadminを開いてusersテーブルにalcohol_idが入っていたらok!!

## usersテーブルにcupsを追加
```
./vendor/bin/sail php artisan make:migration add_cups_to_users_table
```
### 結果
`
Info Created Migration
`
### 作成したマイグレーションファイルを編集
```
// database\migrations\2022_10_11_152042_add_cups_to_users_table.php

<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     *
     * @return void
     */
    public function up()
    {
        Schema::table('users', function (Blueprint $table) {
            // 一行追加
            $table->number('cups')->after('alcohol_id')->nullable()->constrained()->cascadeOnDelete();
        });
    }

    /**
     * Reverse the migrations.
     *
     * @return void
     */
    public function down()
    {
        Schema::table('users', function (Blueprint $table) {
            // 1行追加
            $table->dropColumn(['cups']);
        });
    }
};

```
### マイグレーション実行
```
./vendor/bin/sail php artisan migrate
```
### 結果
`
INFO  Running migrations.
2022_10_11_154847_add_cups_to_users_table ...................................................................... 904ms DONE
`
### 動作確認
phpmyadminを開いてusersテーブルにcupsが入っていたらok!!

### カラムの入力
usersテーブルのalcohol_id とcupsの値を入力しておく
(NULLと書いてあるところをダブルクリックすると編集できる)

なお, alcohol_idはalcoholsテーブルのidにある数から選んで入力すること
(alcohol_idはalcoholsテーブルのidと連携しているため)
