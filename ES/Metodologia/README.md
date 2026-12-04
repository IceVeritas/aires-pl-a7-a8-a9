# Metodología de la investigación

Esta sección explica el enfoque del proyecto **IceVeritas-Data-TIR-FR**. Reúne las preguntas de investigación, las hipótesis de trabajo y los indicadores que permiten estudiar los incidentes comunicados, los posibles factores de vulnerabilidad y las condiciones de aparcamiento y descanso de los conductores profesionales en el corredor mediterráneo francés (**A7, A8 y A9**).

## Hipótesis de trabajo e indicadores verificables

El documento plantea posibles explicaciones para las diferencias observadas entre las distintas autopistas y áreas de servicio. Son hipótesis que se pueden investigar, no conclusiones definitivas, valoraciones jurídicas ni hechos ya demostrados. Para comprobarlas se pueden consultar:

- Documentación pública y regulatoria, como informes de *ART* y *DGITM*;
- Contratos de concesión y especificaciones técnicas (*Cahiers des charges* de *ASF* y *ESCOTA*);
- Respuestas oficiales de las instituciones y estadísticas públicas;
- Normas de seguridad para aparcamientos, como la norma europea *SSTPA*.

[**Hipótesis de trabajo e indicadores verificables**](Preguntas-Abiertas-e-Hipotesis.md)

## Principios y límites del análisis

1. **Evaluación de las fuentes y escala de fiabilidad A–E.** Los incidentes comunicados, las reseñas en plataformas de navegación y alojamiento (*Google Maps*, *Truckfly*, *park4night*), las noticias y la información institucional se valoran teniendo en cuenta quién publica, su relación con lo ocurrido y si la información se puede comprobar.
2. **Un aviso no es un hecho probado.** Una hipótesis de trabajo, el comentario de un usuario o la mención de un tema en fuentes públicas no demuestran por sí solos que exista un problema sistemático ni atribuyen responsabilidad judicial o contractual a las concesionarias.
3. **Cada registro se revisa en su contexto.** Se buscan duplicados y quejas generales —por ejemplo, sobre precios, peajes o multas de velocidad— para dejar solo la información relacionada directamente con la seguridad de los conductores, los vehículos y la carga.

El objetivo es comparar los datos y documentos públicos disponibles, comprobar distintas explicaciones posibles y distinguir con claridad entre **observación**, **aviso público**, **hecho comprobado** y **valoración analítica**.

## Base tecnológica: GigaVeritas Suite

**IceVeritas** utiliza módulos de software especializados, desarrollados como parte de la futura suite **GigaVeritas Suite**. En esta investigación, estas herramientas se han utilizado para reunir, revisar técnicamente, documentar y conservar materiales digitales relacionados con los avisos y los incidentes analizados.

Los módulos utilizados son:

- **<a href="https://github.com/IceVeritas/GigaVeritas-Digital-Evidence-Framework/blob/main/solo_lectura.py" target="_blank" rel="noopener noreferrer" title="Solo lectura V9.3">Solo Lectura V9.3</a>**: extrae y organiza información, examina archivos, registra sus datos técnicos y calcula hashes SHA-256.
- **Time Stamp V2.0.0**: localiza y describe archivos digitales relacionados, registra sus datos temporales y genera informes JSON asociados.
- **<a href="https://github.com/IceVeritas/GigaVeritas-Digital-Evidence-Framework/blob/main/forensic_core.py" target="_blank" rel="noopener noreferrer" title="Núcleo forense 2.3.0">Forensic Core 2.3.0</a>**: módulo común para validar rutas de archivos, recorrer directorios de forma segura, comprobar la integridad de los archivos y extraer metadatos técnicos.
- **Manifest V2.1**: reúne los resultados de los distintos módulos, compara hashes SHA-256 y genera manifiestos estructurados, informes HTML y resúmenes documentales.
- **Merkle Tree V1.0.0 (<code>merkle_tree.py</code>)**: crea un árbol de Merkle a partir del manifiesto inicial y de las pruebas digitales relacionadas. Calcula hashes SHA-256 de archivos individuales (PNG, MKV, TXT y otros formatos compatibles), genera la Merkle Root y pruebas de inclusión individuales (*Merkle proofs*), y permite comprobar más adelante la integridad del paquete generado.
- **Blockchain Anchor V1.1.0 (<code>blockchain_anchor.py</code>)**: fija criptográficamente la Merkle Root mediante el protocolo OpenTimestamps. Envía el hash a varios calendarios independientes de OpenTimestamps, genera un recibo binario .ots y un informe JSON, actualiza el recibo cuando se confirma su inclusión en bloques de Bitcoin y permite inspeccionarlo, comparar la Merkle Root y consultar las certificaciones confirmadas y pendientes.

### Referencia metodológica

Al diseñar y aplicar estos procedimientos se tuvieron en cuenta los principios de identificación, recogida, adquisición y conservación de pruebas digitales recogidos en la norma internacional **ISO/IEC 27037:2012**.

La mención de esta norma indica que se ha utilizado como referencia metodológica. No significa que los módulos de software estén certificados, acreditados o declaren cumplir todos sus requisitos.

Calcular y comparar hashes SHA-256 ayuda a comprobar que los archivos estudiados coinciden en las distintas fases del proceso. Por sí solo, este cálculo no demuestra quién creó los materiales, si son auténticos, cuál es su origen ni si se han conservado sin cambios desde el principio.

### Desarrollo y código fuente

El desarrollo de los componentes de software continúa como parte del futuro ecosistema **GigaVeritas Suite**.

- **Repositorio del código fuente:** <code>GigaVeritas-Digital-Evidence-Framework</code> (el repositorio público con el código y la documentación técnica estará disponible en GitHub).

---

[**IceVeritas**](https://icedux.art) · [Contacto](https://icedux.art/contact.html) · [Conjunto de datos](https://github.com/IceVeritas/IceVeritas-Data-TIR-FR/tree/main/BG/Danni)

**Versión: 1.0 · Fecha: 23 de octubre de 2026**
