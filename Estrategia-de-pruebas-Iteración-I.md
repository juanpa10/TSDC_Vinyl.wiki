[Documento de Estrategia de pruebas](https://uniandes-my.sharepoint.com/:w:/g/personal/k_tarazonaj_uniandes_edu_co/ERk89JV_Y8dIiG3NCkhUFPsBaFucj4D8uCg805a513DkEg?e=lOtmct)

* [Inventario de pruebas manuales](https://uniandes-my.sharepoint.com/:x:/g/personal/k_tarazonaj_uniandes_edu_co/EQDoKTLVg5FLn9uRVdChqDcBGXcALAH2T8KKdTwM1EATEQ?e=t3dctx)

* Escenarios de pruebas automatizadas
## Escenarios Ajustados Usando Kraken y Cypres

|ID|Escenario|Descripción|Funcionalidades|
|---|---|---|---|
|E1|El usuario editor quiere crear un nuevo post|  **Dado** que soy un usuario administrador del sitio e ingreso a la página de administradores y navego hasta la creación de posts, **Cuando** ingreso nuevos datos como título y contenido al post, lo guardo y navego a la lista de posts, **Entonces** debería ver el post en la lista de post en estado DRAFT|F043,F001,F046,F005|
|E2|El usuario editor quiere publicar un post que había creado previamente| **Dado** que soy un usuario administrador del sitio e ingreso a la página de administradores y navego hasta el listado de post y busco un post en estado Draft, **Cuando** hago uso de la funcionalidad publicar, y voy al home del sitio **Entonces** el post debe quedar publicado y ser visible para cualquier usuario|F001,F002,F046,F006,F043|
|E3|El usuario editor quiere cambiar el título de un post que había publicado anteriormente| **Dado** que soy un usuario administrador e ingreso a la página de administradores y navego hasta el listado de post y busco el post que quiero editar, **Cuando** cambio el título del post, guardo y luego voy al home del sitio, **Entonces** el post debe haber cambiado su título|F001,F002,F046,F006,F043|

