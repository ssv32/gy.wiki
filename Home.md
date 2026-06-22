# gy php framework

(ru):

Это Wiki – даст разъяснение как пользоваться Gy framework, php разработчику и CMS частью Gy framework (пользователю админ панели, например контент менеджеру).

Оглавление: <br/>
[1. Пример запуска gy php framework и вызова компонента](https://github.com/ssv32/gy/wiki/1.-%D0%9F%D1%80%D0%B8%D0%BC%D0%B5%D1%80-%D0%B7%D0%B0%D0%BF%D1%83%D1%81%D0%BA%D0%B0-gy-php-framework-%D0%B8-%D0%B2%D1%8B%D0%B7%D0%BE%D0%B2%D0%B0-%D0%BA%D0%BE%D0%BC%D0%BF%D0%BE%D0%BD%D0%B5%D0%BD%D1%82%D0%B0-%7C-example-run-gy-php-framework-and-include-component) <br/>
[2. gy установка базы данных mysql](https://github.com/ssv32/gy/wiki/2.--gy-%D1%83%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-%D0%B1%D0%B0%D0%B7%D1%8B-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85-mysql-%7C--gy-install-db-from-mysql)<br/>
[3. gy настройки ядра](https://github.com/ssv32/gy/wiki/3.-gy-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8-%D1%8F%D0%B4%D1%80%D0%B0-%7C--gy-core-options)<br/>
[4. Компоненты](https://github.com/ssv32/gy/wiki/4.-%D0%9A%D0%BE%D0%BC%D0%BF%D0%BE%D0%BD%D0%B5%D0%BD%D1%82%D1%8B-%7C--component)<br/>
[5. gy админ панель](https://github.com/ssv32/gy/wiki/5.-gy-%D0%B0%D0%B4%D0%BC%D0%B8%D0%BD-%D0%BF%D0%B0%D0%BD%D0%B5%D0%BB%D1%8C--%7C--gy-admin)<br/>
[6. Работа с пользователями](https://github.com/ssv32/gy/wiki/6.-%D0%A0%D0%B0%D0%B1%D0%BE%D1%82%D0%B0-%D1%81-%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D1%8F%D0%BC%D0%B8--%7C-Users)<br/>
[7. Пользовательские группы доступа](https://github.com/ssv32/gy/wiki/7.-%D0%9F%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D1%8C%D1%81%D0%BA%D0%B8%D0%B5-%D0%B3%D1%80%D1%83%D0%BF%D0%BF%D1%8B-%D0%B4%D0%BE%D1%81%D1%82%D1%83%D0%BF%D0%B0-%7C--User-group)<br/>
[8. Контейнер данных](https://github.com/ssv32/gy/wiki/8.-%D0%9A%D0%BE%D0%BD%D1%82%D0%B5%D0%B9%D0%BD%D0%B5%D1%80-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85-%7C-%D0%A1ontainer-Data)<br/>
[9. Работа с кешем](https://github.com/ssv32/gy/wiki/9.-%D0%A0%D0%B0%D0%B1%D0%BE%D1%82%D0%B0-%D1%81-%D0%BA%D0%B5%D1%88%D0%B5%D0%BC-%7C-cache)<br/>
[10. Пользовательская директория для кастомизации](https://github.com/ssv32/gy/wiki/10.-%D0%9F%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D1%8C%D1%81%D0%BA%D0%B0%D1%8F-%D0%B4%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%BE%D1%80%D0%B8%D1%8F-%D0%B4%D0%BB%D1%8F-%D0%BA%D0%B0%D1%81%D1%82%D0%BE%D0%BC%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D0%B8-%7C-customDir)<br/>
[11. Работа с репозиторием](https://github.com/ssv32/gy/wiki/11.-%D0%A0%D0%B0%D0%B1%D0%BE%D1%82%D0%B0-%D1%81-%D1%80%D0%B5%D0%BF%D0%BE%D0%B7%D0%B8%D1%82%D0%BE%D1%80%D0%B8%D0%B5%D0%BC-%7C-Repository)<br/>
[12 Модули](https://github.com/ssv32/gy/wiki/12-%D0%9C%D0%BE%D0%B4%D1%83%D0%BB%D0%B8-%7C-Modules)<br/>
[13. Использование базы данных PhpFileSql](https://github.com/ssv32/gy/wiki/13.-%D0%98%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%B1%D0%B0%D0%B7%D1%8B-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85-PhpFileSql-%7C--Database-usage-PhpFileSql)<br/>
[14. Как добавить любую базу данных в gy](https://github.com/ssv32/gy/wiki/14.-%D0%9A%D0%B0%D0%BA-%D0%B4%D0%BE%D0%B1%D0%B0%D0%B2%D0%B8%D1%82%D1%8C-%D0%BB%D1%8E%D0%B1%D1%83%D1%8E-%D0%B1%D0%B0%D0%B7%D1%83-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85-%D0%B2-gy-%7C--How-to-add-any-database-to-gy)<br/>
[15. Работа со страницами сайта](https://github.com/ssv32/gy/wiki/15.-%D0%A0%D0%B0%D0%B1%D0%BE%D1%82%D0%B0-%D1%81%D0%BE-%D1%81%D1%82%D1%80%D0%B0%D0%BD%D0%B8%D1%86%D0%B0%D0%BC%D0%B8-%D1%81%D0%B0%D0%B9%D1%82%D0%B0-%7C-Working-with-site-pages-(Website-page-builder))<br/>
[16. Автозагрузка классов](https://github.com/ssv32/gy/wiki/16.-%D0%90%D0%B2%D1%82%D0%BE%D0%B7%D0%B0%D0%B3%D1%80%D1%83%D0%B7%D0%BA%D0%B0-%D0%BA%D0%BB%D0%B0%D1%81%D1%81%D0%BE%D0%B2-%7C-Class-autoloading)<br/>
[17. 404 страница и защита админки (открытие админки по уникальной ссылке)](https://github.com/ssv32/gy/wiki/17.-404-%D1%81%D1%82%D1%80%D0%B0%D0%BD%D0%B8%D1%86%D0%B0-%D0%B8-%D0%B7%D0%B0%D1%89%D0%B8%D1%82%D0%B0-%D0%B0%D0%B4%D0%BC%D0%B8%D0%BD%D0%BA%D0%B8-(%D0%BE%D1%82%D0%BA%D1%80%D1%8B%D1%82%D0%B8%D0%B5-%D0%B0%D0%B4%D0%BC%D0%B8%D0%BD%D0%BA%D0%B8-%D0%BF%D0%BE-%D1%83%D0%BD%D0%B8%D0%BA%D0%B0%D0%BB%D1%8C%D0%BD%D0%BE%D0%B9-%D1%81%D1%81%D1%8B%D0%BB%D0%BA%D0%B5)--%7C-404-page-and-protection-of-the-admin-panel-(opening-the-admin-panel-using-a-unique-link))<br/>
[18. Возможные неисправности при установке](https://github.com/ssv32/gy/wiki/18.-%D0%92%D0%BE%D0%B7%D0%BC%D0%BE%D0%B6%D0%BD%D1%8B%D0%B5-%D0%BD%D0%B5%D0%B8%D1%81%D0%BF%D1%80%D0%B0%D0%B2%D0%BD%D0%BE%D1%81%D1%82%D0%B8-%D0%BF%D1%80%D0%B8-%D1%83%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B5)<br/>

<br/><br/>
-----
(en):

This Wiki explains how to use the Gy framework, php developer and CMS part of the Gy framework (admin panel user, eg content manager).

Table of contents: <br/>
[1. Example run gy php framework and include component](https://github.com/ssv32/gy/wiki/1.-%D0%9F%D1%80%D0%B8%D0%BC%D0%B5%D1%80-%D0%B7%D0%B0%D0%BF%D1%83%D1%81%D0%BA%D0%B0-gy-php-framework-%D0%B8-%D0%B2%D1%8B%D0%B7%D0%BE%D0%B2%D0%B0-%D0%BA%D0%BE%D0%BC%D0%BF%D0%BE%D0%BD%D0%B5%D0%BD%D1%82%D0%B0-%7C-example-run-gy-php-framework-and-include-component) <br/>
[2. Gy install db from mysql](https://github.com/ssv32/gy/wiki/2.--gy-%D1%83%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-%D0%B1%D0%B0%D0%B7%D1%8B-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85-mysql-%7C--gy-install-db-from-mysql)<br/>
[3. Gy core options](https://github.com/ssv32/gy/wiki/3.-gy-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8-%D1%8F%D0%B4%D1%80%D0%B0-%7C--gy-core-options)<br/>
[4. Component](https://github.com/ssv32/gy/wiki/4.-%D0%9A%D0%BE%D0%BC%D0%BF%D0%BE%D0%BD%D0%B5%D0%BD%D1%82%D1%8B-%7C--component)<br/>
[5. Gy admin](https://github.com/ssv32/gy/wiki/5.-gy-%D0%B0%D0%B4%D0%BC%D0%B8%D0%BD-%D0%BF%D0%B0%D0%BD%D0%B5%D0%BB%D1%8C--%7C--gy-admin)<br/>
[6. Users](https://github.com/ssv32/gy/wiki/6.-%D0%A0%D0%B0%D0%B1%D0%BE%D1%82%D0%B0-%D1%81-%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D1%8F%D0%BC%D0%B8--%7C-Users)<br/>
[7. User group](https://github.com/ssv32/gy/wiki/7.-%D0%9F%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D1%8C%D1%81%D0%BA%D0%B8%D0%B5-%D0%B3%D1%80%D1%83%D0%BF%D0%BF%D1%8B-%D0%B4%D0%BE%D1%81%D1%82%D1%83%D0%BF%D0%B0-%7C--User-group)<br/>
[8. Сontainer Data](https://github.com/ssv32/gy/wiki/8.-%D0%9A%D0%BE%D0%BD%D1%82%D0%B5%D0%B9%D0%BD%D0%B5%D1%80-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85-%7C-%D0%A1ontainer-Data)<br/>
[9. Сache](https://github.com/ssv32/gy/wiki/9.-%D0%A0%D0%B0%D0%B1%D0%BE%D1%82%D0%B0-%D1%81-%D0%BA%D0%B5%D1%88%D0%B5%D0%BC-%7C-cache)<br/>
[10. customDir](https://github.com/ssv32/gy/wiki/10.-%D0%9F%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D1%8C%D1%81%D0%BA%D0%B0%D1%8F-%D0%B4%D0%B8%D1%80%D0%B5%D0%BA%D1%82%D0%BE%D1%80%D0%B8%D1%8F-%D0%B4%D0%BB%D1%8F-%D0%BA%D0%B0%D1%81%D1%82%D0%BE%D0%BC%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D0%B8-%7C-customDir)<br/>
[11. Repository](https://github.com/ssv32/gy/wiki/11.-%D0%A0%D0%B0%D0%B1%D0%BE%D1%82%D0%B0-%D1%81-%D1%80%D0%B5%D0%BF%D0%BE%D0%B7%D0%B8%D1%82%D0%BE%D1%80%D0%B8%D0%B5%D0%BC-%7C-Repository)<br/>
[12 Modules](https://github.com/ssv32/gy/wiki/12-%D0%9C%D0%BE%D0%B4%D1%83%D0%BB%D0%B8-%7C-Modules)<br/>
[13. Database usage PhpFileSql](https://github.com/ssv32/gy/wiki/13.-%D0%98%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%B1%D0%B0%D0%B7%D1%8B-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85-PhpFileSql-%7C--Database-usage-PhpFileSql)<br/>
[14. How to add any database to gy](https://github.com/ssv32/gy/wiki/14.-%D0%9A%D0%B0%D0%BA-%D0%B4%D0%BE%D0%B1%D0%B0%D0%B2%D0%B8%D1%82%D1%8C-%D0%BB%D1%8E%D0%B1%D1%83%D1%8E-%D0%B1%D0%B0%D0%B7%D1%83-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85-%D0%B2-gy-%7C--How-to-add-any-database-to-gy)<br/>
[15. Working with site pages (Website page builder)](https://github.com/ssv32/gy/wiki/15.-%D0%A0%D0%B0%D0%B1%D0%BE%D1%82%D0%B0-%D1%81%D0%BE-%D1%81%D1%82%D1%80%D0%B0%D0%BD%D0%B8%D1%86%D0%B0%D0%BC%D0%B8-%D1%81%D0%B0%D0%B9%D1%82%D0%B0-%7C-Working-with-site-pages-(Website-page-builder))<br/>
[16. Class autoloading](https://github.com/ssv32/gy/wiki/16.-%D0%90%D0%B2%D1%82%D0%BE%D0%B7%D0%B0%D0%B3%D1%80%D1%83%D0%B7%D0%BA%D0%B0-%D0%BA%D0%BB%D0%B0%D1%81%D1%81%D0%BE%D0%B2-%7C-Class-autoloading)<br/>
[17. 404 page and protection of the admin panel (opening the admin panel using a unique link)](https://github.com/ssv32/gy/wiki/17.-404-%D1%81%D1%82%D1%80%D0%B0%D0%BD%D0%B8%D1%86%D0%B0-%D0%B8-%D0%B7%D0%B0%D1%89%D0%B8%D1%82%D0%B0-%D0%B0%D0%B4%D0%BC%D0%B8%D0%BD%D0%BA%D0%B8-(%D0%BE%D1%82%D0%BA%D1%80%D1%8B%D1%82%D0%B8%D0%B5-%D0%B0%D0%B4%D0%BC%D0%B8%D0%BD%D0%BA%D0%B8-%D0%BF%D0%BE-%D1%83%D0%BD%D0%B8%D0%BA%D0%B0%D0%BB%D1%8C%D0%BD%D0%BE%D0%B9-%D1%81%D1%81%D1%8B%D0%BB%D0%BA%D0%B5)--%7C-404-page-and-protection-of-the-admin-panel-(opening-the-admin-panel-using-a-unique-link))<br/>

<br/><br/>