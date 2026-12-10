# Modos de motor

## Descripción general

Syhunt 7.3 marca un hito importante en la evolución del producto. Es la primera versión que introduce motores de análisis basados en IA ejecutados localmente junto al motor determinista clásico, ofreciendo nuevos modos de análisis: Symbiotic AI, Deep AI Audit, Pure AI y Augmented. En conjunto, estas innovaciones definen la próxima generación de Syhunt Hybrid: Syhunt Hybrid NX.

Cada modo de motor activa una combinación específica de motores de análisis, con distintos niveles de profundidad de análisis, requisitos computacionales y detección de vulnerabilidades asistida por IA.

Todo análisis basado en IA se realiza localmente, en el propio dispositivo, sin requerir servicios externos de IA ni transmitir el código fuente de la aplicación a proveedores de IA externos.

Aunque el modo clásico Deterministic sigue disponible para los usuarios actuales, los nuevos modos basados en IA son exclusivos de Syhunt Hybrid NX y requieren una migración de licencia de pago para los titulares de licencias existentes. Esto refleja la extraordinaria cantidad de investigación, ingeniería, entrenamiento y optimización de modelos, recursos computacionales y tiempo de desarrollo invertidos en crear estas capacidades, así como la inversión continua necesaria para perfeccionarlas y ampliarlas en futuras versiones. Consulte [Licencias y disponibilidad](#licencias-y-disponibilidad) para más detalles.

### IA responsable y disponibilidad de Community

Anteriormente, Syhunt ofrecía Syhunt Community, una edición con funciones limitadas de su software de pruebas de seguridad de aplicaciones. Actualmente, Syhunt evalúa la posibilidad de introducir una nueva edición Community basada en su tecnología NX de próxima generación.

Sin embargo, una consideración fundamental en este proceso es el desarrollo y la distribución responsables de tecnologías de seguridad basadas en IA. La capacidad de Syhunt Hybrid NX de descubrir vulnerabilidades en el código fuente de aplicaciones a gran escala mediante inteligencia artificial plantea importantes preocupaciones sobre su posible uso indebido, especialmente porque nuestros modelos de IA han sido entrenados específicamente y altamente optimizados para descubrir vulnerabilidades, y están diseñados para ejecutarse íntegramente en el dispositivo utilizando GPU de consumo fácilmente accesibles.

Por este motivo, el acceso a Syhunt Hybrid NX está actualmente restringido a empresas y organismos gubernamentales, sujeto a una revisión previa de antecedentes y a un proceso de aprobación de la organización.

Syhunt mantiene su compromiso de apoyar a la comunidad de ciberseguridad en general, garantizando que sus capacidades avanzadas de descubrimiento de vulnerabilidades mediante IA se pongan a disposición de forma responsable. La posible introducción de una edición Community basada en NX dependerá del resultado de esta evaluación en curso.

## Comparación de modos de motor

La siguiente tabla muestra los motores de análisis activados por cada modo durante las pruebas estáticas de seguridad de aplicaciones (SAST).

| Motor de análisis | Symbiotic AI | Deep AI Audit | Pure AI | Augmented | Deterministic |
|---|---|---|---|---|---|
| Motor determinista (basado en reglas) | Sí | Sí | — | Sí | Sí |
| Motor Symbiotic AI | Completo | Completo | Completo | Solo puntuación de confianza | — |
| Motor Deep AI Audit (Sastria) | — | Sí | Sí | — | — |
| Motor Deep AI Audit (SastriaTwin) | — | Sí | Sí | — | — |
| Motor Secrets AI | Completo | Completo | Completo | Solo reducción de falsos positivos | — |
| Motor Jet AI (previsto) | Previsto | Previsto | Previsto | Previsto | — |
| **Motores activos** | **3** | **5** | **4** | **3** | **1** |
| **Número previsto de motores (incluido JET-AI)** | **4** | **6** | **5** | **4** | **1** |
| **GPU requerida** | **No** | **Sí** | **Sí** | **No** | **No** |
| **Identificador CLI** | `symb` | `deep` | `pure` | `aug` | `det` |

FP Reduction significa reducción de falsos positivos. JET-AI está en desarrollo y se espera su integración completa a principios de 2027. JET-AI aún no está integrado en Syhunt; su inclusión en la tabla refleja la composición prevista de los motores. Un guion indica que el motor no se activa en el modo seleccionado.

## Compatibilidad de los escáneres

La disponibilidad de los modos de motor depende del tipo de análisis de seguridad realizado. El análisis estático (SAST) y el análisis móvil (MAST) admiten los cinco modos, el análisis dinámico (DAST) admite tres y el análisis de API (AAST) admite dos.

| Modo de motor | Análisis estático (SAST) | Análisis móvil (MAST) | Análisis dinámico (DAST) | Análisis de API (AAST) | GPU requerida |
|---|---|---|---|---|---|
| Symbiotic AI | Sí | Sí | Sí | No | No |
| Deep AI Audit | Sí | Sí | No | No | Sí |
| Pure AI | Sí | Sí | No | No | Sí |
| Augmented | Sí | Sí | Sí | Sí | No |
| Deterministic | Sí | Sí | Sí | Sí | No |

Deep AI Audit y Pure AI son actualmente exclusivos de los análisis estático y móvil. Todos los modos disponibles para el análisis dinámico y de API pueden funcionar sin necesidad de una GPU.

## Motores de análisis y cobertura

Syhunt Hybrid NX integra múltiples tecnologías de análisis, cada una con su propia cobertura de vulnerabilidades, compatibilidad con lenguajes de programación y frameworks, y requisitos computacionales. Las cifras de cobertura siguientes corresponden al análisis de código fuente.

### Motor determinista

El motor de análisis clásico de Syhunt, basado en reglas, desarrollado y perfeccionado continuamente a lo largo de sucesivas generaciones del producto.

- 49 categorías de vulnerabilidades.
- Compatibilidad limitada con la detección de secretos.
- 18 lenguajes de programación.
- 29 frameworks.
- No requiere GPU.

El motor determinista proporciona la base del análisis de seguridad tradicional y sigue disponible de forma independiente de los nuevos motores basados en IA.

### Motor Symbiotic AI

El motor Symbiotic AI de Syhunt integra el análisis determinista y la inteligencia artificial en un sistema de análisis unificado.

La versión inicial se centra en cinco categorías principales de vulnerabilidades:

- Cross-Site Scripting (XSS), incluido XSS basado en DOM.
- Inyección SQL.
- Inyección de comandos.
- Inclusión remota de archivos (RFI) e inclusión local de archivos (LFI).
- Exposición de secretos.

Inicialmente, el motor se centra en PHP, JavaScript, Python y Java, y también proporciona capacidades de análisis independientes del lenguaje. Se prevé la compatibilidad especializada con 20 lenguajes de programación, junto con una ampliación de la cobertura de vulnerabilidades.

El motor abarca más de 60 frameworks y puede funcionar en CPU convencionales sin necesidad de GPU. La aceleración por GPU puede mejorar aún más su rendimiento.

#### Análisis independiente del lenguaje

Además de su compatibilidad especializada con lenguajes de programación, el motor Symbiotic AI ofrece capacidades de análisis independientes del lenguaje, lo que permite identificar posibles vulnerabilidades de seguridad en código fuente escrito en otros lenguajes de programación.

De forma predeterminada, el análisis independiente del lenguaje funciona de manera más restringida en todos los métodos de análisis (hunt methods), para minimizar los falsos positivos y mantener la calidad y fiabilidad de los resultados.

El método de análisis **Complete Paranoid** es una excepción, ya que habilita el modo experimental completo de análisis independiente del lenguaje del motor Symbiotic AI. Esto permite un análisis de seguridad más amplio del código fuente, independientemente del lenguaje de programación utilizado.

Cuando se combina con un modo de motor que activa todas las capacidades de Symbiotic AI, el método Complete Paranoid puede utilizarse para analizar aplicaciones escritas en lenguajes de programación que Syhunt aún no admite oficialmente.

Dado que esta capacidad es experimental, la precisión de la detección de vulnerabilidades puede variar y el análisis puede producir un mayor número de falsos positivos, especialmente al analizar código fuente escrito en lenguajes de programación no compatibles.

### Motores Sastria AI

Los motores Sastria AI, incluidos Sastria y SastriaTwin, utilizan modelos avanzados de razonamiento mediante IA, ejecutados localmente y especializados en el análisis de seguridad de aplicaciones. Estos motores proporcionan las capacidades de análisis profundo disponibles en los modos Deep AI Audit y Pure AI.

Su cobertura incluye:

- OWASP Top 10.
- OWASP API Security Top 10.
- OWASP Mobile Top 10.
- 42 categorías de vulnerabilidades, incluidos secretos.
- Especialización en 20 lenguajes de programación, además de capacidades de análisis independientes del lenguaje.
- Más de 50 frameworks.

Se requiere hardware de GPU compatible para activar estos motores.

#### Arquitectura de análisis paralelo

Los motores Sastria AI funcionan en paralelo con el otro flujo de análisis, sin esperar a que finalice.

En el modo Deep AI Audit, los motores Sastria AI se ejecutan simultáneamente con el flujo combinado de análisis de los motores Deterministic, Symbiotic AI y Secrets AI. El motor determinista y Symbiotic AI no constituyen flujos paralelos separados. El motor Secrets AI funciona conjuntamente con Symbiotic AI.

En el modo Pure AI, los motores Sastria AI se ejecutan simultáneamente con el flujo combinado de análisis de Symbiotic AI y Secrets AI, sin activar el motor determinista independiente.

Esta arquitectura permite que el razonamiento independiente mediante IA se realice junto con las demás tecnologías de análisis, sin introducir una dependencia secuencial entre ambos flujos.

**Deep AI Audit — arquitectura simplificada:**

```mermaid
flowchart TD
    A[Código fuente] --> B[Flujo Deterministic, Symbiotic AI y Secrets AI]
    A --> C[Motores Sastria AI]
    B --> D[Resultados del análisis de seguridad]
    C --> D
```

**Pure AI — arquitectura simplificada:**

```mermaid
flowchart TD
    A[Código fuente] --> B[Flujo Symbiotic AI y Secrets AI]
    A --> C[Motores Sastria AI]
    B --> D[Resultados del análisis de seguridad]
    C --> D
```

Los diagramas muestran Secrets AI como parte del flujo Symbiotic AI y no especifican el orden interno de ejecución del flujo combinado. JET-AI no se muestra porque aún no ha sido integrado.

#### Análisis independiente del lenguaje

A diferencia del motor Symbiotic AI, los motores Sastria AI funcionan con todas sus capacidades de análisis en todos los métodos de análisis, incluidas las capacidades independientes del lenguaje.

Aunque estos motores están especializados en 20 lenguajes de programación, su análisis no se limita a dichos lenguajes. También pueden analizar código fuente escrito en lenguajes que Syhunt aún no admite oficialmente.

No es necesario seleccionar el método Complete Paranoid para habilitar el análisis completo independiente del lenguaje al utilizar los motores Sastria AI. Todas sus capacidades están disponibles siempre que se seleccione el modo Deep AI Audit o Pure AI, independientemente del método de análisis.

### Motor Jet AI (JET-AI)

JET-AI es un modelo de IA ligero diseñado para mejorar el análisis de seguridad de Syhunt mediante la toma rápida de decisiones asistida por IA.

JET-AI sigue en desarrollo activo y aún no se ha integrado en Syhunt. Se espera su integración completa a principios de 2027. El modelo ya está incluido en la distribución de modelos en ISO, por lo que los usuarios que hayan instalado el paquete correspondiente no tendrán que descargar el modelo JET-AI por separado cuando la integración esté disponible.

### Comparación de la cobertura de los motores de análisis

| Capacidad | Deterministic | Symbiotic AI | Sastria AI |
|---|---|---|---|
| Tecnología de análisis | Basada en reglas | Análisis determinista e IA integrados | Razonamiento avanzado mediante IA |
| Categorías de vulnerabilidades | 49 | 5 inicialmente | 42 |
| Detección de secretos | Limitado | Compatible | Compatible |
| Lenguajes de programación | 18 | 4 inicialmente, 20 previstos | 20 con compatibilidad especializada |
| Análisis de IA independiente del lenguaje | — | Sí | Sí |
| Frameworks | 29 | 60+ | 50+ |
| GPU requerida | No | No | Sí |
| Aceleración por GPU | — | Compatible | Requerida |
| Servicios externos de IA requeridos | No | No | No |

La cobertura de los motores individuales es complementaria y puede solaparse. Las cantidades de categorías de vulnerabilidades, lenguajes de programación y frameworks no deben sumarse para calcular la cobertura total de un modo de motor.

### Comparación del análisis independiente del lenguaje

| Capacidad | Motor Symbiotic AI | Motores Sastria AI |
|---|---|---|
| Métodos de análisis distintos de Complete Paranoid | Restringido para minimizar falsos positivos | Completo |
| Método de análisis Complete Paranoid | Modo completo experimental | Completo |
| Análisis de lenguajes de programación no compatibles | Se recomienda el modo completo | Compatible con todos los métodos de análisis |
| GPU requerida | No | Sí |

Los modos de motor determinan qué motores de análisis se activan, mientras que los métodos de análisis determinan el alcance y la agresividad de la evaluación de seguridad. El comportamiento de Symbiotic AI descrito anteriormente se aplica a los modos que activan todas sus capacidades de análisis, y no solo la puntuación de confianza.

## Modos de motor disponibles

### Symbiotic AI

Combina el análisis determinista tradicional con la tecnología Symbiotic AI de Syhunt, en la que el análisis determinista y la inteligencia artificial funcionan conjuntamente como un sistema integrado.

Este modo está diseñado para equilibrar la profundidad de análisis, el rendimiento y los requisitos de hardware. Durante el análisis estático, activa todas las capacidades de Symbiotic AI y Secrets AI junto con el motor determinista.

**Motores activos en SAST (3):**

- Motor determinista (basado en reglas)
- Motor Symbiotic AI (Completo)
- Motor Secrets AI (Completo)

**Incorporación prevista:** Motor Jet AI (aún no integrado).

**Disponibilidad:** SAST, DAST y MAST.  
**GPU requerida:** No.  
**Identificador CLI:** `symb`

### Deep AI Audit

El modo de motor más completo de Syhunt Hybrid NX. Combina los cinco motores de análisis disponibles actualmente, incluidos el análisis determinista tradicional, Symbiotic AI y los modelos avanzados de razonamiento mediante IA Sastria y SastriaTwin, para realizar análisis de seguridad más profundos.

Los motores Sastria AI funcionan en paralelo con el flujo combinado de análisis de los motores determinista, Symbiotic AI y Secrets AI. Este modo está diseñado para evaluaciones de seguridad exhaustivas que se benefician de tecnologías complementarias de análisis determinista y basado en IA.

**Motores activos (5):**

- Motor determinista (basado en reglas)
- Motor Symbiotic AI (Completo)
- Motor Deep AI Audit (Sastria)
- Motor Deep AI Audit (SastriaTwin)
- Motor Secrets AI (Completo)

**Incorporación prevista:** Motor Jet AI (aún no integrado).

**Disponibilidad:** SAST y MAST.  
**GPU requerida:** Sí.  
**Identificador CLI:** `deep`

### Pure AI

Realiza análisis de seguridad nativo de IA sin activar el motor determinista clásico independiente de Syhunt.

Este modo activa los cuatro motores de análisis basados en IA disponibles actualmente, incluidas todas las capacidades de Symbiotic AI y Secrets AI, así como las capacidades avanzadas de razonamiento mediante IA de Sastria y SastriaTwin. Los motores Sastria AI funcionan en paralelo con el flujo combinado de análisis Symbiotic AI y Secrets AI.

Aunque el motor determinista independiente no se activa, Symbiotic AI conserva sus capacidades de análisis determinista y mediante IA inherentemente integradas.

**Motores activos (4):**

- Motor Symbiotic AI (Completo)
- Motor Deep AI Audit (Sastria)
- Motor Deep AI Audit (SastriaTwin)
- Motor Secrets AI (Completo)

**Incorporación prevista:** Motor Jet AI (aún no integrado).

**Disponibilidad:** SAST y MAST.  
**GPU requerida:** Sí.  
**Identificador CLI:** `pure`

### Augmented

Mejora el análisis determinista tradicional mediante la evaluación de vulnerabilidades asistida por IA, la puntuación de confianza y la reducción de falsos positivos. También está prevista la incorporación de la tecnología JET-AI de Syhunt, actualmente en desarrollo, destinada a proporcionar capacidades más amplias de toma de decisiones asistida por IA, más allá de la reducción de falsos positivos.

A diferencia del modo Symbiotic AI, durante el análisis estático, el modo Augmented utiliza Symbiotic AI exclusivamente para la puntuación de confianza y Secrets AI exclusivamente para la reducción de falsos positivos, en lugar de activar todas sus capacidades de análisis.

Este modo está diseñado para usuarios que desean conservar la detección tradicional de vulnerabilidades basada en reglas, beneficiándose del análisis asistido por IA y de una mayor calidad de los resultados, sin necesidad de hardware de GPU.

**Motores activos en SAST (3):**

- Motor determinista (basado en reglas)
- Motor Symbiotic AI (Solo puntuación de confianza)
- Motor Secrets AI (Solo reducción de falsos positivos)

**Incorporación prevista:** Motor Jet AI (aún no integrado).

**Disponibilidad:** SAST, DAST, MAST y AAST.  
**GPU requerida:** No.  
**Identificador CLI:** `aug`

### Deterministic

Utiliza exclusivamente el motor de análisis determinista clásico de Syhunt, sin activar ningún motor basado en IA.

Este modo proporciona detección tradicional de vulnerabilidades basada en reglas y conserva el enfoque clásico de análisis sin IA disponible en versiones anteriores de Syhunt.

**Motor activo (1):**

- Motor determinista (basado en reglas)

**Disponibilidad:** SAST, DAST, MAST y AAST.  
**GPU requerida:** No.  
**Identificador CLI:** `det`

## Informes y remediación de vulnerabilidades con IA

### Puntuación de confianza de IA (AI Confidence Score)

El motor Symbiotic AI introduce una puntuación de confianza de IA para las vulnerabilidades notificadas, expresada como un porcentaje del 0% al 100%. Esta puntuación indica el nivel de confianza del motor de IA en una vulnerabilidad notificada y ayuda a los usuarios a priorizar los hallazgos para su revisión y validación.

La puntuación de confianza es distinta de la gravedad de la vulnerabilidad y no debe interpretarse como garantía de que un hallazgo sea un verdadero positivo.

La puntuación de confianza también está disponible en el modo Augmented, en el que Symbiotic AI funciona exclusivamente en modo de puntuación de confianza durante el análisis estático.

### SurgicalPatch

SurgicalPatch es una función de remediación basada en IA que genera ejemplos de parches específicos de código fuente para las vulnerabilidades notificadas. En la interfaz web, la pestaña SurgicalPatch de los detalles de la vulnerabilidad muestra los cambios propuestos en formato diff, lo que permite revisar adiciones y eliminaciones y guardar el parche propuesto.

SurgicalPatch solo está disponible cuando el análisis Sastria AI está incluido en la configuración de análisis seleccionada, mediante el modo **Deep AI Audit** o **Pure AI**.

Los parches generados mediante IA se proporcionan como ejemplos de remediación. Los usuarios deben revisar, validar y probar cuidadosamente los cambios propuestos antes de adoptarlos, para garantizar que sean seguros, adecuados y compatibles con la aplicación.

## Requisitos del sistema

Syhunt Hybrid NX puede ejecutar los modos Symbiotic AI y Augmented sin una GPU dedicada. Una GPU compatible puede acelerar el análisis Symbiotic AI y es necesaria para los modos Deep AI Audit y Pure AI.

La siguiente tabla resume los requisitos básicos del sistema de Syhunt Hybrid NX 7.3.

| Componente | Requisitos |
|---|---|
| CPU | Mínimo de 4 procesadores lógicos; se recomiendan 8 o más. Intel/AMD x86-64 nativo; Windows 11 en ARM es compatible mediante Prism. Linux en ARM no es compatible actualmente. |
| RAM | Mínimo de 32 GB; se recomiendan 64 GB. Los análisis simultáneos pueden requerir memoria adicional. |
| Almacenamiento | 128 GB libres en un SSD rápido, más espacio para datos de análisis; se recomienda una unidad de 1 TB. Sistemas físicos: SSD M.2 NVMe (PCIe 4.0+). Nube: NVMe o SSD equivalente con una velocidad de lectura de al menos 1 GB/s. |
| GPU para modelos avanzados de IA | Windows 11 con una GPU NVIDIA RTX compatible, o macOS con un procesador Apple M3, M4 o M5. |
| GPU recomendada para PC | NVIDIA RTX 5080 (16 GB de VRAM) o NVIDIA RTX Spark N1X. |
| Ejemplos de GPU en la nube | NVIDIA L4 (24 GB), A10G (24 GB) o L40S (48 GB). |
| Sistemas operativos (64 bits) | Windows 11, Windows Server 2019/2022/2025, macOS Sequoia 15.4.1 o posterior (Apple Silicon), Ubuntu 22.04 LTS o posterior, o Debian 12 o posterior. |
| Software adicional | Java o Java Headless en Linux y macOS; Wine64 Stable cuando aún no haya binarios nativos disponibles. Git es opcional para analizar repositorios Git. |
| Acceso a Internet | Opcional, pero recomendado para análisis de código y dinámicos; determinadas funciones requieren conectividad. |

La aceleración mediante GPU NVIDIA RTX en Linux está en desarrollo y sigue un calendario de lanzamiento independiente. Las GPU antiguas o de gama inferior pueden funcionar, pero no se garantiza la compatibilidad y el análisis profundo mediante IA puede ser significativamente más lento. Los HDD y SSD SATA también pueden causar graves cuellos de botella de rendimiento.

En macOS, Syhunt se ejecuta actualmente mediante Wine y Rosetta 2 de Apple. El hardware no está incluido en la licencia del software.

Para obtener información detallada sobre compatibilidad de hardware, requisitos adicionales, limitaciones específicas de cada plataforma y resultados de pruebas de rendimiento, consulte el documento oficial [Requisitos del sistema de Syhunt Hybrid NX (PDF)](https://www.syhunt.com/docs/various/syhunt-nx-system-requirements.pdf).

## Instalación de los modelos de IA

Los motores de análisis basados en IA introducidos en Syhunt Hybrid NX requieren modelos de IA instalados localmente. Syhunt distribuye estos modelos por separado en forma de imágenes ISO.

### Paquetes de instalación de modelos

Las siguientes imágenes ISO están disponibles para su descarga desde Syhunt:

| Imagen ISO | Paquete |
|---|---|
| `syhunt-hybrid-nx.iso` | Modelos de IA de Syhunt Hybrid NX |
| `syhunt-hybrid-nx-deep.iso` | Modelos Deep AI de Syhunt Hybrid NX |

Cada imagen ISO contiene su propio paquete de instalación de modelos y programas de instalación específicos para cada plataforma. El modelo JET-AI ya está incluido en la distribución de modelos, aunque su integración en Syhunt está prevista para principios de 2027. Los usuarios que hayan instalado el paquete correspondiente no necesitarán descargar adicionalmente el modelo JET-AI.

### Instalación en Windows

1. Descargue la imagen o las imágenes ISO correspondientes desde Syhunt.
2. Monte la imagen ISO en Windows.
3. Abra la unidad montada.
4. Ejecute `setup.exe`.
5. Siga las instrucciones de instalación en pantalla.

Repita el procedimiento de instalación para cada imagen ISO necesaria.

### Instalación en Linux y macOS

1. Descargue la imagen o las imágenes ISO correspondientes desde Syhunt.
2. Monte la imagen ISO en su sistema operativo.
3. Acceda a la imagen montada.
4. Ejecute `setup.jar` o, alternativamente, ejecute `setup.sh` desde el terminal.
5. Siga las instrucciones de instalación.

Para iniciar el instalador basado en Java desde el terminal:

```sh
java -jar setup.jar
```

Como alternativa, para iniciar el instalador basado en shell:

```sh
bash setup.sh
```

Repita el procedimiento de instalación para cada imagen ISO necesaria.

### Programas de instalación disponibles

Ambas imágenes ISO contienen sus propias copias de los siguientes programas de instalación:

| Programa de instalación | Sistemas operativos compatibles |
|---|---|
| `setup.exe` | Windows |
| `setup.jar` | Linux y macOS |
| `setup.sh` | Linux y macOS |

Los modelos de IA se instalan localmente y son utilizados directamente por los motores de análisis basados en IA de Syhunt. No se requiere ningún servicio externo de inferencia de IA.

## Selección de un modo de motor

### Web UI

Al configurar un análisis en la interfaz web de Syhunt Hybrid, seleccione el modo deseado en la sección Engine Mode de la interfaz de configuración del análisis.

Los modos de motor disponibles dependen del tipo de análisis que se está configurando.

Symbiotic AI es el modo de motor predeterminado tanto para el análisis estático como para el análisis dinámico en la interfaz web de Syhunt Hybrid NX.

### Interfaz de línea de comandos (CLI)

Al realizar análisis mediante la interfaz de línea de comandos, el modo de motor deseado puede especificarse utilizando el parámetro `-em` del comando `scancode` o `scanurl`.

**Sintaxis del parámetro:** `-em:[engine mode]`

#### Análisis estático (scancode)

El comando `scancode` admite los cinco modos de motor.

| Parámetro | Modo de motor |
|---|---|
| `-em:symb` | Symbiotic AI |
| `-em:deep` | Deep AI Audit |
| `-em:pure` | Pure AI |
| `-em:aug` | Augmented |
| `-em:det` | Deterministic (Predeterminado) |

Si se omite el parámetro `-em`, actualmente se utiliza el modo Deterministic de forma predeterminada.

#### Análisis dinámico (scanurl)

El comando `scanurl` admite los siguientes tres modos de motor.

| Parámetro | Modo de motor |
|---|---|
| `-em:symb` | Symbiotic AI (Predeterminado) |
| `-em:aug` | Augmented |
| `-em:det` | Deterministic |

Si se omite el parámetro `-em`, se utiliza el modo Symbiotic AI de forma predeterminada en NX.

Los modos Deep AI Audit (`deep`) y Pure AI (`pure`) no están disponibles al utilizar el escáner dinámico.

## Modos de motor predeterminados

Durante la fase inicial de lanzamiento de Syhunt Hybrid NX, el modo de motor predeterminado depende del escáner y de la interfaz utilizada para iniciar un análisis.

| Escáner | Interfaz web (NX) | CLI (NX) |
|---|---|---|
| Análisis estático (SAST) | Symbiotic AI | Deterministic (`det`) |
| Análisis dinámico (DAST) | Symbiotic AI | Symbiotic AI (`symb`) |

El modo Deterministic se ha mantenido intencionadamente como predeterminado del comando `scancode` durante la fase inicial de lanzamiento, para conservar el comportamiento existente y minimizar las interrupciones en los flujos de análisis automatizados, scripts e integraciones de CI/CD.

Está previsto que el modo predeterminado de `scancode` pase a ser Symbiotic AI después de la primera ronda de correcciones de errores y actualizaciones de estabilización.

Para el análisis dinámico, Symbiotic AI ya es el modo de motor predeterminado tanto en la interfaz web como en la interfaz de línea de comandos.

Para garantizar un comportamiento de análisis coherente entre futuras versiones, se recomienda que los usuarios especifiquen explícitamente su modo de motor preferido al configurar análisis automatizados o integraciones de CI/CD.

## Licencias y disponibilidad

El acceso a las nuevas capacidades basadas en IA introducidas en Syhunt 7.3 no está incluido automáticamente en las licencias existentes y requiere una migración de licencia de pago.

Esta decisión refleja la considerable inversión en investigación, entrenamiento de modelos, recursos computacionales y desarrollo de software, así como nuestro compromiso continuo de avanzar, perfeccionar y ampliar estas nuevas capacidades de IA en futuras versiones.

El modo Deterministic sigue disponible para los titulares de licencias existentes sin necesidad de migrar a Syhunt Hybrid NX.

El acceso a Syhunt Hybrid NX está sujeto a la política de distribución descrita en [IA responsable y disponibilidad de Community](#ia-responsable-y-disponibilidad-de-community).
