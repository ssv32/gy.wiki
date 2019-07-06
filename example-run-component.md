### # Пример вызова компонента:
`<?
include "./gy/gy.php"; // подключить ядро // include core
	
// пример вызова компонента // example run component
$app->component(
	'form_auth',
	'0',
	array( 
		'test' => 'asd',
		'idComponent' => 1,
	),
	$app->url
);`
