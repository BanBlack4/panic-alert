# Casos de Uso - SafeBreath

Este documento detalla los flujos de interacción principales para la aplicación SafeBreath, complementando el Blueprint Técnico para guiar el desarrollo de la lógica del sistema.

## 1. Detección Automática de Crisis y Alerta
**Actor:** Sistema (Smartwatch), Usuario, Contacto de Emergencia.

**Flujo Principal:**
1. El smartwatch detecta un pico de ritmo cardíaco (BPM) que supera el umbral personalizado del usuario mientras este se encuentra en reposo (basado en el Perfil de Salud).
2. El sistema inicia una vibración intensa en el reloj y lanza la pantalla de **Alerta Activa** en el móvil.
3. El usuario recibe una notificación push de alta prioridad.
4. Si el usuario no responde en 30 segundos, el sistema envía automáticamente un SMS/Notificación a los **Contactos de Emergencia** con la ubicación GPS actual.
5. Si el usuario interactúa, puede elegir entre "Breathe" (iniciar Modo de Calma) o "I'm Okay" (cancelar alerta).

## 2. Intervención Terapéutica (Modo de Calma)
**Actor:** Usuario, Aplicación.

**Flujo Principal:**
1. El usuario accede al **Modo de Calma Inmediata** (vía Alerta Activa o manualmente).
2. La aplicación inicia una guía visual (círculo expansivo) y háptica (vibraciones suaves sincronizadas) siguiendo la técnica 4-7-8.
3. El sistema monitorea el descenso del ritmo cardíaco en tiempo real.
4. Al finalizar, el usuario confirma su estado y la sesión se registra en el **Historial de Eventos**.

## 3. Configuración del Perfil de Salud y Dispositivos
**Actor:** Usuario.

**Flujo Principal:**
1. El usuario navega a la sección de **Perfil de Salud**.
2. Ingresa sus datos biométricos (edad, peso, condiciones médicas).
3. El sistema calcula automáticamente los umbrales de alerta iniciales.
4. El usuario vincula su wearable (Apple Watch, Fitbit, etc.) mediante la pantalla de **Conexión de Dispositivos**.
5. Se realiza una prueba de sincronización exitosa.

## 4. Análisis Preventivo y Revisión de Historial
**Actor:** Usuario, Profesional de Salud (opcional).

**Flujo Principal:**
1. El usuario accede a la pestaña de **Historial** para revisar eventos pasados.
2. Selecciona un evento específico para ver el **Detalle de Pico Cardíaco** (duración, BPM máximo, HRV).
3. El usuario puede iniciar un **Análisis Preventivo** manual para verificar su estado actual de calma antes de una situación estresante.
4. El usuario puede exportar el resumen de eventos de los últimos 30 días para compartirlo con su terapeuta.

## 5. Gestión de Red de Seguridad
**Actor:** Usuario.

**Flujo Principal:**
1. El usuario accede a **Contactos y Centros Médicos**.
2. Agrega un nuevo contacto de confianza desde su agenda.
3. Define el nivel de permiso (Notificación automática vs. Solo manual).
4. El sistema envía una invitación/notificación al contacto informándole que ha sido añadido como red de seguridad.
