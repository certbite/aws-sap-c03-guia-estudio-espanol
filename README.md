# AWS SAP-C03 en español (2026–2027) — Pesos por dominio, hoja de repaso y 10 preguntas de práctica

> **Diagnóstico gratis (10 preguntas, resultado por dominio):** https://certbite.pages.dev/sap-c03-es/?src=github
> **Exámenes de práctica completos en Udemy:** https://www.udemy.com/course/aws-solutions-architect-pro-sap-c03-6-examenes-de-practica/?couponCode=SAPC03ES97
> Precio de lanzamiento de 12,99 USD con el cupón, válido hasta el 13 de enero de 2027

El examen SAP-C03 (AWS Certified Solutions Architect – Professional) sustituye al SAP-C02 y está vigente desde el 17 de noviembre de 2026. Esta hoja resume la guía oficial del examen: formato, ritmo, los cinco dominios con sus pesos y los patrones de decisión que más ayudan en las preguntas de escenario largas.

## Formato del examen

| | |
|---|---|
| **Preguntas** | 75: 65 puntúan y 10 no puntúan (no se identifican) |
| **Tipos** | Opción múltiple (1 correcta de 4) o respuesta múltiple (2 o más correctas de 5 o más; hay que marcar todas) |
| **Duración** | 180 minutos |
| **Aprobado** | 750 sobre una escala de 100–1.000 (puntaje escalado, no es el 75 % de aciertos); puntaje compensatorio |
| **Modalidad** | Centro Pearson VUE o en línea con supervisión; sin penalización por adivinar |
| **Idiomas** | Inglés, japonés, coreano, portugués (Brasil), chino simplificado y español (Latinoamérica) |

## Dominios y pesos

| # | Dominio | Peso | ~Preguntas | Lo esencial |
|---|---|---|---|---|
| 1 | Diseño e implementación de arquitecturas creadas para la nube | 25% | 16 | Arquitecturas nativas de la nube, integración de IA/ML (Bedrock, RAG, agentes), híbrido, redes, datos y bases de datos |
| 2 | Seguridad, cumplimiento y gobernanza | 25% | 16 | Identidad, cifrado y claves, gobernanza multicuenta, cumplimiento y residencia de datos, controles de IA responsable |
| 3 | Diseño de arquitecturas optimizadas en costos | 15% | 10 | Modelos de precios, costos de transferencia de datos, asignación y visibilidad de costos, almacenamiento y bases de datos |
| 4 | Resiliencia, migración y continuidad del negocio | 15% | 10 | Estrategias de migración, recuperación ante desastres (DR), continuidad y protección contra ransomware |
| 5 | Excelencia operativa y automatización | 20% | 13 | Infraestructura como código, CI/CD y DevSecOps, observabilidad, automatización operativa |

> Los dominios 1 y 2 suman el 50 %. Frente al SAP-C02 (4 dominios) hay 5 dominios nuevos y entra la IA generativa: Amazon Bedrock (guardrails, Knowledge Bases), inferencia con SageMaker AI y más. Las preguntas aproximadas son los pesos aplicados a las 65 preguntas que puntúan, redondeados.

## Consejos de ritmo

- Unos 2 min 24 s por pregunta (75 preguntas en 180 minutos).
- Puntos de control: pregunta 25 a los 60 min, pregunta 50 a los 120 min, pregunta 75 a los 180 min.
- Lee primero la última frase: ahí está lo que se pregunta. Después subraya la restricción.
- Marca las dudosas y vuelve al final; no hay penalización por adivinar, así que responde siempre.
- En respuesta múltiple, si falta una opción correcta la pregunta entera cuenta como incorrecta.

## Patrones de decisión y trampas frecuentes

- Orden estricto y una sola entrega: SQS FIFO o Kinesis con clave de partición. Desacoplar sin orden: SQS estándar. Enrutar eventos por contenido o entre cuentas: EventBridge. Flujos de varios pasos: Step Functions.
- Muchas VPC y redes locales: Transit Gateway (el peering no es transitivo). Exponer un servicio sin unir redes: PrivateLink.
- Personal con su IdP corporativo: IAM Identity Center. Usuarios de una app: Cognito. Guardarraíles en toda la organización: SCP. Cuentas nuevas estandarizadas: Control Tower.
- Carga estable: Savings Plans o Reserved Instances; tolerante a interrupciones: Spot. S3 desde subredes privadas: punto de enlace de VPC de tipo gateway (sin costo por GB).
- DR de menor a mayor costo: backup y restore, pilot light, warm standby, activo/activo. Multi-AZ cubre fallos de zona; una región caída pide replicación entre regiones.
- Misma plantilla en muchas cuentas y regiones: CloudFormation StackSets. Despliegue con reversión rápida: blue/green o canary. Trazas distribuidas: X-Ray u OpenTelemetry.
- Ignorar la restricción es la trampa nº 1: 'más rentable', 'menor sobrecarga operativa', 'mínimo tiempo de inactividad' o 'sin cambiar la aplicación' decide entre dos opciones que funcionan.
- Estudiar con material del SAP-C02: los dominios y pesos cambiaron y muchas guías siguen con los 4 dominios antiguos.

## Preguntas de práctica (10)

Preguntas originales, escritas a partir de la guía oficial. No son preguntas reales del examen. Despliega cada una para ver la respuesta y la explicación.

### Pregunta 1 (Resiliencia, migración y continuidad del negocio)

Hace 3 horas, un desarrollador ejecutó por accidente un script que dañó miles de elementos de una tabla de DynamoDB de producción. La empresa necesita restaurar la tabla al estado inmediatamente anterior a la ejecución del script. ¿Qué capacidad debía estar habilitada?

- **A.** Tablas globales.
- **B.** DynamoDB Streams, que conserva un registro permanente de todos los cambios que puede reproducirse a la inversa para deshacer el script.
- **C.** La recuperación a un momento dado (PITR) de la tabla.
- **D.** DAX.

<details>
<summary>Ver la respuesta y la explicación</summary>

**Respuesta correcta: C**

PITR de DynamoDB proporciona copias de seguridad continuas y restauraciones a cualquier momento de la ventana de recuperación.

- **A:** Incorrecto. Las tablas globales replican el daño.
- **B:** Incorrecto. Streams conserva 24 horas de cambios y no restaura las tablas automáticamente.
- **C:** Correcto. PITR restaura a cualquier segundo dentro de la ventana de recuperación.
- **D:** Incorrecto. DAX es una caché.

Fuente: https://docs.aws.amazon.com/es_es/amazondynamodb/latest/developerguide/PointInTimeRecovery.html

</details>

### Pregunta 2 (Seguridad, cumplimiento y gobernanza)

Un bufete de abogados duda en usar Amazon Bedrock porque teme que sus solicitudes confidenciales se usen para entrenar modelos fundacionales o sean visibles para los proveedores de modelos. ¿Qué debe explicar el arquitecto?

- **A.** Bedrock no almacena ni usa las solicitudes ni las respuestas para entrenar modelos ni las comparte con los proveedores de modelos, y los datos pueden cifrarse con KMS y mantenerse privados con PrivateLink.
- **B.** AWS siempre registra las solicitudes en CloudTrail con su texto completo.
- **C.** Bedrock usa las solicitudes de los clientes para mejorar los modelos base, a menos que el bufete lo rechace por correo electrónico.
- **D.** Los proveedores de modelos pueden leer las solicitudes, pero prometen no conservarlas.

<details>
<summary>Ver la respuesta y la explicación</summary>

**Respuesta correcta: A**

Amazon Bedrock no usa las solicitudes ni las respuestas para entrenar modelos ni las distribuye a terceros; los clientes controlan el registro y el cifrado.

- **A:** Correcto. Esto coincide con el modelo de protección de datos de Bedrock.
- **B:** Incorrecto. CloudTrail registra metadatos de la API, no el contenido completo de las solicitudes.
- **C:** Incorrecto. Bedrock no usa las solicitudes ni las respuestas para entrenar modelos de AWS ni de terceros.
- **D:** Incorrecto. Los proveedores de modelos no tienen acceso a las solicitudes de los clientes en Bedrock.

Fuente: https://docs.aws.amazon.com/es_es/bedrock/latest/userguide/data-protection.html

</details>

### Pregunta 3 (Diseño e implementación de arquitecturas creadas para la nube)

Un sitio web minorista se ejecuta en instancias Amazon EC2 de un grupo de Auto Scaling detrás de un Application Load Balancer. Los carritos de compra de los usuarios se almacenan en la memoria de las instancias, y las sesiones persistentes están habilitadas. Durante los eventos de reducción horizontal, los clientes pierden sus carritos, y la carga está desequilibrada entre las instancias. ¿Qué cambio resuelve mejor ambos problemas?

- **A.** Asociar un volumen de Amazon EBS a cada instancia y escribir los carritos en disco.
- **B.** Trasladar los datos de sesión y de los carritos a ElastiCache y hacer que las instancias no tengan estado.
- **C.** Aumentar la duración de la persistencia a 7 días y habilitar el drenaje de conexiones en el grupo de destino.
- **D.** Sustituir el grupo de Auto Scaling por una flota fija de instancias más grandes para que nunca haya reducción horizontal.

<details>
<summary>Ver la respuesta y la explicación</summary>

**Respuesta correcta: B**

Los niveles de aplicación sin estado guardan el estado de sesión en un almacén externo como ElastiCache o DynamoDB, lo que permite escalar libremente y distribuir la carga de forma uniforme.

- **A:** Incorrecto. Los volúmenes de EBS están vinculados a una sola instancia, por lo que las demás instancias no pueden leer los datos y los carritos se pierden con la instancia.
- **B:** Correcto. El estado externo sobrevive a la terminación de la instancia y, sin persistencia, el ALB puede equilibrar las solicitudes de forma uniforme.
- **C:** Incorrecto. Una persistencia más larga empeora el desequilibrio de carga, y los carritos se siguen perdiendo cuando termina una instancia.
- **D:** Incorrecto. Esto elimina la elasticidad, aumenta el costo y mantiene un punto único de fallo por usuario.

Fuente: https://docs.aws.amazon.com/es_es/AmazonElastiCache/latest/dg/elasticache-use-cases.html

</details>

### Pregunta 4 (Seguridad, cumplimiento y gobernanza)

Un registro central de ECR en una cuenta de servicios compartidos aloja imágenes base de referencia. Todas las cuentas de la organización deben poder extraer las imágenes, pero solo el rol de CI del equipo de plataforma puede enviarlas. ¿Qué debe configurar el arquitecto?

- **A.** Hacer públicos los repositorios en Amazon ECR Public Gallery.
- **B.** Una política de IAM en la cuenta de servicios compartidos que conceda ecr:* a todas las cuentas.
- **C.** Una política de repositorio de ECR que permita las acciones de extracción para aws:PrincipalOrgID y las acciones de envío solo para el ARN del rol de CI.
- **D.** Replicar los repositorios en todas las cuentas.

<details>
<summary>Ver la respuesta y la explicación</summary>

**Respuesta correcta: C**

Las políticas de repositorio de ECR pueden conceder acceso de extracción a toda la organización y restringir el envío a entidades principales concretas.

- **A:** Incorrecto. Las imágenes internas serían accesibles públicamente.
- **B:** Incorrecto. Las políticas de IAM de una cuenta no pueden conceder permisos a entidades principales de otras cuentas.
- **C:** Correcto. Las políticas de repositorio controlan los permisos de extracción y envío entre cuentas.
- **D:** Incorrecto. La replicación duplica las imágenes y la administración.

Fuente: https://docs.aws.amazon.com/es_es/AmazonECR/latest/userguide/repository-policies.html

</details>

### Pregunta 5 (Excelencia operativa y automatización)

Un sistema distribuido tiene picos de latencia intermitentes. Los ingenieros no saben qué servicio de una cadena de 12 microservicios causa el retraso. ¿Qué debe habilitar el arquitecto?

- **A.** AWS Config.
- **B.** Más métricas de CPU en todos los hosts, recopiladas con resolución de un segundo y almacenadas durante 15 meses.
- **C.** Eventos de datos de CloudTrail.
- **D.** Rastreo distribuido con AWS X-Ray (o ADOT) y el mapa de servicios.

<details>
<summary>Ver la respuesta y la explicación</summary>

**Respuesta correcta: D**

El rastreo distribuido identifica los cuellos de botella entre las llamadas a servicios.

- **A:** Incorrecto. Config hace un seguimiento de la configuración.
- **B:** Incorrecto. Las métricas de CPU no muestran las rutas de las solicitudes.
- **C:** Incorrecto. Registran las llamadas a la API sobre recursos de AWS.
- **D:** Correcto. El rastreo muestra la latencia de cada salto entre servicios.

Fuente: https://docs.aws.amazon.com/es_es/AmazonCloudWatch/latest/monitoring/CloudWatch-ServiceLens.html

</details>

### Pregunta 6 (Diseño e implementación de arquitecturas creadas para la nube)

Un servicio de pujas en tiempo real lee los mismos elementos de DynamoDB millones de veces por segundo y necesita una latencia de lectura de microsegundos. Las lecturas pueden ser eventualmente coherentes, y el equipo no quiere cambiar la lógica de acceso a datos más allá de usar un cliente compatible. ¿Qué debe añadir el arquitecto?

- **A.** DynamoDB Accelerator (DAX).
- **B.** Tablas globales de DynamoDB en más regiones.
- **C.** ElastiCache con código cache-aside personalizado para cada consulta.
- **D.** Capacidad aprovisionada con Auto Scaling hasta un máximo mayor.

<details>
<summary>Ver la respuesta y la explicación</summary>

**Respuesta correcta: A**

DAX es una caché totalmente administrada y compatible con la API de DynamoDB que ofrece latencia de microsegundos para lecturas eventualmente coherentes.

- **A:** Correcto. DAX es una caché en memoria compatible con la API de DynamoDB con lecturas en microsegundos.
- **B:** Incorrecto. Las tablas globales añaden réplicas regionales, no caché de microsegundos.
- **C:** Incorrecto. Esto requiere nueva lógica de caché en la aplicación.
- **D:** Incorrecto. Más capacidad mantiene la latencia en milisegundos.

Fuente: https://docs.aws.amazon.com/es_es/amazondynamodb/latest/developerguide/DAX.html

</details>

### Pregunta 7 (Excelencia operativa y automatización)

Los desarrolladores necesitan solucionar problemas de forma interactiva en contenedores de ECS Fargate en ejecución. Seguridad exige acceso controlado por IAM, con registro de los comandos y sin SSH. ¿Qué debe habilitar el arquitecto?

- **A.** ECS Exec con registro en CloudWatch Logs o S3.
- **B.** Un servidor SSH en cada imagen de contenedor, con claves compartidas por el equipo de desarrollo y almacenadas en el repositorio.
- **C.** Tareas más grandes.
- **D.** IP públicas en las tareas.

<details>
<summary>Ver la respuesta y la explicación</summary>

**Respuesta correcta: A**

ECS Exec permite el acceso interactivo a los contenedores con control de IAM y registro.

- **A:** Correcto. ECS Exec usa SSM para abrir sesiones con registro.
- **B:** Incorrecto. Las claves SSH en las imágenes no son seguras.
- **C:** Incorrecto. El tamaño no proporciona acceso.
- **D:** Incorrecto. Esto aumenta la exposición.

Fuente: https://docs.aws.amazon.com/es_es/AmazonECS/latest/developerguide/ecs-exec.html

</details>

### Pregunta 8 (Diseño e implementación de arquitecturas creadas para la nube)

Un proveedor SaaS usa un bus de eventos personalizado de Amazon EventBridge en us-east-1 para ingerir eventos de negocio de las aplicaciones productoras. El negocio exige que la ingesta de eventos continúe con cambios mínimos en los productores si EventBridge se degrada en us-east-1, y que la conmutación por error sea automática. ¿Qué solución debe implementar el arquitecto?

- **A.** Configurar los productores para que escriban en us-east-1 y us-west-2 en cada solicitud y deduplicar los eventos en los consumidores.
- **B.** Crear un punto de enlace global de EventBridge con una región principal y otra secundaria, una comprobación de estado de Route 53 sobre una alarma de CloudWatch y la replicación de eventos habilitada, y hacer que los productores envíen los eventos al ID del punto de enlace.
- **C.** Crear un archivo de EventBridge en us-east-1 y reproducir los eventos en us-west-2 después de una interrupción.
- **D.** Usar un registro ponderado de Route 53 para enviar el 50 % de las llamadas PutEvents a cada región.

<details>
<summary>Ver la respuesta y la explicación</summary>

**Respuesta correcta: B**

Los puntos de enlace globales de EventBridge proporcionan tolerancia a fallos regionales para la ingesta de eventos con conmutación por error automática y, opcionalmente, replican los eventos en la región secundaria.

- **A:** Incorrecto. Las escrituras dobles duplican el costo y la complejidad y requieren lógica de deduplicación en cada consumidor.
- **B:** Correcto. Los puntos de enlace globales conmutan por error la ingesta automáticamente a la región secundaria según la comprobación de estado.
- **C:** Incorrecto. Los archivos reproducen eventos pasados; no mantienen la ingesta durante una degradación.
- **D:** Incorrecto. Las llamadas PutEvents van a los puntos de enlace regionales de AWS, por lo que no se puede dirigir a los productores hacia ellos mediante un registro de Route 53 personalizado.

Fuente: https://docs.aws.amazon.com/es_es/eventbridge/latest/userguide/eb-global-endpoints.html

</details>

### Pregunta 9 (Seguridad, cumplimiento y gobernanza)

Un SaaS de gestión documental necesita reglas de autorización detalladas como "los editores pueden modificar documentos de las carpetas de las que son propietarios, salvo que el documento esté bloqueado". Las reglas cambian a menudo y están repartidas entre los microservicios como sentencias if codificadas de forma fija. La empresa quiere un motor de políticas central y auditable. ¿Qué debe recomendar el arquitecto?

- **A.** Una tabla de Amazon DynamoDB que almacene cada combinación permitida de usuario, documento y acción, y que cada servicio lea directamente antes de cada operación.
- **B.** Políticas de IAM asociadas al usuario de IAM de cada usuario final.
- **C.** Amazon Verified Permissions con políticas Cedar, al que llama cada servicio para autorizar las acciones.
- **D.** Grupos de Cognito con un grupo por documento.

<details>
<summary>Ver la respuesta y la explicación</summary>

**Respuesta correcta: C**

Amazon Verified Permissions es un servicio de autorización administrado que evalúa políticas Cedar para los recursos de la aplicación.

- **A:** Incorrecto. Precalcular todas las combinaciones es enorme y difícil de mantener correcto a medida que cambian las reglas.
- **B:** Incorrecto. Los usuarios finales de la aplicación no deben ser usuarios de IAM, e IAM no modela recursos de la aplicación como las carpetas.
- **C:** Correcto. Verified Permissions externaliza la autorización detallada en políticas Cedar evaluadas de forma central.
- **D:** Incorrecto. Los grupos por documento no escalan y no pueden expresar condiciones como los bloqueos.

Fuente: https://docs.aws.amazon.com/es_es/verifiedpermissions/latest/userguide/what-is-avp.html

</details>

### Pregunta 10 (Diseño de arquitecturas optimizadas en costos)

Una función Lambda que procesa imágenes se ejecuta 2 millones de veces al día con 3008 MB de memoria y 900 ms de duración. El equipo nunca probó otras configuraciones de memoria. ¿Cómo debe optimizar el costo el arquitecto?

- **A.** Usar siempre la memoria mínima de 128 MB, porque ahí el costo por milisegundo es el más bajo.
- **B.** Aumentar el tiempo de espera a 15 minutos.
- **C.** Usar simultaneidad aprovisionada para todas las invocaciones.
- **D.** Comparar configuraciones de memoria con Lambda Power Tuning y elegir la más barata que cumpla los objetivos.

<details>
<summary>Ver la respuesta y la explicación</summary>

**Respuesta correcta: D**

El costo de Lambda depende de la memoria y la duración; comparar configuraciones de memoria, y considerar arm64, permite encontrar la configuración óptima.

- **A:** Incorrecto. Menos memoria puede aumentar la duración y el costo.
- **B:** Incorrecto. Los tiempos de espera no reducen el costo.
- **C:** Incorrecto. La simultaneidad aprovisionada añade costo por capacidad constante.
- **D:** Correcto. Las pruebas encuentran la configuración con el mejor equilibrio entre costo y duración.

Fuente: https://docs.aws.amazon.com/es_es/lambda/latest/dg/configuration-memory.html

</details>

## Fuentes

- [Guía oficial del examen SAP-C03 (AWS)](https://docs.aws.amazon.com/aws-certification/latest/solutions-architect-professional-03/solutions-architect-professional-03.html)
- [Página oficial de la certificación (duración, precio, idiomas)](https://aws.amazon.com/certification/certified-solutions-architect-professional/)

---

> **Diagnóstico gratis (10 preguntas, resultado por dominio):** https://certbite.pages.dev/sap-c03-es/?src=github
> **Exámenes de práctica completos en Udemy:** https://www.udemy.com/course/aws-solutions-architect-pro-sap-c03-6-examenes-de-practica/?couponCode=SAPC03ES97
> Precio de lanzamiento de 12,99 USD con el cupón, válido hasta el 13 de enero de 2027

Guía completa en la web: https://certbite.pages.dev/sap-c03-es/guide/?src=github

## Licencia y aviso

Contenido bajo licencia [CC BY 4.0](LICENSE): puedes compartirlo y adaptarlo con atribución a CertBite (Rayan Alami).

Material de estudio no oficial de CertBite (Rayan Alami). No afiliado a Amazon Web Services ni respaldado por AWS. AWS es marca de Amazon.com, Inc. o sus filiales. Las preguntas son originales y no son preguntas reales del examen. Los patrones son orientativos: verifica los detalles vigentes en la guía oficial. Parte del contenido se preparó con ayuda de IA.
