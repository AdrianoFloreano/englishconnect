# EnglishConnect

Plataforma web para que estudiantes de inglés practiquen con personas de su mismo nivel. Muchos estudiantes en Lima casi no usan el inglés fuera de clase y no tienen con quién practicar. En EnglishConnect cada persona hace un test de nivel, entra al foro que le corresponde y recibe correcciones de sus mensajes al instante. Esas correcciones solo las ve quien escribió el mensaje, para que pueda equivocarse sin presión. Los puntos, rangos e insignias ayudan a mantener la constancia.

Lo hicimos en equipo (5 personas) para el curso Integrador I: Sistemas Software, en UTP, 2026. Es un proyecto académico. El plan Premium es simulado y no se realizan cobros.

## Funcionalidades

- Registro e inicio de sesión, con roles de estudiante y administrador.
- Test de nivel al registrarse, que asigna el nivel y el foro del estudiante.
- Foro de mensajes separado por nivel.
- Correcciones automáticas de cada mensaje: usa la API pública de LanguageTool y unas reglas propias. La corrección la ve solo quien escribió el mensaje.
- Modo social: se pueden ver las correcciones de otros y eso da puntos.
- Puntos, rangos (Principiante, Practicante, Constante y Experto) e insignias, por ejemplo por el primer mensaje, la primera corrección o llegar a 25 puntos.
- Plan Premium: habilita el botón de micrófono. El navegador transcribe lo que hablas (reconocimiento de voz en inglés) y se envía como mensaje de tipo audio. No se guarda el archivo de audio, solo el texto.
- Configuración de la cuenta: datos personales y cambio de contraseña.

## 📸 Capturas de pantalla

### Inicio de Sesión
![Login](capturas/login.png)

### Foro por nivel
![Foro](capturas/foro.png)

### Mi cuenta: puntos y rango
![Mi cuenta](capturas/mi-cuenta.png)

### Insignias
![Insignias](capturas/insignias.png)

### Plan Premium
![Premium](capturas/premium.png)

## Tecnologías

Java 11, Jakarta EE 10, Servlets y JSP, JDBC, MySQL 8, Maven (empaquetado WAR) y GlassFish 7. En el navegador usa JavaScript, la API de reconocimiento de voz del navegador y la API de LanguageTool.

## Cómo correrlo

Se necesita Java 11 o superior, Maven, MySQL 8 y GlassFish 7 (o NetBeans con GlassFish). Para las correcciones hace falta conexión a internet. El reconocimiento de voz funciona en navegadores que lo soportan, como Chrome y Edge.

1. Crear la base de datos con el script del proyecto:
   ```bash
   mysql -u root -p < schema.sql
   ```
2. La conexión lee el usuario y la clave de MySQL de las variables de entorno `DB_USER` (por defecto `root`) y `DB_PASSWORD`. Definirlas antes de iniciar el servidor:
   - Windows (CMD): `set DB_PASSWORD=tu_clave`
   - Windows (PowerShell): `$env:DB_PASSWORD="tu_clave"`
   - Linux o Mac: `export DB_PASSWORD=tu_clave`
   - Si se usa NetBeans, agregarlas en las variables de entorno del servidor.
3. Compilar:
   ```bash
   mvn clean package
   ```
4. Desplegar el archivo `.war` de la carpeta `target` en GlassFish y abrir http://localhost:8080/Project_InglishA-01/login.jsp

## Usuarios de prueba

| Rol | Usuario | Contraseña |
|---|---|---|
| Admin | admin | admin123 |
| Estudiante | demo | demo123 |