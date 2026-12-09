# V2_MIGRATION_PLAN — Diagnóstico y Arquitectura de COMETOS OS V2

## 1. Diagnóstico inicial
- **Estado de partida:** Repositorio inicializado desde cero sin código legado previo que migrar.
- **Objetivo:** Establecer una arquitectura modular limpia en Kotlin + Jetpack Compose compatible con Android 8.0+ (API 26) hasta Android 14/15 (API 34/35), con perfil de referencia en **Moto G72 (Android 13, API 33)**.

## 2. Arquitectura por capas
- `core/`: Bus de eventos tipado (`CometosEventBus`), puente con APIs públicas (`AndroidSystemBridge`), gestión contextual de permisos (`PermissionManager`), adaptación de dispositivo (`DeviceAdaptation`) y manejo unificado de errores (`UnifiedErrorHandler`).
- `ui/theme/glass/`: `LiquidGlassEngine`, `GlassMaterialRegistry`, `DesignTokenEngine`, `VisualMotionEngine` y librería de componentes Compose.
- `ui/intro/`: `CometosIntroAnimationEngine` con 9 escenas secuenciales interactivas y persistencia de estado.
- `features/`: Módulos desacoplados para `island` (Dynamic Island 2.0), `controlcenter`, `ai` (CometosAIEngine), `settings` (Settings Studio), `performance` (CometosPerformanceEngine) y `lockscreen` (LockScreenExperienceEngine).

## 3. Fases de implementación
1. **Fase 1 (Base & CI):** Estructura Gradle, `AndroidManifest.xml` con `CATEGORY_HOME`, core de eventos/permisos y workflow de GitHub Actions.
2. **Fase 2 (Liquid Glass & Intro):** Tokens de diseño, degradación adaptativa de blur y motor de introducción cinematográfica.
3. **Fase 3 (Motores funcionales):** Dynamic Island, Control Center, Settings Studio, Performance Engine y Lock Screen Experience.
4. **Fase 4 (Verificación en dispositivo):** Pruebas de ciclo de vida, rotación, memoria y consumo en Moto G72.
