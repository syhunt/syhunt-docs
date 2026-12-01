# Métodos de Escaneo

> **Se aplica a:** Syhunt Hybrid 7.0.11

Un *hunt method* (método de escaneo) determina qué busca Syhunt y con qué intensidad realiza las pruebas. **Application Scan** es el método predeterminado; elija otro método cuando necesite un escaneo más acotado o más profundo.

<a id="begin"></a>
<a id="huntmethods_begin"></a>
<a id="diffstart"></a>

## Comparación

| Método de escaneo | Nombre en la CLI | Tipo | Fuerza bruta | Inyección | DoS | Lento |
|---|---|---|---|---|---|---|
| **Application Scan** (predeterminado) | `appscan` | ▣ | S | S | S | N |
| **Application Scan** (centrado en el servidor) | `appscanss` | ▣ | S | S | S | N |
| **Structure Brute Force** | `structbf` | ■ | S (profunda) | N | N | S (mucho) |
| **Old & Backup Files** | `fileold` | ■ | S | N | N | S |
| **Fault Injection** | `faultinj` | ▣ | N | S | S | N |
| **OWASP Top 10** | `top10` | ▣ | N | P (Top 10) | S | N |
| **OWASP Mobile Top 10** | `top10mob` | □ | N | P (Mobile Top 10) | N | N |
| **CWE Top 25** | `top25cwe` | ▣ | N | P (Top 25) | S | N |
| **OWASP PHP Top 5** | `top5php` | ▣ | N | P (Top 5) | N | N |
| **Cross-Site Scripting** | `xss` | ▣ | N | P (XSS) | N | N |
| **SQL Injection** | `sqlinj` | ▣ | N | P (SQL) | N | N |
| **File Inclusion** | `fileinc` | ▣ | N | P (FI) | N | N |
| **Unvalidated Redirects** | `unvredir` | ▣ | N | P (UR) | N | N |
| **Malware Content** | `malscan` | ▣ | P (malware) | P (malware) | N | N |
| **Passive** | `passive` | ▣ | N | N | N | N |
| **Spider Only** | `spider` | ■ | N | N | N | N |
| **Complete Scan** | `complete` | ▣ | S | S | S | S (mucho) |
| **Complete Scan, No DoS** | `compnodos` | ▣ | S | S | N | S (mucho) |
| **Complete Scan, Paranoid** | `comppnoid` | ▣ | S (profunda) | S | S | S (mucho) |

**S** = sí, **N** = no, **P** = parcial (limitado a la categoría indicada).

<a id="type"></a>

**Tipo de prueba**

- ▣ Híbrida (caja gris): dinámica y de código
- ■ Solo dinámica (caja negra)
- □ Solo de código (caja blanca)

<a id="timecon"></a>

**Lento:** *S* significa que el método ejecuta verificaciones y mutaciones de ataque adicionales, y que el número de verificaciones aumenta con el número de directorios encontrados durante el rastreo.

<a id="diffend"></a>
<a id="descstart"></a>

## Descripción de los métodos

<a id="hmas"></a>

### Application Scan

Encuentra fallas en aplicaciones web propias, en el software del servidor web y en componentes de terceros. Rastrea el sitio y ataca tanto la estructura del sitio como las aplicaciones, incluidas pruebas de inyección de fallos como XSS, inyección SQL e inclusión de archivos.

<a id="hmsbf"></a>

### Structure Brute Force

Busca:

- Scripts vulnerables comunes
- Archivos comunes
- Archivos personalizados (definidos por el usuario)
- Divulgación de bases de datos
- Puertas traseras web

El número de verificaciones aumenta con el número de directorios encontrados durante el rastreo.

<a id="hmfileold"></a>

### Old & Backup Files

Prueba extensiones de copias de seguridad y de archivos antiguos contra cada elemento de la estructura del sitio mapeada.

<a id="hmtop10"></a>

### OWASP Top 10

Busca específicamente los riesgos del OWASP Top 10 (2017):

1. A1: Injection
2. A2: Broken Authentication
3. A3: Sensitive Data Exposure
4. A4: XML External Entities (XXE)
5. A5: Broken Access Control
6. A6: Security Misconfiguration
7. A7: Cross-Site Scripting (XSS)
8. A8: Insecure Deserialization
9. A9: Using Components with Known Vulnerabilities
10. A10: Insufficient Logging & Monitoring

<a id="hmtop25"></a>

### CWE Top 25

Busca específicamente los [2019 CWE Top 25 Most Dangerous Software Errors](https://cwe.mitre.org/top25/archive/2019/2019_cwe_top25.html).

<a id="hmphptop5"></a>

### OWASP PHP Top 5

Busca específicamente las 5 principales vulnerabilidades de PHP según OWASP:

1. Ejecución remota de comandos
2. Cross-site scripting (XSS), incluido el XSS basado en DOM
3. Inyección SQL
4. Configuración incorrecta de PHP
5. Ataques al sistema de archivos, incluida la inclusión de archivos

<a id="hmfi"></a>

### Fault Injection

Busca únicamente vulnerabilidades de inyección de fallos. Se desactivan todas las verificaciones que no implican inyección, y Syhunt se centra en la inyección SQL, el XSS, la inclusión de archivos y fallas similares.

<a id="hmxss"></a>

### Cross-Site Scripting (XSS)

Busca específicamente vulnerabilidades XSS, incluido el XSS basado en DOM.

<a id="hmsqli"></a>

### SQL Injection

Busca específicamente vulnerabilidades de inyección SQL y NoSQL.

<a id="hmfileinc"></a>

### File Inclusion

Busca específicamente vulnerabilidades de inclusión de archivos y de recorrido de directorios.

<a id="hmunvredir"></a>

### Unvalidated Redirects

Busca específicamente vulnerabilidades de redirecciones no validadas.

<a id="hmmalware"></a>

### Malware Content

Busca específicamente contenido malicioso, como:

- Puertas traseras web
- Contenido malicioso
- Parámetros de depuración ocultos

<a id="hmpassive"></a>

### Passive

Mapea la estructura del sitio y reporta problemas sin lanzar ningún ataque, por ejemplo:

- Vulnerabilidades en JavaScript del lado del cliente
- Debilidades en formularios
- Divulgación de tecnologías web
- Encabezados HTTP inseguros
- Software de servidor obsoleto y vulnerable
- Scripts referenciados obsoletos y vulnerables
- Comentarios HTML sospechosos
- Divulgación de código fuente
- Contenido malicioso servido

<a id="hmspider"></a>

### Spider Only

Mapea la estructura del sitio sin probar ni reportar ninguna vulnerabilidad o debilidad.

<a id="hmcmp"></a>

### Complete Scan

Prueba todo tipo de vulnerabilidades de aplicaciones web utilizando todas las mutaciones y técnicas de pruebas de penetración disponibles, incluidos los ataques de manipulación de encabezados. Puede tardar mucho en servidores con muchas carpetas y puntos de entrada.

<a id="hmcnd"></a>

### Complete Scan, No DoS

Igual que Complete Scan, pero con las pruebas de denegación de servicio desactivadas.

<a id="hmcpn"></a>

### Complete Scan, Paranoid

Igual que Complete Scan, más una fuerza bruta profunda de la estructura. Puede tardar muchísimo, especialmente en sitios grandes. También ejecuta una fuerza bruta de triple verificación para servidores que distinguen mayúsculas de minúsculas, probando todas las variantes de cada nombre de archivo (todo en mayúsculas, todo en minúsculas, con inicial mayúscula, etc.).

<a id="descend"></a>
<a id="end"></a>
