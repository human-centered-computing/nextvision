[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextVision

**Estado: solo planificación y estructura inicial del repositorio. No se afirma que exista implementación, despliegue, hallazgos de investigación ni contratación. La Universidad de Harran es la primera sede piloto prevista, sujeta a aprobación institucional y ética; se empezará con datos sintéticos y, posteriormente, se invitará voluntariamente a agricultores.**

## Propósito
Infraestructura independiente y reutilizable de procesamiento de imagen y vídeo; no es un subsistema solo agrícola ni duplica NextView.

## Apartados y alcance
Mejora visual (RetinexTapetum), detección, segmentación, clasificación, seguimiento, análisis de vídeo (Tapetum Sentinel), OCR, conjuntos de datos y entrenamiento, evaluación y API de inferencia versionadas.

## Preguntas de debate e investigación
- ¿Mejorar imágenes con poca luz ayuda también a la detección y seguimiento posteriores, no solo a su aspecto?
- ¿Cómo generalizar entre laboratorio, invernadero, campus, luces estacionales e imágenes de drones sin fuga de datos?
- ¿Qué compromisos presentan inferencia en el borde y centralizada en precisión, latencia, coste computacional, privacidad y falsas alarmas?

## Límites y responsabilidades
Gestiona trabajos visuales, versiones del modelo y la canalización, y resultados espaciales. NextAI da acceso por API a proveedores y modelos; NextIoT recibe datos y metadatos de cámaras y dispositivos; NextStorage guarda medios autorizados; NextGeo georreferencia. Cada módulo consumidor interpreta los resultados para su uso operativo. Se conservan identidad, historial y licencias de los proyectos Tapetum; solo se reutilizan adaptadores revisados. Sin vigilancia biométrica ni diagnóstico sanitario o de enfermedades sin revisión.

## Primer hito propuesto
Trabajo reproducible con imágenes sintéticas o licenciadas: originales frente a mejoradas, detección de objetos y seguimiento opcional; estado por API, metadatos del modelo y umbral, etiquetas revisadas y salidas comprobables visualmente. Primero por lotes; vídeo e inferencia en el borde, después.

## Evaluación y aceptación propuestas
Usar el mismo conjunto de prueba reservado para línea base y mejora; PSNR/SSIM/LPIPS donde haya referencia real; mAP, precisión y exhaustividad, falsas alarmas, IDF1 si se aplica seguimiento, latencia p95 y recursos por imagen. Prohibir acceso a medios entre entornos. Informar confianza y fallos, sin afirmar mejoras no medidas.

## Dependencias de diseño (no integración en tiempo de ejecución)
[NextIoT](https://github.com/human-centered-computing/nextiot) · [NextAI](https://github.com/human-centered-computing/nextai) · [NextStorage](https://github.com/human-centered-computing/nextstorage) · [NextData](https://github.com/human-centered-computing/nextdata) · [NextRole](https://github.com/human-centered-computing/nextrole) · [NextEthics](https://github.com/human-centered-computing/nextethics) · [NextGeo](https://github.com/human-centered-computing/nextgeo) · [NextNotify](https://github.com/human-centered-computing/nextnotify)

**Usuarios previstos:** [NextAgro](https://github.com/human-centered-computing/nextagro) · [NextEnergy](https://github.com/human-centered-computing/nextenergy) · [NextWater](https://github.com/human-centered-computing/nextwater) · [NextGeo](https://github.com/human-centered-computing/nextgeo)

## Trabajos relacionados y referencias
- Repositorio independiente del producto: [NextVision](https://github.com/human-centered-computing/nextvision)
- Análisis canónico: [NVISION-A01](https://github.com/human-centered-computing/nextroadmap/blob/main/NextVision/ANALYSIS.md)
- Debate de investigación: [NextAgora / NextVision](https://github.com/human-centered-computing/nextagora/tree/main/discussions/next-vision)
- Especificación del marco: [NextVision](https://github.com/human-centered-computing/nextlife-framework/tree/main/NextVision)

Los enlaces canónicos de la rama principal estarán disponibles cuando se revisen y fusionen las solicitudes coordinadas de cambios de documentación.

**Referencias de origen (consultadas el 2026-12-06; candidatas, no versiones aprobadas):**
- [RetinexTapetum / tapetum-framework](https://github.com/human-centered-computing/tapetum-framework)
- [Tapetum Sentinel](https://github.com/human-centered-computing/tapetum-sentinel)
- [OpenCV](https://opencv.org/about/)

Antes de implementar, se deben registrar la persona responsable del mantenimiento y una persona revisora independiente. Preparado con ayuda de IA; las preguntas de investigación y los objetivos de aceptación son propuestas, no resultados.

Licencia de software predeterminada de HCC: AGPL-3.0. Los modelos, conjuntos de datos y recursos importados pueden tener otras licencias y permisos. No se han copiado código ni datos de terceros.
