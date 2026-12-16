# Laboratorio
instalación de active directory en un windows server 2022.
la maquina le coloque otro adaptador en una red interna con la ip 192.168.100.10.
Windows + R 

<img width="422" height="237" alt="image" src="https://github.com/user-attachments/assets/968eec16-0e13-40b4-941b-d6354750f1d5" />

coloco el ethernet 2 en propiedades y en protocolos de internet version 4

<img width="790" height="636" alt="image" src="https://github.com/user-attachments/assets/b1a3f0e8-5fdf-4374-b7f7-a4cfbb06f107" />

<img width="385" height="442" alt="image" src="https://github.com/user-attachments/assets/88c77623-89b3-472d-867b-a76d09da93ac" />


para instalar el AD nos metemos Administrador del servidor > Administrar > Agregar roles y características.
Siguiente hasta Roles de servidor y marca Servicios de dominio de Active Directory. Acepta agregar las características que pide.
Siguiente hasta el final e Instalar

para crear el dominio nos metemos a la bandera con la señal amarilla en "promover este servidor a controlador de dominio".
Dominio: un grupo de objetos (usuarios, equipos) bajo una misma administración.
Árbol: dominios que comparten un espacio de nombres (por ejemplo lab.local y ventas.lab.local).
Bosque: el contenedor más grande, el límite de seguridad de AD.

se coloco el dominio lab.local
<img width="1277" height="1017" alt="image" src="https://github.com/user-attachments/assets/c068f0f1-a702-4b1d-93de-4b315af05be0" />

avanzamos a opciones de controlador de dominio donde hay varias definiciones.
Nivel funcional del bosque y dominio: define qué versión mínima de Windows Server pueden tener los controladores.
Servidor DNS: AD depende de DNS para funcionar: los equipos encuentran el controlador de dominio consultando DNS. Por eso pusimos antes 192.168.100.10 como DNS del propio servidor.
Catálogo global (GC): es un índice de todos los objetos del bosque, que acelera las búsquedas. El primer DC siempre debe serlo.
RODC (solo lectura):  Es para sucursales remotas.
Contraseña DSRM: es la contraseña del Modo de restauración de servicios de directorio, un arranque especial para reparar AD. No es la del Administrador del dominio.
creamos la contraseña y le damos siguiente 
Opciones de DNS → advertencia sobre delegación
Verás un aviso amarillo: "No se puede crear una delegación para este servidor DNS". Ignóralo. Solo importa si ya existiera un DNS superior (como el de una empresa) al que delegar. al ser una red aislada no existe, así que es normal.

NetBIOS es un sistema de nombres antiguo, pero Windows aún lo usa. Es el nombre corto del dominio, el que usas al iniciar sesión: LAB\Administrator. Se genera solo a partir de lab.local.
<img width="747" height="552" alt="image" src="https://github.com/user-attachments/assets/6a8ec0ba-bd98-4ead-9358-b2113d822333" />

se le da siguiente donde estan las rutas donde son las carpetas donde se guardan:
Base de datos (NTDS.dit): el archivo con todos los usuarios y los hashes de sus contraseñas. Es el botín final de muchos ataques, y lo verás en tu carrera.
Archivos de registro.
SYSVOL: carpeta compartida con scripts y directivas de grupo que se replica a los demás controladores.

se le sigue dando siguiente donde en una nos da la opcion de ver el script en powershell.
<img width="501" height="426" alt="image" src="https://github.com/user-attachments/assets/87fb6137-0ee6-4e4d-9408-66ac2ce007fc" />

se le da siguiente hasta instalar y ahi se reiniciara solo el servidor

Al final de que se reinicie solo se confirma que el dominio existe con el usuario colocado en el inicio de sesion.
<img width="1917" height="1032" alt="image" src="https://github.com/user-attachments/assets/7d251ca5-65e3-4bf6-a6dd-810a6baa4c94" />




