ユーザーテーブル　users

番号： id int pk/autoincreament;

ユーザ名：user_name varchar(255) not null;

パスワード: user_password varchar(255) not null;

メールアドレス: user_email varchar(255) not null;

携帯番号：user_phone varchar(255) not null;

データ削除:deleted_at timestamp;

********************************************************

タグテーブル　tags

番号：id int pk/autoincreament;

種類：tag_name varchar(255) not null;

データ削除:deleted_at timestamp;

******************************************************

ショップテーブル　shops

番号: id int pk/autoincreament;

名前: shop_name varchar(255) not null;

住所: shop_address varchar(255) not null;

電話番号: shop_phone varchar(255) not null;

写真: shop_photo longtext not null;
 
データ削除:deleted_at timestamp;

***********************************************************

ショップタグテーブル　shops_tags

番号:id int pk/autoincreament;

ショップ番号: shop_id int fk(shops’s id) not null;

タグ番号: tag_id int fk(tags’s id) not null;

データ削除:deleted_at timestamp;

**********************************************************

消費ヒストリー記録テーブル　histories

番号:id int pk/autoIncreament;

店舗番号：shop_id int fk(shops's id) not null;

ユーザ番号：user_id int fk(users's id) not null;

作成時間:created_at timestamp;

メニュー内容:menu_id varchar(255) fk(menus's id) not null;

データ削除:deleted_at timestamp;

*********************************************************

メニューテーブル　menus

番号:id int pk/autoincreament;

メニュー:menu_name varchar(255) not null;

写真：menu_photo longtext not null;

値段：menu_price varchar(255) not null;

メニュー紹介：menu_content longtext not null;

データ削除:deleted_at timestamp;
