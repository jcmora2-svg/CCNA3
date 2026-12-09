# INFORME 09 DE DICIEMBRE\
**Autor:** Juan Carlos Mora\
**Carrera:** Redes y Telecomunicaciones

-------------

# Tipos de ataques a la red

![alt text](image.png)

## 1. Clasificación de los ataques a la red

Los ataques cibernéticos y de red buscan aprovechar fallos en los sistemas digitales para robar información, obtener dinero o interrumpir servicios importantes. De acuerdo con su finalidad y forma de actuar, se agrupan en cinco categorías:

- **Reconocimiento:** etapa previa donde se reúne información sobre los equipos conectados, sus direcciones IP, puertos abiertos y servicios activos antes de intentar entrar.
- **Acceso:** técnicas que buscan conseguir credenciales o ubicarse dentro de la comunicación para controlar el tráfico o entrar sin permiso.
- **Denegación de servicio (DoS y DDoS):** envío masivo de tráfico o peticiones para saturar un servidor o enlace hasta dejarlo sin funcionar.
- **Malware:** programas dañinos creados para espiar, bloquear archivos o tomar el control de un equipo.
- **Ingeniería social:** métodos basados en el engaño hacia las personas para que entreguen sus claves o abran archivos peligrosos.

---

## 2. Desarrollo de cada tipo de ataque

### 2.1. Reconocimiento

- **Qué busca el atacante:** conocer qué dispositivos están encendidos en la red, cuáles son sus direcciones IP, qué puertos tienen abiertos y qué versión de sistema operativo o programas utilizan.
- **Cómo funciona:** el atacante envía paquetes de prueba (como peticiones *ping* o paquetes *TCP SYN*) a un rango de direcciones y puertos, y observa qué responde cada equipo para armar un mapa de la red.
- **Ejemplo real:** los escaneos automatizados que recorren direcciones IP públicas en busca de servidores con el puerto de escritorio remoto (*RDP*, puerto *3389*) abierto para intentar atacarlos después.
- **Cómo se detecta:** revisando los registros (*logs*) del *firewall* y mediante sistemas *IDS/IPS*, que alertan cuando una misma dirección IP intenta conectarse a muchos puertos distintos en pocos segundos.
- **Cómo se previene:** cerrando los puertos que no se utilizan, configurando reglas estrictas en el *firewall*, ocultando la versión de los servicios y evitando exponer equipos directamente a internet sin una *VPN*.

---

### 2.2. Ataques de acceso

- **Contraseñas (fuerza bruta y diccionario):** en la fuerza bruta se prueban todas las combinaciones posibles de letras, números y símbolos hasta acertar la clave; en el ataque de diccionario se utilizan listas con palabras comunes y contraseñas filtradas anteriormente.
- **Hombre en el medio (*Man-in-the-Middle* / *MITM*):** el atacante se coloca en medio de la comunicación entre dos equipos sin que los usuarios lo noten, pudiendo leer o cambiar los mensajes que se envían. Es habitual en redes Wi-Fi abiertas sin cifrado.
- **Suplantación ARP (*ARP Spoofing*):** dentro de una red local, el atacante envía mensajes *ARP* falsos para hacer creer a los equipos que su dirección *MAC* corresponde a la puerta de enlace (*router*), logrando que todo el tráfico pase por su computadora.
- **Suplantación DHCP (*DHCP Spoofing*):** se conecta un servidor *DHCP* falso que responde más rápido que el servidor real y entrega a los clientes una puerta de enlace o servidor *DNS* controlado por el atacante.
- **Ejemplo real:** la captura de usuarios y contraseñas en cafeterías o lugares con Wi-Fi público mediante técnicas *MITM* y *ARP spoofing* sobre páginas que no usan cifrado.
- **Cómo se detecta:** observando cambios extraños en las tablas *ARP* (dos IP distintas con la misma *MAC*), detectando servidores *DHCP* no autorizados en la red o revisando alertas de certificados de seguridad inválidos en el navegador.
- **Cómo se previene:** utilizando contraseñas largas y autenticación en dos pasos (*MFA*), navegando siempre con cifrado (*HTTPS*, *SSH*, *WPA3*) y activando protecciones en los *switches* como *Port Security*, *DHCP Snooping* y *Dynamic ARP Inspection* (*DAI*).

---

### 2.3. Denegación de servicio (DoS y DDoS)

- **Qué buscan:** consumir todo el ancho de banda, la memoria o la capacidad de procesamiento de un servidor o *router* para que los usuarios reales no puedan acceder al servicio.
- **Qué es una *botnet*:** es un conjunto grande de computadoras, cámaras o *routers* infectados que son controlados a distancia por un atacante. Cuando todos esos equipos atacan al mismo tiempo a un solo objetivo, se produce un ataque *DDoS* (denegación de servicio distribuida).
- **Cómo funciona:** en un ataque *DoS* un solo equipo envía peticiones sin parar; en un *DDoS*, miles de equipos de una *botnet* envían tráfico simultáneamente desde distintas partes del mundo, saturando el enlace de entrada.
- **Ejemplo real:** el ataque de la *botnet* *Mirai* en 2016, que infectó miles de cámaras IP y *routers* domésticos con contraseñas de fábrica y los usó para tumbar servidores *DNS*, dejando sin acceso a varias plataformas web conocidas.
- **Cómo se detecta:** cuando el tráfico de entrada sube de golpe sin motivo aparente, aumenta mucho la latencia, se pierden paquetes y el procesador de los equipos de red llega al 100 %.
- **Cómo se previene:** contratando servicios de filtrado *DDoS*, limitando la cantidad de peticiones por segundo (*rate limiting*), usando balanceadores de carga y cambiando las claves por defecto de los dispositivos conectados a la red.

---

### 2.4. Malware

- **Cómo funciona:** es *software* malicioso que entra al equipo mediante descargas falsas, correos engañosos, memorias *USB* o fallos sin actualizar del sistema, ejecutando acciones sin permiso del dueño.
- **En qué se diferencian:**
  - **Virus:** se pega a un archivo o programa normal y necesita que el usuario abra ese archivo para activarse y contagiar otros documentos.
  - **Gusano:** viaja solo a través de la red aprovechando fallos en los sistemas; no necesita un archivo anfitrión ni que el usuario haga clic en nada.
  - **Troyano:** se disfraza como un programa útil o inofensivo para que el usuario lo instale voluntariamente, pero por dentro abre un acceso oculto para el atacante.
  - **Ransomware:** cifra los documentos y bases de datos del equipo para bloquearlos y pide un pago de rescate a cambio de devolver el acceso.
- **Ejemplo real:** el *ransomware* *WannaCry* en mayo de 2017, que afectó hospitales, empresas y entidades públicas en más de 150 países al cifrar sus archivos y pedir pagos en *Bitcoin*.
- **Cómo se detecta:** mediante programas antivirus o *EDR* que detectan comportamientos raros (como el cifrado rápido de cientos de archivos), consumo alto de disco y conexiones salientes hacia direcciones desconocidas.
- **Cómo se previene:** actualizando el sistema operativo y los programas con sus últimos parches, manteniendo copias de seguridad (*backups*) desconectadas de la red principal, aplicando el principio de menor privilegio y evitando descargar *software* de sitios no oficiales.

---

### 2.5. Ingeniería social

- **Cómo funciona:** en lugar de atacar directamente los equipos, el delincuente engaña a la persona aprovechando el miedo, la urgencia o la confianza. El *phishing* usa correos o mensajes falsos que imitan bancos o empresas conocidas para robar claves o datos bancarios. Otras variantes son el *smishing* (mensajes *SMS*), *vishing* (llamadas telefónicas falsas), *pretexting* (inventar una historia, como hacerse pasar por soporte técnico) y *baiting* (dejar memorias *USB* infectadas para que alguien las conecte por curiosidad). También se apoya en el *pharming* o *DNS spoofing* para llevar a la víctima a páginas clonadas.
- **Ejemplo real:** los correos falsos que simulan ser notificaciones de bancos o empresas de envíos pidiendo actualizar datos de forma urgente en un enlace clonado para robar el usuario y la contraseña.
- **Cómo se detecta:** revisando con cuidado la dirección real del remitente, desconfiando de mensajes con errores ortográficos o amenazas de bloqueo inmediato y verificando que la dirección web (*URL*) sea la oficial.
- **Cómo se previene:** capacitando a los usuarios para que reconozcan correos sospechosos, usando filtros *antispam*, activando la autenticación multifactor (*MFA*) y confirmando por teléfono cualquier solicitud urgente antes de entregar información.

---

## 3. Preguntas

- **¿Qué diferencia hay entre un virus, un gusano y un troyano?**\
  El virus necesita ir dentro de otro archivo y requiere que alguien lo ejecute para propagarse; el gusano se multiplica y viaja solo por la red sin ayuda del usuario; y el troyano engaña al usuario haciéndose pasar por un programa legítimo para abrir una puerta trasera en el equipo.

- **¿Por qué un escaneo de puertos es el primer paso de muchos ataques?**\
  Porque le permite al atacante saber qué equipos están activos y qué servicios tienen abiertos hacia la red. Con esa información puede elegir exactamente qué fallo aprovechar en lugar de intentar atacar a ciegas.

- **¿Qué ataque se defiende con *Port Security* y cuál con *DHCP Snooping*?**\
  Con *Port Security* se previenen ataques en Capa 2 relacionados con direcciones *MAC* falsas o inundación de la tabla *MAC* en los puertos del *switch* (como *ARP spoofing* o la conexión de equipos no autorizados). Con *DHCP Snooping* se defiende la red contra *DHCP spoofing* (servidores *DHCP* falsos), bloqueando respuestas *DHCP* desde puertos no confiables.

---

## 4. Idea para la exposición

### Cuadro comparativo

| Ataque | Cómo funciona | Defensa |
| :--- | :--- | :--- |
| Escaneo de puertos | Envía paquetes de prueba a distintos IP y puertos para ver qué servicios están activos. | *Firewall*, cerrar puertos sin uso y monitoreo con *IDS/IPS*. |
| Fuerza bruta / Diccionario | Prueba miles de combinaciones o listas de claves hasta acertar la contraseña. | Contraseñas largas, autenticación en dos pasos (*MFA*) y bloqueo por intentos fallidos. |
| *MITM* / *ARP* y *DHCP Spoofing* | Intercepta el tráfico o envía respuestas falsas de *ARP* y *DHCP* en la red local. | Cifrado (*HTTPS*, *WPA3*), *Port Security*, *DHCP Snooping* y *DAI*. |
| *DoS* / *DDoS* (*Botnet*) | Satura el ancho de banda y los recursos usando uno o miles de equipos infectados. | Mitigación *DDoS*, *rate limiting*, balanceo y seguridad en dispositivos conectados. |
| *Malware* | Daña, espía, se propaga solo o cifra archivos según su tipo. | Parches al día, antivirus/*EDR* y respaldos desconectados. |
| Ingeniería social (*Phishing*) | Engaña a las personas con mensajes o escenarios falsos para robar datos o entrar. | Capacitación constante, revisar remitentes y usar *MFA*. |

### Caso: El gusano Stuxnet (2010)

![alt text](image-1.png)

En enero de 2010, en la planta nuclear de Natanz en Irán, los inspectores notaron que las centrifugadoras que enriquecían uranio estaban fallando de forma muy extraña. Tiempo después se descubrió que no era una falla mecánica común, sino un ataque provocado por *Stuxnet*, un gusano informático que logró destruir físicamente unas 1.000 máquinas. Fue el primer caso conocido donde un virus salió de las computadoras para dañar maquinaria real.

### Cómo funcionó el ataque:

- **Entrada por *USB*:** como la red de esa planta estaba desconectada de internet por seguridad, el gusano entró cuando alguien conectó una memoria *USB* infectada en una computadora interna.
- **Búsqueda de controladores:** una vez adentro, se movió por los equipos con *Windows* aprovechando cuatro fallos sin parchear y certificados digitales robados para no levantar sospechas, buscando específicamente los controladores industriales (*PLC*) que manejaban la velocidad de las centrifugadoras.
- **Daño oculto:** modificó la velocidad de las máquinas (primero haciéndolas girar muy rápido por 15 minutos y luego frenándolas por 50 minutos) hasta desgastarlas y romperlas. Mientras tanto, mostraba lecturas falsas de funcionamiento normal en las pantallas y bloqueaba los botones de apagado de emergencia para que los operadores no pudieran detener el daño a tiempo.

- **Qué medidas de defensa tomar en cuenta:**\
  Este caso demuestra que tener una red aislada de internet no sirve de mucho si no se controla lo que entra por puertos físicos como las memorias *USB*. También deja claro que en entornos industriales hay que separar las redes de control (*SCADA/PLC*) de las computadoras comunes y revisar siempre que los controladores no hayan sido alterados.