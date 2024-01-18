# Índice
- [Ubuntu](#limpieza-y-aislamiento-en-ubuntu)
- [Windows](#limpieza-y-aislamiento-en-windows)
- [Reparto de Tareas](#reparto-de-tareas)

# Limpieza y aislamiento en ubuntu

## Pasos

- [Instalación limpia](#instalación-limpia)
- [Hardening del servidor](#hardening-del-servidor)
- [Referencias](#referencias)

1. Comenzamos instalando una versión minimizada de Ubuntu Server.

   
![Screenshot_1](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/ffb0de16-ff53-49e5-b9f1-764c4ffb006c)

2. Activamos el DHCP en IPv6 y esperamos a que se configure.

  
![Screenshot_2](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/06720fa6-3d52-4e7b-a2e0-642d85ac8af5)
    ![
![Screenshot_3](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/6846edaa-40d1-4d52-9791-87e4761f69d9)

3. Configuramos el perfil.

![Screenshot_4](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/483b367c-5e01-4df2-9c72-0a5d2bf5ec69)

4. Omitimos la instalación del servidor OpenSSH.

![Screenshot_5](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/361370e2-eccf-4dd3-83c7-8eee8f343483)

5. No instalamos ninguna aplicación o servicio adicional.

![Screenshot_6](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/9c83fe02-2865-474c-9ef1-9243f3938670)

## Hardening de Ubuntu Server

Aunque hemos elegido la distribución de Linux Ubuntu Server 23.10 para este ejemplo, hemos de recalcar que éstas son medidas generales de seguridad para cualquier sistema que funcione con el kernel de Linux.

1. Nos aseguramos que no tengamos instalado ningún servicio inseguro, como FTP, TFTP, Telnet o RSH.

  
![Screenshot_7](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/4539b59a-ff41-4c91-af2b-02076f997b36)

2. Restringimos las ***kallsyms***. El fichero /proc/kallsyms contiene información sobre cómo está distribuida la memoria del kernel, de forma que ocultar esta información siempre es una buena idea.

![Screenshot_8](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/6a8db6cf-7265-4f75-8221-de3e60729d78)

3. Nos aseguramos que sólo el ROOT tenga acceso a la herramienta ***PERF***. El nivel 3 deshabilita los eventos de la susodicha herramienta.

![Screenshot_9](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/8cfcb7c6-e492-44cf-b094-07b81f2c26f9)

4. Deshabilitamos el acceso a ***ptrace***, logrando con esto que ningún proceso pueda ser rastreado con esta herramienta.

  
![Screenshot_10](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/f039c1d7-42ad-487e-a5e1-e5814ee87213)

5. Inhabilitamos los ***FIFOs***, que son un tipo de ficheros de Linux que se comportan como tuberías, dado que puede ponerse algo en dicho fichero, saliendo por el otro lado.
  
![Screenshot_11](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/cd871c97-0c29-4602-b2e9-8cde0824a777)
 
![Screenshot_12](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/be343032-37e3-478a-b452-9d7093cba16e)

6. También debemos asegurarnos que sólo el usuario ***ROOT*** tenga una ***UID*** de 0, dado que ésta garantiza el acceso más alto al sistema, y por tanto, otorgándole los privilegios más altos.

![Screenshot_13](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/259a8d96-2f29-4360-9e5a-e53d3fb7f7a2)

7. Otra medida de seguridad consiste en buscar cuentas de usuario que tengan contraseñas vacías, lo que supondría una falla de seguridad importante, y una brecha por la que posibles atacantes podrían tratar de acceder.

![Screenshot_14](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/470a971d-5e82-4f69-a130-03afc98d0992)

8. Nos aseguraremos que el ***KASLR*** del sistema esté activo. Esta técnica de seguridad de los sitemas Linux permite aleatorizar la posición en la memoria virtual del kernel durante el proceso de arranque, dificultando a los atacantes predecir con precisión la ubicación del kernel. Para ello accederemos a la carpeta ***/boot*** e introduciremos el comando **sudo nano config-$(uname -r)**. Luego, dentro del fichero buscaremos la línea **CONFIG_RANDOMIZE_BASE**, y nos cercioraremos que su valor sea exactamente **y**.

![Screenshot_16](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/673c68ee-3c47-414e-a00e-77d7563e4376)

9. La memoria compartida o ***shared memory*** puede suponer un problema de seguridad, dado que se puede utilizar en un ataque contra un servicio en ejecución. Esta permite que dos o más procesos puedan usar el mismo espacio de memoria. Para evitar futuros incidentes, aplicaremos restricciones de seguridad en el directorio /run/shm tales como noexec y nosuid. Para ello debemos editar el fichero /etc/fstab .

   
![Screenshot_18-1](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/b4fedb38-80b2-42fd-95a5-549099a8e714)

![Screenshot_18](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/f0de0e74-16f8-4a54-9693-abb5c8375801)

10. Una de las mayores fuentes de fallas de seguridad y, por consiguiente, de ataques, son las aplicaciones y/o servicios obsoletos, dado que puede llegar a tener vulnerabilidades potencialmente explotables por cibercriminales, y por ello debemos asegurarnos que nuestro sistema realice sus actualizaciones de forma automática, y que además se reinicie después de cada vez, para que éstas tomen efecto. 
    
![Screenshot_21](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/30f2b987-3b6c-4e69-8e94-4fea36feb2e4)
![Screenshot_22](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/2514a192-bb96-4fc7-9d1a-14f1eb840ee1)
![Screenshot_23](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/59b221dd-f2a5-47dd-bf39-98915ca88078)


11. También debemos expulsar del sistema a ***usuarios inactivos***. Para ello prepararemos un contador de 600 segundos que, una vez llegado a 0, expulsará al usuario por inactividad.

![Screenshot_24](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/192c1370-075c-4390-9198-029721e1c03a)
![Screenshot_25](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/d5420d81-e22e-4075-83e0-6ebf96c0f569)


12. Otro punto a tener en cuenta es garantizar que los usuarios no puedan configurar trabajos ***cron***, dado que en caso que un atacante obtenga un shell en su sistema, a menudo se utilizará cron para garantizar que el malware continúe ejecutándose después de reiniciar. Para ello simplemente crearemos un archivo vacío denominado como ***/etc/cron.allow***. Esto funciona debido a que si cron.allow existe, sólo los usuarios indicados en este archivo pueden crear, editar, visualizar o eliminar archivos crontab.

    
![Screenshot_26](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/aabc8261-8479-48be-8501-cb1d87a44945)

13. Los intentos de sesión son algo a tener en cuenta, así como las **fork bomb** (Ataque DoS en el que un proceso se replica continuamente para agotar los recursos disponibles del sistema). Para ello crearemos un nuevo archivo en ***/etc/security/limits.d***, para imponer algunos límites, tanto al número de sesiones por usuario como al límite de tiempo que un usuario puede usar la CPU.

![Screenshot_27](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/6b30bede-9bf7-4aa7-9461-f0c7e482294b)
![Screenshot_28](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/8d09e7b6-0ea7-484e-9615-fddff323d104)

14. Al montar el sistema de archivos /proc con la opción hidepid=2, los usuarios no pueden ver los PID de los procesos de otros usuarios en /proc y, por lo tanto, estos procesos también se vuelven *invisibles* cuando se usan herramientas como top y ps. Para ello editaremos el fichero ***/etc/fstab***.

  
![Screenshot_29](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/af7fc4bb-3baa-4fff-851d-ef88951035d0)

15. Ocultaremos los ***mensajes del kernel*** a otros usuarios además del root.

   
![Screenshot_30](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/abd0c5bc-2cd7-42b2-a40d-e83eb82239fe)

16. También nos protegeremos de los ***enlaces*** físicos y simbólicos.

![Screenshot_31](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/804a2f98-ad03-4133-95e2-f0b6449430b4)

17. Deshabilitaremos la llamada al sistema ***kexec***, que nos permite iniciar un kernel diferente sin pasar por el BIOS y el cargador de inicio.

![Screenshot_32](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/0540057d-f47c-4401-bc10-6141dc97dd14)

18. Mostraremos los ***punteros del kernel*** en /proc como nulos para usuarios que no sean root.

![Screenshot_33](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/7c3c2c4b-f878-4c3a-9f0a-01882d0a2fe4)

19. Inhabilitaremos el acceso al subsistema ***eBPF*** (extended Berkeley Packet Filter) para usuarios que nos sean root. Este subsistema del kernel de Linux permite a usuarios sin privilegios cargar y ejecutar cierto código en el kernel.

![Screenshot_34](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/02d3c219-cd26-440a-9d89-e80040495468)

20. En caso de que el ***compilador BPF Just-In-Time*** esté habilitado (está deshabilitado de forma predeterminada, para ello podemos consultar sysctl net/core/bpf_jit_enable), es posible habilitar un refuerzo adicional contra ciertas vulnerabilidades.

![Screenshot_35](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/f52254d9-3130-4849-8a78-ef590a8ac04a)

21. Y por último, habilitaremos el ***firewall ufw*** y lo configuraremos para que bloquee todo el tráfico entrante, permitiendo el tráfico saliente.

![Screenshot_36](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/c8616dd7-0012-4414-9ff3-6ea90f0f6003)
![Screenshot_37](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/cb8f640c-75f2-40bb-a731-5a7c7067ffb7)

# Limpieza y aislamiento en Windows

Lo primero que hemos de seleccionar es la instalación con experiencia limitada para que Windows no instale servicios y aplicaciones extras que no necesitamos.

![1](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/64deba10-7ec7-4db2-a8c1-2458adcaadc5)


En el siguiente paso es seleccionar que no usemos servicios de ubicación ni tiempo para que no los active.

![2](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/6089c7a4-aacb-4027-aa58-00adec96a56d)


Una vez seleccionado que no use servicios de ubicación, si tenemos un ordenador de sobremesa, no necesitaremos activar los servicios de ubicación para encontrar nuestro dispositivo.

![3](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/0dbf30bb-9860-40bc-bd36-2adecd46f89e)


Seleccionamos que no queremos los servicios de cortana ya que los vamos a desactivar.

![4](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/7fed3516-5e9e-422a-9629-fd1eb2cb37cc)

## Desinstalación de Bloatware de Windows

Si entramos a agregar o quitar programas, tendremos una seleccióin varia de distintos bloatwares que podemos eliminar de nuestro sistema operativo.

Desinstalamos los programas como OneDrive y Solitario.

![5](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/86a32201-af64-454e-8c01-ae58c5880a6b)

Hacemos lo mismo con sticky notes y Skype. Son programas que no vamos a usar en un sistema preparado solo para internet y ofimatica.

![6](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/795dda4c-f71a-41a5-b853-5f88ca6d7c39)

Paint 3D, peliculas y TV, portal de realidad mixta, recomendaciones y Visor 3D son aplicaciones que no vamos a utilizar en un sistema solo para ofimatica e internet.
Tu teléfono pese a ser un programa que no vamos a utilizar, Windows no nos deja desinstalarlo.

![7](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/c4cff9da-02a1-4940-b5bc-6efe29ac8139)

No se nos permite desinstalar la aplicación Xbox Game Bar de windows pero si podemos desinstalar Xbox y Xbox Live.

![8](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/0cab9f50-d83e-41e3-bf32-feae2c8699f1)

Además de todo este Bloatware, podemos desinstalar aplicaciones extras como las siguientes en caso de que no vayamos a utilizarlas. Como el tiempo o mapas.

![9](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/7a10c8e8-1ce1-415c-8fea-8f6710d1b246)
![10](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/fa3099cc-25d1-4cc9-bb0f-6e2c18dca5c0)
![11](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/c7b2d74b-b95f-4215-8dde-92aa902d0745)

## Desactivación de  características de Windows

Una vez desinstalado todo el Bloatware, podemos quitar  caracterísiticas de Windows entrando en características de Windows.

Caracteríticas como el Cliente de Telnet, el cliente TFTP y el cliente vuebeb desativados por defecto en Windows 10 Pro.

Desactivamos Escritor de documentos XPS de Microsoft. Este programa sirve para leer documentos XPS que ya no se usan.

![12](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/17506686-3065-4af8-a881-9064864ed471)

Podemos desinstalar Internet Explorer 11 puesto que ya no se usa gracias a que tenemos Microsoft Edge de Windows que es el nuevo navegador de Microsoft.

![13](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/1d09e8af-b55d-4b40-935c-83655cb368e3)

Desinstalamos el servicio de Samba ya que no lo vamos a usar y puede ser una gran brecha de seguridad.

![14](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/9abb487c-30f5-40d3-ac9b-0406ea1d7131)

Una vez desactivadas las características que no vamos a necesitar, se nos pedirá que reiniciemos Windows.

## Desactivar Servicios de Windows

Desde configuración de Windows podremos desactivar Bluethoot si lo tenemos activado. Si no lo encontramos, solo tendremos que usar el buscador que se encuentra en configuración.
Si no se tiene bluethoot en nuestro dispositivo, esto aparecerá desactivado por defecto.

![15](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/32a3a3ed-c51b-4ccd-b751-45a53d598b3c)

Además podremos desactivar el servicio de escritorio remoto que si no lo encontramos podremos usar igualmente el buscador de configuración. Normalmente viene desactivado por defecto.

![16](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/97ed94ed-4e8c-4328-a92e-bff90ebf711c)

Si entramos por el buscador de Windows a Servicios, podremos desactivar una serie de servicios innecesarios. Muchos de los servicios innecesarios ya vienen  desactivados pero otros innecesarios no están desactivados.

Podemos desactivar los servicios de conexión remota de Windows 10 que nos permiten conectarnos a redes de manera remota y viceversa. Al desactivarlo tomamos una capa más de seguridad.

![17](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/2062cd3a-c26b-401b-a65f-954e211adeb9)

Puesto que hemos desinstalado el bloatware de mapas de Windows, podemos desactivar este servicio.

![18](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/a2a8a850-d5b8-46d5-8d40-93e8b725dcff)

Desactivamos el servicio de captura de SNMP para no recibir ataques SNMP.

![19](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/4a17a738-2cee-4b7a-b1a0-0a989d89991c)

El servicio de Fax si no lo estamos utilizando, podemos desactivarlo.

![20](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/5160eb51-00b1-4e43-afd4-a5501f3775da)

Desactivamos Netlogon ya que no vamos a autenticarnos en ningún dominio.

![21](https://github.com/IES-Rafael-Alberti/INTERMODULAR-G3-2324/assets/92324278/5edfc104-a93a-4fa1-af17-613225175946)

# Reparto de Tareas

- **Redacción, implementación e investigación de medidas en ubuntu**: Juan Manuel Cumbrera López 
- **Redacción, implementación e investigación de medidas en Windows**: Sergio Guerrero Merlo y Christian Romero Oliva (60% y 40%)
- **Maquetado del documento general y unificación**: Christian Romero Oliva
