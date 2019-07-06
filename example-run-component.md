### Пример вызова компонента:
`<?`<br/>
`include "./gy/gy.php"; // подключить ядро // include core`<br/>
<br/>
`// пример вызова компонента // example run component`<br/>
`$app->component(`<br/>
`⋅⋅⋅⋅'form_auth',`<br/>
`⋅⋅⋅⋅'0',`<br/>
`⋅⋅⋅⋅array( `<br/>
`⋅⋅⋅⋅⋅⋅⋅⋅'test' => 'asd',`<br/>
`⋅⋅⋅⋅⋅⋅⋅⋅'idComponent' => 1,`<br/>
`⋅⋅⋅⋅),`<br/>
`⋅⋅⋅⋅$app->url`<br/>
`);`<br/>
