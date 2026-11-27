# Entrega académica: Práctica 01 (HACK-P01-2026)

Material específico de la entrega de la asignatura **Hacking Ético**. El informe principal está en el [README](../README.md).

- **Autor:** Pablo Sánchez
- **Versión del informe:** v1.1 (21/10/2026), revisión tras correcciones del profesor
- **Tratamiento de la información:** informe de uso interno para la asignatura. No contiene datos personales reales ni información sensible fuera del laboratorio.
- **Autorización:** enunciado de la Práctica 01, que pide desplegar y auditar la máquina FirstHacking dentro de un contenedor Docker propio, en un entorno aislado y controlado por el alumno.

## Nota sobre avisos del antivirus

Si Windows bloquea la descarga o detecta un archivo como amenaza, se detiene ese paso y se consulta al profesor, indicando el archivo afectado y el aviso recibido. No se desactiva la protección ni se restauran archivos bloqueados por cuenta propia. En esta práctica no se produjo ningún aviso.

## Preguntas de reflexión

**Paso 4**

- ¿Puerto abierto? 21/tcp.
- ¿Servicio? FTP.
- ¿Programa y versión? vsftpd 2.3.4.
- ¿Qué comprobar antes de afirmar la vulnerabilidad? Que esa copia concreta de vsftpd 2.3.4 sea realmente la troyanizada de 2011; el número de versión por sí solo no lo demuestra.

**Paso 5**

- Observado: puerto 21 abierto y vsftpd 2.3.4 en ejecución. Sospecha, aún sin confirmar: que esa copia tuviera el backdoor.
- Condición a comprobar: que, al conectar con un usuario terminado en `:)`, se abra una shell en el puerto 6200 sin login.

**Paso 6**

- Resultado que respalda la ejecución de comandos: el script `ftp-vsftpd-backdoor` marcó el servicio como VULNERABLE (Exploitable) y mostró la salida real de `id` y `hostname`.
- Identidad mostrada: `uid=0(root) gid=0(root) groups=0(root)`.
- Hostname devuelto: `0cf9fccc3040`, que coincide con el real del contenedor (`docker inspect`).
- Se puede afirmar que el backdoor permite ejecutar comandos como root sin contraseña. Queda sin demostrar la conexión manual al puerto 6200.

**Paso 7**

- Demostrado: ejecución de comandos como root a través del backdoor. Sin comprobar: si desde ahí se llegaría a recursos fuera del contenedor.
- Eliminar la causa: sustituir vsftpd 2.3.4 por una versión oficial actualizada, o retirar el servicio FTP.
- Verificar la corrección sin confundir un fallo de conexión con una solución: repetir el escaneo y comprobar que ya no sale vulnerable, que el puerto 6200 no responde y que el FTP (si se mantiene) funciona con login normal.

**Paso 8**

- Tras cargar la imagen empaquetada y crear un contenedor nuevo, el servicio sigue siendo vsftpd 2.3.4 (ver `evidencias/nmap/04-reproduccion.txt`). No se repitió la explotación sobre ese contenedor ni se probó el paquete en otro equipo.

## Control de cambios

| Versión | Fecha | Cambio | Autoría |
|---|---|---|---|
| v1.0 | 16/10/2026 | Creación del informe a partir de las notas de la práctica | Pablo Sánchez |
| v1.1 | 21/10/2026 | Revisión tras correcciones del profesor: informe unificado, terminología (Debian/contenedor/red), ajuste del impacto demostrado, retirada de CVSS, unificación de conclusiones de reproducción, fuente de Metasploit sustituida | Pablo Sánchez |
| v1.2 | 26/11/2026 | Reorganización para publicación: resumen inicial, material académico separado, instrucciones de reproducción sin la imagen, gravedad ajustada a Crítica | Pablo Sánchez |
