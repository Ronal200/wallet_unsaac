# Wallet UNSAAC

Aplicación móvil de billetera personal desarrollada con **Flutter** y **Cubit (flutter_bloc)**.

| | |
|---|---|
| **Asignatura** | Desarrollo de Software II (IF616BIN) |
| **Unidad / Sesión** | Unidad II — Sesión 1 |
| **Estudiante** | Ronal Franklin Choquenaira Garcia (código 174941) |
| **Docente** | Mtro. Ing. Yover Collantes Valer |
| **Repositorio** | <https://github.com/Ronal200/wallet_unsaac> |

> **Para el docente evaluador:** esta guía explica paso a paso cómo clonar, ejecutar y verificar los cuatro retos. Si tiene Flutter instalado, el proceso toma unos 5 minutos. El informe detallado está en [`docs/INFORME.md`](docs/INFORME.md).

---

## Contenido

1. [Retos implementados](#1-retos-implementados)
2. [Requisitos previos](#2-requisitos-previos)
3. [Pasos para ejecutar el proyecto](#3-pasos-para-ejecutar-el-proyecto)
4. [Cómo verificar cada reto](#4-cómo-verificar-cada-reto)
5. [Pruebas automatizadas](#5-pruebas-automatizadas)
6. [Estructura del proyecto](#6-estructura-del-proyecto)
7. [Solución de problemas](#7-solución-de-problemas)

---

## 1. Retos implementados

| Reto | Funcionalidad | Archivos principales |
|:---:|---|---|
| 1 | **Tema persistente:** modo claro, oscuro o sistema, que se conserva al cerrar la app. | `theme_cubit.dart`, `main.dart` |
| 2 | **Saldo privado:** botón de ojo que oculta o muestra los importes. | `privacy_cubit.dart`, `balance_card.dart` |
| 3 | **Saldo con estados:** carga, éxito y error con opción de reintentar. | `balance_cubit.dart`, `balance_state.dart` |
| 4 | **Color semilla configurable:** cinco colores aplicables a los temas claro y oscuro. | `theme_state.dart`, `app_theme.dart` |

---

## 2. Requisitos previos

Instale lo siguiente en su equipo antes de clonar:

| Herramienta | Versión | Enlace | Verificar con |
|---|---|---|---|
| **Git** | Cualquiera reciente | <https://git-scm.com/downloads> | `git --version` |
| **Flutter SDK** | 3.47.5 (estable) o superior | <https://docs.flutter.dev/get-started/install> | `flutter --version` |
| **Android Studio** (SDK + emulador) | Con Android SDK 36 | <https://developer.android.com/studio> | `flutter doctor` |
| **VS Code** (opcional) | Con extensiones *Flutter* y *Dart* | <https://code.visualstudio.com/> | — |

Verifique que el entorno está listo:

```bash
flutter doctor
```

Debe mostrar ✓ en **Flutter** y en **Android toolchain**. Si pide aceptar licencias de Android:

```bash
flutter doctor --android-licenses
```

---

## 3. Pasos para ejecutar el proyecto

### Paso 1. Clonar el repositorio

Abra una terminal (PowerShell, CMD o la terminal de VS Code) y ejecute:

```bash
git clone https://github.com/Ronal200/wallet_unsaac.git
cd wallet_unsaac
```

### Paso 2. Descargar las dependencias

```bash
flutter pub get
```

Debe terminar sin errores:

<img src="docs/img/image3.png" width="300" alt="Resultado de flutter pub get">

### Paso 3. Iniciar un emulador o conectar un teléfono

**Opción A: emulador Android**
1. Abra Android Studio → **Device Manager**.
2. Cree o inicie un dispositivo virtual (por ejemplo, Pixel).

**Opción B: teléfono Android físico**
1. Active *Opciones de desarrollador* y *Depuración USB*.
2. Conecte el cable USB y acepte el permiso en el teléfono.

Confirme que Flutter detecta el dispositivo:

```bash
flutter devices
```

### Paso 4. Ejecutar la aplicación

```bash
flutter run
```

Si hay varios dispositivos, elija uno con `flutter run -d <id>`.

**Con VS Code:** abra la carpeta `wallet_unsaac`, seleccione el dispositivo en la barra inferior derecha y presione **F5**.

La primera compilación puede tardar varios minutos. Después, la app se abre en la pantalla principal de la billetera.

> **Firebase:** el proyecto usa Firebase (proyecto *Wallet-unsaac*). Si la app no inicia por falta de configuración, ejecute `dart pub global activate flutterfire_cli` y luego `flutterfire configure`, y repita el Paso 4. En esta sesión el saldo usa datos de demostración (`InMemoryWalletRepository`), por lo que no se necesita conexión a Firestore para probar los retos.

---

## 4. Cómo verificar cada reto

### Reto 1: tema persistente

1. En la pantalla principal, pulse el botón de tema para alternar entre **claro → oscuro → sistema**.
2. Deje seleccionado un modo, por ejemplo el claro.
3. **Cierre completamente la app** (quítela de aplicaciones recientes) y vuelva a abrirla.
4. El modo elegido debe conservarse.

| Modo claro elegido | App reabierta con el modo conservado |
|:---:|:---:|
| <img src="docs/img/image10.jpeg" width="200"> | <img src="docs/img/image11.jpeg" width="190"> |

### Reto 2: saldo privado

1. Pulse el **icono del ojo** en la tarjeta de saldo.
2. Los importes (saldo, ingresos, egresos y movimientos) se ocultan.
3. Vuelva a pulsar el ojo y los valores se muestran de nuevo.

| Importes visibles | Importes ocultos |
|:---:|:---:|
| <img src="docs/img/image16.jpeg" width="200"> | <img src="docs/img/image17.jpeg" width="200"> |

### Reto 3: estados de carga, éxito y error

1. Al abrir la app se muestra el indicador **«Cargando saldo...»**.
2. Al terminar, aparecen el saldo, los ingresos, los egresos y los movimientos.
3. Arrastre la pantalla hacia abajo para actualizar los datos (*pull-to-refresh*).
4. Si la consulta falla, se muestra un mensaje de error con el botón **«Reintentar»**. Este caso se verifica con las pruebas automatizadas (ver sección 5).

| Estado de carga | Estado de error con reintento |
|:---:|:---:|
| <img src="docs/img/image19.jpeg" width="200"> | <img src="docs/img/image20.png" width="200"> |

### Reto 4: color semilla configurable

1. En la pantalla principal, use el selector de colores y elija uno distinto.
2. El color activo se marca con un borde y una marca de verificación.
3. Alterne entre modo claro y oscuro: el color elegido se mantiene en ambos.

| Semilla azul en modo claro | Semilla verde en modo oscuro |
|:---:|:---:|
| <img src="docs/img/image23.jpeg" width="200"> | <img src="docs/img/image24.jpeg" width="200"> |

---

## 5. Pruebas automatizadas

Desde la carpeta del proyecto ejecute:

```bash
flutter analyze
flutter test
```

| Comando | Resultado esperado | Evidencia |
|---|---|---|
| `flutter analyze` | `No issues found!` | <img src="docs/img/image4.png" width="380"> |
| `flutter test` | `All tests passed!` | <img src="docs/img/image5.png" width="280"> |

Las pruebas cubren el almacenamiento del tema, el estado de privacidad, los estados del saldo (éxito, fallo y reintento) y el color semilla en los temas claro y oscuro.

---

## 6. Estructura del proyecto

```
wallet_unsaac/
├── lib/
│   ├── core/
│   │   ├── theme/        # ThemeCubit, ThemeState, AppTheme
│   │   └── privacy/      # PrivacyCubit, PrivacyState
│   ├── features/wallet/
│   │   ├── data/         # InMemoryWalletRepository
│   │   ├── domain/       # Entidades y contratos
│   │   └── presentation/ # Cubits, páginas y widgets
│   ├── app.dart
│   └── main.dart
├── test/                 # Pruebas automatizadas
├── docs/                 # Informe (INFORME.md) e imágenes
├── pubspec.yaml
└── README.md
```

---

## 7. Solución de problemas

| Problema | Solución |
|---|---|
| `flutter` no se reconoce como comando | Agregue `flutter/bin` a la variable de entorno `PATH` y reinicie la terminal. |
| `flutter doctor` marca licencias pendientes | Ejecute `flutter doctor --android-licenses` y acepte todas. |
| Errores de dependencias | Ejecute `flutter clean` y luego `flutter pub get`. |
| No aparece ningún dispositivo | Inicie el emulador o reconecte el teléfono y revise `flutter devices`. |
| Versión de Dart o Flutter incompatible | Ejecute `flutter upgrade`. |
| La compilación inicial es muy lenta | Es normal la primera vez; las siguientes ejecuciones son más rápidas. |

---

*Proyecto académico — Escuela Profesional de Ingeniería Informática y de Sistemas, UNSAAC.*
