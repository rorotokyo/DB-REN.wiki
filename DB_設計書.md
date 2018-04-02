インフォメーションテーブル　information

番号: id int pk/autoincreament;　  
　  
タイトル：title_name longtext not null;　  
　  
内容：content longtext not null;   
   
日時：time date not null;    

****************************************************  

価格テーブル　price_lists  

番号: id int pk/autoincreament;  
 
種類: category_id int not null fk(categories's id);  

写真: photo longtext not null;  

タイトル: title_name varchar(255) not null;
  
説明: description longtext not null;  

価格: price int not null;   

***************************************************

種類テーブル　categories

番号: id int pk/autoincreament;  

タイトル: title_name unique varchar(255) not null;    

****************************************************

スタッフテーブル staffs  

ID : id int pk/autoincreament;  

名前 : staff_name varchar(255) not null;  

ピーアール : pr longtext not null;  

写真 : photo longtext;  

説明 : description longtext not null; 

******************************************************  

ポジションテーブル positions  

ID : id int pk/autoincreament;  

ポジション : position_name varchar(255) not null;  

******************************************************

スタッフ_ポジションテーブル　staff_position  

ID : id int pk/autoincreament;  

スタッフID : staff_id int fk(staffs's id) not null;  

ポジションID : position_id int fk(positions's id) not null;  

*******************************************************

アクセステーブル　meta_data  

ID : id int pk/autoincreament;  

タイトル : title_name unique varchar(20) not null;  

内容 ：content longtext;    
