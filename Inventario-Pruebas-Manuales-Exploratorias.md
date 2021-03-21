# PRUEBAS EXPLORATORIAS

**Aplicación bajo pruebas:** Ghost

**Versión:** 3.41.1

**Ambiente de pruebas:** 

Ingeniero 1 (Pilar Guataquira): Google Chrome, Version 88.0.4324.96, App de escritorio. Sistema Operativo Windows 10 - Orientación Landscape

Ingeniero 2 (Marisela Del Valle): Google Chrome, Version 88.0.4324.96, macOS Big Sur Version 11.1 - Orientación Landscape 

## LISTADO DE FUNCIONALIDADES

| ID FUNCIONALIDAD  | DESCRIPCIÓN DE FUNCIONALIDAD  |
|---|---|
| F01 | La aplicación debe permitir crear un post  |
| F02 | La aplicación permite editar un post ya publicado |
| F03 | La aplicación permite eliminar post  |
| F04 | La aplicación permite crear páginas  |
| F05 | La aplicación permite eliminar páginas  |
| F06 | La aplicación permite crear opciones de navegación |
| F07 | La aplicación permite eliminar opciones de navegación |
| F08 | La aplicación permite editar opciones de navegación |
| F09 | La aplicación permite invitar a otras personas para hacer trabajo colaborativo  |
| F10 | La aplicación permite gestionar a los miembros (staff)  |
| F11 | La aplicación permite crear etiquetas (TAGS)  |
| F12 | La aplicación permite editar etiquetas (TAGS)  |
| F13 | La aplicación permite eliminar etiquetas (TAGS)  |
| F14 | La aplicación permite visualizar cómo está quedando la página (blog)  |
| F15 | La aplicación permite editar páginas  |
| F16 | La aplicación permite hacer ajustes generales  |
| F17 | La aplicación permite gestionar las integraciones  |
| F18 | Creación de cuenta para administrador de la aplicación  |
| F19 | Cierre de sesión del usuario que se encuentra loggeado en la aplicación  |
| F20 | Recuperación de contraseña para el usuario que desea iniciar sesión en la aplicación  |
| F21 | Inicio de sesión para usuario registrado en la aplicación  |
| F22 | Edición de correo del usuario loggeado en la aplicación  |
| F23 | Edición de contraseña del usuario loggeado en la aplicación  |


Nota: Los issues reportados en la siguiente sección, se encuentran en este mismo repositorio, en la sección Issues (https://github.com/maridelvalle15/ghost-automated-tests/issues)

## ESCENARIOS DE PRUEBAS EJECUTADOS

|  Id. prueba | Fecha (dd/mm/aaaa)  | Autor/Tester  | Funcionalidad  |  Requerimiento (Func., No func.) | Tipo de escenario (Positivo, Negativo, Mix)  | Nombre del escenario  | Enlace a video de la prueba  |  Errores encontrados (Id de las incidencias) |
|---|---|---|---|---|---|---|---|---|
|PR001   | 31/01/2021  |  * Pilar Guataquira | F01  | Funcional  | Positivo  | Crear Post título corto  | [Video PR001](https://drive.google.com/file/d/12219hTEr2Fl5AZEBNNuAriQ0mdSNO7Pi/view?usp=sharing)  | No Aplica  |
|PR002   | 31/01/2021  | Pilar Guataquira  | F01  | Funcional  | Negativo  | Crear Post título largo  | [Video PR002](https://drive.google.com/file/d/1cnlOk3684-4nk1Kr2hW8B1FWHERorr4i/view?usp=sharing)  |  Exploratorias-F01-Issue1 |
|PR003   | 31/01/2021  | Marisela Del Valle  | F01  | Funcional  | Positivo  | Se debe poder crear un post de manera exitosa  | [Video PR003](https://drive.google.com/file/d/1X0xkGsBPtU2oDKGQgj_87GIfcrE5CHn4/view?usp=sharing)  | No Aplica  |
|PR004   | 31/01/2021  | Marisela Del Valle  | F01  | Funcional  | Positivo  | Al crear un post éste debe ser visible en la previsualización del sitio  |  [Video PR004](https://drive.google.com/file/d/1UUWla9fVhyNs-aTRwqN5OjqXKswaK5kf/view?usp=sharing) | No Aplica  |
|PR005   | 31/01/2021  |  Pilar Guataquira | F02  | Funcional  | Positivo  | Editar Post publicado por el autor logueado  |  [Video PR005](https://drive.google.com/file/d/1F81O-IsNJ-GvuzjBI6JDCIyHE7kT7QOk/view?usp=sharing) | No Aplica  |
|PR006   | 31/01/2021  | Pilar Guataquira  | F02  | Funcional  | Positivo  | Editar Post Publicado Otro Autor  | [Video PR006](https://drive.google.com/file/d/19oGHr0GJjjvhD99HVdrya81QHv9O_HTH/view?usp=sharing)  | No Aplica  |
|PR007   | 31/01/2021  | Marisela Del Valle  | F02  | Funcional  | Positivo  | Se debe poder editar un post de manera exitosa  | [Video PR007](https://drive.google.com/file/d/1eb4GQsqnULLA6ToQKIlKAfnSLl0UiZrL/view?usp=sharing)  |  No Aplica |
|PR008   | 31/01/2021  | Marisela Del Valle  | F02  | Funcional  | Positivo  |  Al editar un post los cambios deben verse reflejados en la previsualización del sitio | [Video PR008](https://drive.google.com/file/d/14UYHPUMnrsQO-E6xdogbLSDZEP7ydoRr/view?usp=sharing)  | No Aplica  |
|PR009   | 31/01/2021  | Pilar Guataquira  | F03  | Funcional  | Positivo   |  Eliminar Post Publicado |  [Video PR009](https://drive.google.com/file/d/1NvFZZdERShFZXBy-Yz39-o4EZPvdR5yi/view?usp=sharing) | No Aplica  |
|PR010   | 31/01/2021  | Pilar Guataquira  | F03  | Funcional  | Positivo   | Eliminar Post No Publicado  | [Video PR010](https://drive.google.com/file/d/1NND0eR6vFyMyOm5mgSrMsFPA7G73fE0n/view?usp=sharing)  | No Aplica  |
|PR011   | 31/01/2021  | Pilar Guataquira  | F04  | Funcional  | Positivo  | Crear Nueva Página  | [Video PR011](https://drive.google.com/file/d/1dE6alrAUWmH7KCsgolSL4XOhGcWdugdw/view?usp=sharing)  | No Aplica  |
|PR012   | 31/01/2021  | Pilar Guataquira  | F04  | Funcional  | Positivo  | Crear Nueva Página con mismo título  | [Video PR012](https://drive.google.com/file/d/1HaLUjrx3r_2csqOcFbU1N2AFbQEVIDJF/view?usp=sharing)  | Exploratorias-F04-Issue1  |
|PR013   | 31/01/2021  | Pilar Guataquira   | F05  | Funcional  | Positivo  | Eliminar Página Publicada  |  [Video PR013](https://drive.google.com/file/d/1dbuLs4kdmBXgLdzYFplzzCa8kaqhrZMG/view?usp=sharing) | No Aplica  |
|PR014   | 31/01/2021  | Pilar Guataquira   | F05  | Funcional  | Positivo  | Eliminar Página No Publicada  | [Video PR014](https://drive.google.com/file/d/1eQOUCyspiQgEOtnjOsgAk4tSty5Gmj8S/view?usp=sharing)  | No Aplica  |
|PR015   | 31/01/2021  | Pilar Guataquira - Marisela Del Valle | F06  |  Funcional | Positivo  |  Creación de una Opciones de Navegación (de nueva pestaña) en el Blog |  [Video PR015 - Pilar](https://drive.google.com/file/d/1YGuua5RWo9UfBoHTnkl_BS4ZLfgRFzek/view?usp=sharing) [Video PR015 - Marisela](https://drive.google.com/file/d/1qZJxomOMabLS0ozWLpb3PBDX1AhdRnw5/view?usp=sharing) | No Aplica  |
|PR016   | 31/01/2021  |  Marisela Del Valle  | F06  | Funcional  | Negativo  |  No se debe permitir crear opciones de navegación con campos en blanco |  [Video PR016](https://drive.google.com/file/d/1pf1j8moWQVtq68FJCE9lHPhS_hnDq96u/view) | No Aplica  |
|PR017   | 31/01/2021  | Marisela Del Valle - Pilar Guataquira | F07  | Funcional  | Positivo  | Se debe poder eliminar de manera exitosa las opciones de navegación del sitio  | [Video PR017 - Marisela](https://drive.google.com/file/d/1EYvsCuoT7ym_OD-PbkOLE1fjTm8w9Znk/view?usp=sharing) [Video PR017 - Pilar](https://drive.google.com/file/d/1K_jS-Kv1acxAWzsv9Iwr3pEZSqGDY3lY/view?usp=sharing) | No Aplica  |
|PR018   | 31/01/2021  | Marisela Del Valle  | F07   | Funcional  | Positivo  | Al eliminar una opción de navegación ésta debe de desaparecer en la previsualización del sitio  | [Video PR018](https://drive.google.com/file/d/1F2JNxuAyO4za7bRld1bbh_bRnE9-6Kix/view?usp=sharing)  | No Aplica  |
|PR019   | 31/01/2021  | Marisela Del Valle  | F08   | Funcional  | Positivo  | Se debe poder modificar de manera exitosa las opciones de navegación del sitio  | [Video PR019](https://drive.google.com/file/d/1SMurrUvo4aj24U_Rlq10NqsfaGb04AN9/view?usp=sharing)  | No Aplica  |
|PR020   | 31/01/2021  | Marisela Del Valle  | F08   | Funcional  | Positivo  |  Al editar las opciones de navegación se deben ver los cambios en la previsualización del sitio | [Video PR020](https://drive.google.com/file/d/1EBsAC5UM46Txa3SibCoO9jKUm6DHhiGH/view?usp=sharing)  | No Aplica  |
|PR021   | 31/01/2021  | Pilar Guataquira - Marisela Del Valle  | F09  | Funcional  | Negativo  | Enviar invitación a nuevo colaborador  | [Video PR021 - Pilar](https://drive.google.com/file/d/1yZ1aIsvDSuLPCVq5tdQoAtN1WVyjkwKG/view?usp=sharing) [Video PR021 - Marisela](https://drive.google.com/file/d/1qcxyNIrhUy4pMxAEUb5A96bnL51f7mf2/view?usp=sharing) | Exploratorias-F09-Issue1 - Exploratorias-F09-Issue2 |
|PR022   | 30/01/2021  | Marisela Del Valle  | F09  | Funcional  | Positivo  | Continuar sin necesidad de invitar usuarios como colaboradores  | [Video PR022](https://drive.google.com/file/d/1F_uRnnrU6TDuW7Np5OZFoAgxR0TUEsJJ/view?usp=sharing)  | No Aplica  |
|PR023   | 31/01/2021  | Pilar Guataquira  |  F09 | Funcional  | Positivo  | Enviar invitación a e-mail (usuario) ya existente  | [Video PR023](https://drive.google.com/file/d/1zokBNTH2rq9kuXqlc0ywkhUY7M_lsQvz/view?usp=sharing)  | No Aplica  |
|PR024   | 31/01/2021  | Pilar Guataquira  | F10  | Funcional  |  Positivo  | Revocar invitación enviada  | [Video PR024](https://drive.google.com/file/d/1Upv1myjQ7IgQRHUHcijWNgKH8azU8y34/view?usp=sharing)  | No Aplica  |
|PR025   | 31/01/2021  | Pilar Guataquira  | F10  | Funcional  | Positivo  | Cambiar rol a usuario colaborador  |  [Video PR025 - Pilar](https://drive.google.com/file/d/1kx2JYf2Vk1-RqAXj67gCQOj87IeC2Clt/view?usp=sharing) [Video PR025 - Marisela](https://drive.google.com/file/d/1lJOVMqrnnINeICSQvmE9xe9KaSke_m6d/view?usp=sharing)| No Aplica   |
|PR026   | 31/01/2021  | Marisela Del Valle  | F10  | Funcional  |  Positivo | Se debe poder editar los datos de los usuarios colaboradores de manera exitosa  | [Video PR026](https://drive.google.com/file/d/1wkiznk3lII8OsXjSqX1soHwPvRdC72rf/view?usp=sharing)  | No Aplica   |
|PR027   | 31/01/2021  |  Pilar Guataquira   |  F11 |  Funcional |   Positivo |  Crear Nueva Etiqueta (Tag)  |  [Video PR027](https://drive.google.com/file/d/1xqS6m3NmD3aRV2r-bBNnfud90NT3cZum/view?usp=sharing) | No Aplica  |
|PR028   | 31/01/2021  | Pilar Guataquira  | F11  |  Funcional | Positivo  | Crear Nueva Etiqueta con mismo título  | [Video PR028](https://drive.google.com/file/d/1Efr5H-a1u4UdnZhn-isGxW5OKVN107X-/view?usp=sharing)  | Exploratorias-F11-Issue2  |
|PR029   | 31/01/2021  | Marisela Del Valle  | F11 | Funcional   | Negativo  | Se debe mostrar un mensaje de validación al intentar crear un tag sin nombre  | [Video PR029](https://drive.google.com/file/d/1ESsWWXVVKa0fPnFNS2D59XHDo70a_tJO/view?usp=sharing)  | No Aplica  |
|PR030   | 31/01/2021  | Marisela Del Valle  | F11  | Funcional  | Negativo  | Se debe poder crear un tag de manera exitosa después de corregir el error de no ingresar un nombre  | [Video PR030](https://drive.google.com/file/d/1zxuDKJJ4yFDyNt0ZaMC0JlEtuZn_n65l/view?usp=sharing) | Exploratorias-F11-Issue1|
|PR031   | 31/01/2021  | Pilar Guataquira   |  F12 |  Funcional |   Positivo | Editar Nombre Etiqueta  | [Video PR031](https://drive.google.com/file/d/1aHDjB-XlUZq8FIYJLDa5Z1TAIOlQ_-lx/view?usp=sharing) | No Aplica  |
|PR032   | 31/01/2021  | Pilar Guataquira   |  F12 |  Funcional |   Negativo | Editar descripción de la etiqueta  |  [Video PR032](https://drive.google.com/file/d/1_LxeJaksp9Qbh_IiVRmggIv9YTc0NPU4/view?usp=sharing) | Exploratorias-F12-Issue1 |
|PR033   | 31/01/2021  | Pilar Guataquira   |  F13 |  Funcional |   Positivo |  Eliminar etiqueta no usada | [Video PR033](https://drive.google.com/file/d/1DogvjjjMZtdPA23VRcX4JlT5G_cEc1kQ/view?usp=sharing)  | No Aplica  |
|PR034   | 31/01/2021  | Pilar Guataquira   |  F13 |  Funcional |   Positivo | Eliminar etiqueta usada  | [Video PR034](https://drive.google.com/file/d/1nH-EuFpzTzbgZtvDiSuIN86uvL9VHcrp/view?usp=sharing)  | No Aplica  |
|PR035   | 31/01/2021  |  Pilar Guataquira   |  F14 |  Funcional |   Positivo | Visualizar blog dentro de la herramienta | [Video PR035](https://drive.google.com/file/d/1WswAwob02HVQCYy2rX5YYfzGej2ddWDp/view?usp=sharing)  | No Aplica  |
|PR036   | 31/01/2021  |  Pilar Guataquira   |  F14 |  Funcional |   Positivo |  Visualizar blog fuera de la herramienta | [Video PR036](https://drive.google.com/file/d/1M6IiR8WoeUHEMYTsVUOuxWN7kXuIaX1q/view?usp=sharing)  | No Aplica  |
|PR037   | 31/01/2021  | Pilar Guataquira   |  F15 |  Funcional |   Positivo | Editar página publicada | [Video PR037](https://drive.google.com/file/d/1m6J2wuOCz1OCpPK_KAP3nxKvManXb_Qk/view?usp=sharing)  | No Aplica  |  
|PR038   | 31/01/2021  | Pilar Guataquira   |  F15 |  Funcional |   Positivo | Editar página no publicada y con título muy largo  | [Video PR038](https://drive.google.com/file/d/1KlVUbpmuNkzLMiMLY0hQaRZmpIIW9fpH/view?usp=sharing)  | No Aplica  |
|PR039   | 31/01/2021  | Pilar Guataquira   |  F16 |  Funcional |   Positivo | Editar zona horaria de la página | [Video PR039](https://drive.google.com/file/d/1YRgUed6dK-2vG32_8Ff6FVSiREYB3kY2/view?usp=sharing)  | No Aplica  |
|PR040   | 31/01/2021  | Pilar Guataquira   |  F16 |  Funcional |   Positivo | Editar título y descripción  | [Video PR040](https://drive.google.com/file/d/13LhnoCzQG3hl8HjsoCiZPxAhf9gCTk9X/view?usp=sharing)  | No Aplica  |
|PR041   | 31/01/2021  |  Pilar Guataquira   |  F17 |  Funcional |   Positivo | Desactivar integración  | [Video PR041](https://drive.google.com/file/d/1fI-zQB_uX6yIiYZprYzipyUZJw5F6GOE/view?usp=sharing)  | No Aplica  |
|PR042   | 31/01/2021  |  Pilar Guataquira   |  F17 |  Funcional |   Positivo | Activar Integración  | [Video PR042](https://drive.google.com/file/d/1zHvB3etoB-GXE5v5v0KTzZLw9Nyh6NsK/view?usp=sharing)  | No Aplica  |
|PR043   | 30/01/2021  | Marisela Del Valle  | F18  | Funcional  | Positivo  | Creación exitosa de cuenta | [Video PR043](https://drive.google.com/file/d/1b3R_0Z9W_OBY2ah4W8qyRA-w3eYj-apy/view?usp=sharing)  | No Aplica  |
|PR044   |  30/01/2021  |Marisela Del Valle  | F18  | Funcional  | Negativo  | Debe mostrar mensaje de validación al intentar crear la cuenta con el nombre del usuario en blanco | [Video PR044](https://drive.google.com/file/d/1GIcTpPVvjxTPFPb7bU1O24iCtUBp0Lpk/view?usp=sharing)  | Exploratorias-F18-Issue1 |
|PR045   | 30/01/2021  | Marisela Del Valle  | F19  | Funcional  | Positivo  | Carga de página de inicio de sesión al seleccionar la acción de cierre de sesión | [Video PR045](https://drive.google.com/file/d/1s8-Lw9m4mENhK3f3UUvWJzzv4Q_sOA1i/view?usp=sharing)  | No Aplica  |
|PR046   | 30/01/2021  | Marisela Del Valle  | F19  | Funcional  | Positivo  | Al recargar la página el usuario debe aparecer efectivamente desloggeado | [Video PR046](https://drive.google.com/file/d/1COFiOgb5l8D0H1YFqYvQxAe_EVI40tUb/view?usp=sharing)  | No Aplica  |
|PR047   | 30/01/2021  | Marisela Del Valle  | F20  | Funcional  | Positivo  | Al ingresar un correo que no existe debe mostrar un mensaje de validación | [Video PR047](https://drive.google.com/file/d/1XKuEngfkSKsyGwNQbOf6pYKneghoSy8I/view?usp=sharing)  | No Aplica  |
|PR048   | 30/01/2021  | Marisela Del Valle  | F20  | Funcional  | Negativo  | Al ingresar un correo registrado debe enviar un correo con las instrucciones para reestablecer la contraseña | [Video PR048](https://drive.google.com/file/d/10TtA04a0atAA8HtyW4Njyntr4a5ftSMI/view?usp=sharing)  | Exploratorias-F20-Issue1  |
|PR049   | 30/01/2021  | Marisela Del Valle  | F21  | Funcional  | Positivo  | Inicio de sesión exitoso con las credenciales correctas | [Video PR049](https://drive.google.com/file/d/1RFBcA9fQPwlrvQei2E0Di3jli6UQDg1S/view?usp=sharing)  | No Aplica  |
|PR050   | 30/01/2021  | Marisela Del Valle  | F21  | Funcional  | Negativo  | Mostrar mensaje de validación al ingresar contraseña incorrecta | [Video PR050](https://drive.google.com/file/d/1XamCFxXyuBvWu6JgFcnfSOvAftYPbK1T/view?usp=sharing)  | No Aplica |
|PR051   | 30/01/2021  | Marisela Del Valle  | F22  | Funcional  | Positivo  | El usuario debe poder modificar su correo de manera exitosa | [Video PR051](https://drive.google.com/file/d/1F8TQr540VPvZ7jYKI7fB_uTq8yhOZ0uT/view?usp=sharing)  | No Aplica  |
|PR052   | 30/01/2021  | Marisela Del Valle  | F22  | Funcional  | Negativo  | El usuario no debe poder ingresar sesión con su correo antiguo | [Video PR052](https://drive.google.com/file/d/10lo-98Z1CApWelT9nBFg9M9fvzBxVu6z/view?usp=sharing)  | No Aplica  |
|PR053   | 30/01/2021  | Marisela Del Valle  | F23  | Funcional  | Positivo  |  El usuario debe poder modificar su contraseña de manera exitosa| [Video PR053](https://drive.google.com/file/d/1ZZZjE92d3yNYB8wcytD5jAU-bMskKIg6/view?usp=sharing) | No Aplica  |
|PR054   | 30/01/2021  | Marisela Del Valle  | F23  | Funcional  | Positivo  |  El usuario debe poder iniciar sesión con su nueva contraseña| [Video PR054](https://drive.google.com/file/d/1uX_gYojPYs_ZsqzQEHdim0NDM2oc0MEE/view?usp=sharing) | No Aplica  |
|PR055   |  31/01/2021  | Marisela Del Valle  | F09  | Funcional  | Negativo  | Debe mostrarse mensaje de validación al ingresar correo inválido | [Video PR055](https://drive.google.com/file/d/1FyiarOtz8nGh2S8K_p3GU5M7PnMeB6lH/view?usp=sharing)  | No Aplica |
