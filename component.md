### Компоненты
Компоненты находятся в разделе /gy/component/ , далее для каждого компонента свой раздел с название компонента. <br/>
Компоненты нельзя (не рекомендуется) отдельно вызвать из браузера либо подключить include без подключения ядра gy php framework.<br/>
<br/>
Например компонент users_all_tables - выводит всех пользователей в админке gy php framework, его структура: <br/>
/gy/component/users_all_tables/controller.php - тут выполняются действия и запускается шаблон. к контроллеру может подключаться файл модели<br/>
/gy/component/users_all_tables//teplates/0/template.php - это шаблон компонента<br/>
/gy/component/users_all_tables//teplates/0/lang_template.php - это языковой файл компонента, он доступен в шаблне, можно хранить тексты для разных языков<br/>
<br/>
Также в папке компонента (/gy/component/users_all_tables/) может находиться model.php - это должна быть модель в понимание MVC<br/>
Также в папке компонента (/gy/component/users_all_tables/) может находиться файл lang_controller.php - это языковой файл который будет доступен в контролере<br/>
<br/>
### Пример языкового файла компонента<br/>
`<? // языковой файл для шаблона компонента`<br/>
`if ( !defined("GY_GLOBAL_FLAG_CORE_INCLUDE") && (GY_GLOBAL_FLAG_CORE_INCLUDE !== true) ) die( "gy: err include core" );`<br/>

`$mess['rus'] = array(`<br/>
	`'del-user' => 'удалить'`<br/>
`);`<br/>
<br/>

### Пример запуска шаблона компонента из файла controller.php<br/>
`$this->template->show($arRes, $this->arParam);`<br/>
<br/>
### Пример вывода текста из языкового файла в шаблоне компонента<br/>
`<?=$this->lang->GetMessage('del-user');?>`<br/>
<br/>
<br/>