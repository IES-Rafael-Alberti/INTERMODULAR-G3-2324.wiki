# Limpieza y aislamiento en ubuntu

## Índice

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
