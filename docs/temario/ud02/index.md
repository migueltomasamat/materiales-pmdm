---
hide:
  - navigation
---

# UD2 · Desarrollo de apps con Compose, redes y Room

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA2](../../guia/resultados-aprendizaje/ra2.md)** (*Desarrolla aplicaciones para dispositivos móviles analizando y empleando las tecnologías y librerías específicas*, **25 %** del módulo) cubriendo `CE2a`–`CE2i`. Construirás aplicaciones Android completas en **Kotlin + Jetpack Compose** con arquitectura **MVVM**, controles y diálogos Material 3, comunicaciones **HTTPS**, Bluetooth/BLE, mensajería, persistencia local con **Room**, pruebas en emulador y despliegue en dispositivo físico.

---

## 1. Arquitectura MVVM y UI declarativa con Jetpack Compose (`CE2a`, `CE2b`)

<iframe class="anatomy-embed" src="../../assets/ud02/estado-ui-compose-mvvm.html" loading="lazy"></iframe>

```kotlin
// ViewModel reactivo con StateFlow y corrutinas en Dispatchers.IO
class CatalogoViewModel(private val repo: ProductoRepository) : ViewModel() {
    val uiState: StateFlow<CatalogoUiState> = repo.observarProductos()
        .map { CatalogoUiState.Exito(it) as CatalogoUiState }
        .catch { emit(CatalogoUiState.Error(it.message ?: "Error desconocido")) }
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), CatalogoUiState.Cargando)

    fun sincronizar() {
        viewModelScope.launch { repo.sincronizarDesdeApi() }
    }
}
```

- **Controles, menús y alertas Material 3 (`CE2b`):** `Scaffold`, `TopAppBar`, `NavigationBar`, `DropdownMenu`, `AlertDialog`, `SnackbarHost`, `LazyColumn` y `NavHost` para navegación multipantalla.

---

## 2. Red HTTPS, inalámbrico, mensajería y persistencia Room (`CE2c`, `CE2d`, `CE2e`, `CE2f`)

<iframe class="anatomy-embed" src="../../assets/ud02/red-https-ble-room.html" loading="lazy"></iframe>

| Capacidad | Librería / API Android moderna | Clave de seguridad y rendimiento |
| :--- | :--- | :--- |
| **HTTP / HTTPS REST (`CE2e`)** | **Retrofit 2** o **Ktor Client** + `kotlinx.serialization` | Tráfico cifrado TLS 1.3 (`usesCleartextTraffic="false"`), ejecutado en `Dispatchers.IO` |
| **Persistencia local (`CE2f`)** | **Room** (SQLite tipado + `Flow`) y **DataStore** | Arquitectura *offline-first* y migraciones de esquema verificadas |
| **Inalámbrico (`CE2c`)** | `BluetoothManager` / `BluetoothLeScanner` (BLE) · `WifiP2pManager` | Permisos granulares `BLUETOOTH_SCAN` / `BLUETOOTH_CONNECT` en Android 12+ |
| **Mensajería (`CE2d`)** | `Intent.ACTION_SEND` + `FileProvider` · notificaciones / FCM | Compartir texto e imágenes sin pedir permisos peligrosos innecesarios |

---

## 3. Pruebas en emulador, empaquetado real y documentación (`CE2g`, `CE2h`, `CE2i`)

- **Pruebas UI e interacción (`CE2g`):** `createComposeRule()` verifica clics, validación de formularios, rotación y estados de error en el emulador AVD.
- **Empaquetado y despliegue real (`CE2h`):** generación de APK/AAB firmado (`Build → Generate Signed App Bundle / APK`) e instalación en terminal Android físico (`adb install -r`).
- **Documentación técnica (`CE2i`):** `README.md` con arquitectura de paquetes, permisos requeridos, diagrama de pantallas, instrucciones de compilación y capturas en dispositivo real.

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD2](../../ejercicios/ud02.md)
  - [Ejercicio 1 · App MVVM con Jetpack Compose, navegación, menús y alertas](../../ejercicios/ud02.md#ej1-arquitectura-mvvm-compose-ui) (`CE2a`, `CE2b`)
  - [Ejercicio 2 · Consumo de API HTTPS (Retrofit/Ktor), BLE y compartición multimedia](../../ejercicios/ud02.md#ej2-red-https-ble-mensajeria) (`CE2c`, `CE2d`, `CE2e`)
  - [Ejercicio 3 · Persistencia offline-first con Room + Flow y Preferences DataStore](../../ejercicios/ud02.md#ej3-persistencia-room-offline) (`CE2f`)
  - [Ejercicio 4 · Pruebas UI en emulador, despliegue APK en móvil real y documentación](../../ejercicios/ud02.md#ej4-pruebas-emulador-despliegue-doc) (`CE2g`, `CE2h`, `CE2i`)
- **Manual complementario:** [Android Studio, SDK, AVD y despliegue por ADB](../../recursos/manuales/android-studio-avd-adb.md)
- **Vídeo recomendado:** [UD2 · Desarrollo de apps con Compose, redes y Room](../../recursos/videos.md#ud2-apps-compose-room)
