### Инструкция запуска проекта

Требования:
* PHP 7.1+
* MySQL
* Composer

## Установка на Debian/Linux с Apache/Nginx:
1. Скачиваем файлы в папку домена на сервере (var/www/domain.name/)
2. Установка_ Composer_ `apt-get install composer`
3. Настройка БД
   В файле .env заменить параметры mysql://[user]:[password]@127.0.0.1:3306 в строке DATABASE_URL на данные от пользователя Mysql
   Командой bin/console doctrine:database:create создать базу данных symfony
   Командой php bin/console make:migration создаём миграцию таблиц 
   Командой php bin/console doctrine:migrations:migrate выполняем миграцию









