# Preguntas de Entrevista para Puesto Senior Android

Este documento contiene una recopilación exhaustiva de preguntas típicas en entrevistas para desarrolladores Android Senior, con respuestas detalladas y explicadas.

---

## 1. KOTLIN Y FUNDAMENTOS

### 1.1 ¿Cuál es la diferencia entre `val` y `var`?

**Respuesta:** 
- **`val`**: Declara una variable de solo lectura (inmutable). Una vez asignado un valor, no puede ser reasignado. Es el equivalente a `final` en Java. Sin embargo, el objeto al que apunta puede ser mutable internamente.
- **`var`**: Declara una variable mutable que puede ser reasignada.

```kotlin
val lista = mutableListOf(1, 2, 3)
lista.add(4)  // ✅ Válido - el objeto es mutable
lista = mutableListOf(5)  // ❌ Error - no puedes reasignar val

var nombre = "Juan"
nombre = "Pedro"  // ✅ Válido
```

**Mejor práctica:** Preferir `val` siempre que sea posible para mayor seguridad y código más predecible.

---

### 1.2 Explica las diferencias entre `==` y `===` en Kotlin

**Respuesta:**
- **`==`**: Comparación estructural. Llama internamente a `equals()`. Compara si los valores son equivalentes.
- **`===`**: Comparación referencial. Verifica si ambas referencias apuntan exactamente al mismo objeto en memoria.

```kotlin
val a = "hola"
val b = "hola"
val c = a

println(a == b)   // true - mismo contenido
println(a === b)  // puede ser true o false (String pool)
println(a === c)  // true - misma referencia
```

---

### 1.3 ¿Qué son las coroutines y por qué son preferibles a los Threads para operaciones asíncronas?

**Respuesta:** Las coroutines son un mecanismo de concurrencia ligero que permite escribir código asíncrono de forma secuencial. Ventajas:

1. **Menor overhead**: Miles de coroutines pueden ejecutarse en pocos threads
2. **Código más legible**: Evitan el "callback hell" con `suspend` y `async/await`
3. **Cancelación estructurada**: Se cancelan automáticamente con el scope
4. **Integración con Android**: `viewModelScope` y `lifecycleScope` manejan el ciclo de vida
5. **Menor consumo de memoria**: No crean nuevos threads del sistema operativo

```kotlin
viewModelScope.launch {
    val user = withContext(Dispatchers.IO) { repository.getUser() }
    _uiState.value = UiState.Success(user)
}
```

---

### 1.4 ¿Qué es un `sealed class` y cuándo usarlo?

**Respuesta:** Una `sealed class` es una clase abstracta con un conjunto cerrado de subclases conocidas en tiempo de compilación. Ideal para representar estados o resultados limitados:

```kotlin
sealed class Result<out T> {
    data class Success<T>(val data: T) : Result<T>()
    data class Error(val exception: Exception) : Result<Nothing>()
    object Loading : Result<Nothing>()
}

fun handleResult(result: Result<User>) {
    when (result) {
        is Result.Success -> showUser(result.data)
        is Result.Error -> showError(result.exception)
        Result.Loading -> showProgress()
        // El compilador sabe que está exhaustivo - no necesita else
    }
}
```

**Ventajas:** Exhaustividad en `when`, type-safety, y encapsulación de variantes.

---

### 1.5 Explica qué son los `lateinit` y `by lazy` y sus diferencias

**Respuesta:**

**`lateinit`**: 
- Para propiedades `var` que no pueden ser inicializadas en el constructor
- Solo con tipos no-nullables
- Útil para inyección de dependencias (Dagger/Hilt)
- Puede fallar con `UninitializedPropertyAccessException` si se accede antes de inicializar

**`by lazy`**:
- Para propiedades `val` con inicialización diferida
- Se ejecuta la primera vez que se accede
- Thread-safe por defecto
- Útil para objetos costosos de crear

```kotlin
lateinit var repository: UserRepository  // Inyectado por Hilt

val heavyObject: Database by lazy {
    Database.getInstance(context)
}
```

---

### 1.6 ¿Qué es la diferencia entre `object` y `class` en Kotlin?

**Respuesta:**
- **`class`**: Define un tipo del que se pueden crear múltiples instancias
- **`object`**: Singleton - una única instancia en toda la aplicación. Combina declaración de clase e instancia

```kotlin
object NetworkManager {
    fun makeRequest() { }
}
// Uso: NetworkManager.makeRequest()

// object también se usa para companion objects
class MyClass {
    companion object {
        const val CONSTANT = "value"
    }
}
```

---

### 1.7 ¿Qué son los scope functions (let, run, with, apply, also) y cuándo usar cada uno?

**Respuesta:**

| Función | Objeto de referencia | Retorno | Uso típico |
|---------|---------------------|---------|------------|
| `let` | `it` | Resultado de lambda | Transformaciones, null-safety |
| `run` | `this` | Resultado de lambda | Configuración + computación |
| `with` | `this` | Resultado de lambda | Agrupar llamadas en un objeto |
| `apply` | `this` | El objeto mismo | Configuración de objetos |
| `also` | `it` | El objeto mismo | Efectos secundarios, logging |

```kotlin
val user = user?.let { it.copy(name = "Updated") }.also { log(it) }
val config = Config().apply { timeout = 30; retries = 3 }
```

---

## 2. ARQUITECTURA Y PATRONES

### 2.1 Explica la arquitectura MVVM y sus ventajas

**Respuesta:** Model-View-ViewModel separa la lógica de presentación de la UI:

- **Model**: Datos y lógica de negocio (repositories, data sources)
- **View**: UI (Activities, Fragments, Compose) - observa cambios
- **ViewModel**: Expone datos y estado para la View, sobrevive a rotaciones

**Ventajas:**
- Separación de responsabilidades
- Testabilidad (ViewModel sin dependencias de Android)
- Survive configuration changes
- Integración con LiveData/StateFlow para datos reactivos

---

### 2.2 ¿Qué es el patrón Repository y por qué usarlo?

**Respuesta:** El Repository actúa como fuente única de datos, abstrae la procedencia (API, BD, cache):

```kotlin
class UserRepository(
    private val api: UserApi,
    private val dao: UserDao,
    private val cache: Cache
) {
    suspend fun getUser(id: String): User {
        return cache.get(id) ?: api.getUser(id).also { cache.put(it) }
    }
}
```

**Beneficios:** Código fuente de datos desacoplado, fácil testing con mocks, estrategia cache-first/network-first centralizada.

---

### 2.3 ¿Qué es Clean Architecture y cómo se aplica en Android?

**Respuesta:** Arquitectura en capas concéntricas donde las dependencias apuntan hacia adentro:

1. **Entity**: Objetos de negocio puros
2. **Use Case**: Lógica de negocio específica
3. **Interface Adapters**: ViewModels, Presenters
4. **Frameworks & Drivers**: UI, API, BD

**Principios clave:**
- Dependency Rule: capas internas no conocen las externas
- Inversión de dependencias: interfaces en capas internas
- Independencia de frameworks
- Testabilidad: cada capa testeable por separado

---

### 2.4 ¿Qué es el patrón MVI (Model-View-Intent)?

**Respuesta:** Arquitectura unidireccional donde:
- **Intent**: Representa acciones del usuario
- **Model**: Estado único e inmutable
- **View**: Renderiza el estado

```kotlin
sealed class UiIntent { object Load : UiIntent(); data class Search(val q: String) : UiIntent() }
data class UiState(val users: List<User>, val loading: Boolean, val error: String?)
```

**Ventajas:** Estado predecible, fácil debugging (log de intents), no hay race conditions.

---

## 3. JETPACK Y COMPONENTES ANDROID

### 3.1 ¿Qué es LiveData y cuáles son sus limitaciones?

**Respuesta:** LiveData es un observable que respeta el ciclo de vida. Solo notifica a observadores activos (STARTED/RESUMED).

**Limitaciones:**
- No es ideal para flujos de datos complejos (no hay operadores como en RxJava)
- No hay soporte para backpressure
- Main thread por defecto
- StateFlow/Flow son preferidos en proyectos modernos
- No maneja bien errores en streams

**Cuándo usar:** Proyectos legacy, datos simples que cambian poco.

---

### 3.2 ¿Qué es StateFlow vs Flow vs SharedFlow?

**Respuesta:**

**Flow**: Cold stream - no emite hasta que hay un collector. Cada collector recibe su propia secuencia.

**StateFlow**: Hot stream - siempre tiene un valor, emite el valor actual a nuevos collectors. Replay de 1. Ideal para estado de UI.

**SharedFlow**: Hot stream configurable - replay, buffer. Para eventos.

```kotlin
val uiState: StateFlow<UiState> = _uiState.asStateFlow()
val events: SharedFlow<Event> = _events.asSharedFlow()
```

---

### 3.3 Explica el ciclo de vida de una Activity y sus callbacks

**Respuesta:**
1. `onCreate()` - Inicialización
2. `onStart()` - Visible pero no en foreground
3. `onResume()` - En foreground, interactiva
4. `onPause()` - Parcialmente visible (ej: diálogo)
5. `onStop()` - No visible
6. `onDestroy()` - Destrucción
7. `onRestart()` - De stopped a started

**Config changes:** `onDestroy()` → `onCreate()` (sin `onStop` si es rápido)

---

### 3.4 ¿Qué es un ViewModel y cómo sobrevive a los cambios de configuración?

**Respuesta:** ViewModel almacena datos de UI que sobreviven a rotaciones. Android lo mantiene en un `ViewModelStore` asociado al `Activity`/`Fragment`. Cuando hay rotación, se destruye la Activity pero no el ViewModelStore; se reutiliza el ViewModel existente.

**Importante:** No sobrevive con `finish()` del proceso (ej: usuario presiona back).

---

### 3.5 ¿Qué es el Navigation Component y sus ventajas?

**Respuesta:** Componente para manejar navegación entre destinos (fragments, activities, etc.):

- **NavGraph**: Grafo de navegación declarativo
- **NavController**: Controla la navegación
- **Safe Args**: Type-safe arguments entre destinos
- **Deep Links**: Soporte integrado
- **Transiciones**: Animaciones compartidas

**Ventajas:** Single Activity pattern, back stack consistente, UI de navegación visual.

---

### 3.6 ¿Qué es el WorkManager y cuándo usarlo vs AlarmManager?

**Respuesta:** WorkManager es para trabajo diferido garantizado que debe ejecutarse incluso si la app se cierra.

**WorkManager:** Tareas que pueden esperar (sync, upload, procesamiento). Usa JobScheduler, AlarmManager o GCM según el caso. Sobrevive a reinicios.

**AlarmManager:** Para tareas que requieren tiempo exacto (alarmas, recordatorios). Más control sobre cuándo exactamente se ejecuta.

---

### 3.7 Explica Room y sus componentes principales

**Respuesta:** 
- **@Entity**: Define tablas
- **@Dao**: Data Access Object - métodos con @Query, @Insert, @Update, @Delete
- **@Database**: Clase abstracta que extiende RoomDatabase

**Características:** Compile-time verification de SQL, migraciones, Flow/LiveData para observables, relaciones con @Relation, tipos convertidores.

---

## 4. RENDIMIENTO Y OPTIMIZACIÓN

### 4.1 ¿Cómo optimizarías el tiempo de arranque de una app?

**Respuesta:**
1. **Lazy initialization**: Cargar componentes pesados solo cuando se necesiten
2. **Reducir trabajo en Application.onCreate()**: Mover a background o diferir
3. **Baseline Profiles**: Generar perfiles de inicio para AOT compilation
4. **App Startup library**: Inicializar componentes en paralelo
5. **Evitar bloqueos en main thread**: Todo I/O en background
6. **Reducir tamaño de clases**: ProGuard/R8, eliminación de código no usado

---

### 4.2 ¿Qué causa el ANR (Application Not Responding) y cómo evitarlo?

**Respuesta:** ANR ocurre cuando el main thread está bloqueado >5 segundos (o menos en input).

**Causas comunes:** Operaciones de red en main, lecturas de BD pesadas, operaciones de archivo síncronas, bucles largos.

**Soluciones:**
- Mover trabajo pesado a coroutines/threads
- Usar `StrictMode` en debug
- `Profile GPU Rendering` para identificar jank
- Procesar datos en chunks

---

### 4.3 ¿Qué es el memory leak y cómo detectarlo en Android?

**Respuesta:** Ocurre cuando objetos que ya no se usan son retenidos por referencias, impidiendo el GC.

**Causas comunes en Android:**
- Activity/Fragment retenido por listener (inner class)
- Context de Activity en singleton
- Callbacks no desregistrados

**Detección:** LeakCanary, Android Profiler, Memory Analyzer.

**Solución:** WeakReference, lifecycle-aware components, cancelar suscripciones en onCleared.

---

### 4.4 ¿Qué es el overdraw y cómo reducirlo?

**Respuesta:** Overdraw ocurre cuando se dibuja el mismo píxel múltiples veces. Se visualiza en "Debug GPU overdraw" (azul=malo).

**Soluciones:**
- Eliminar backgrounds innecesarios
- `clipRect` en custom views
- `ViewStub` para layouts pesados no visibles
- `merge` en layouts para reducir jerarquía

---

## 5. SEGURIDAD

### 5.1 ¿Cómo almacenarías datos sensibles?

**Respuesta:**
- **EncryptedSharedPreferences**: Para preferencias pequeñas
- **Android Keystore**: Para claves criptográficas - no se exponen al proceso
- **Never** en SharedPreferences o archivos en claro
- **ProGuard**: Ofuscar strings sensibles en build

---

### 5.2 ¿Qué es el certificate pinning y por qué usarlo?

**Respuesta:** Fijar el certificado o clave pública del servidor en la app para evitar ataques MITM incluso con certificados CA válidos.

**Implementación:** OkHttp CertificatePinner, o Network Security Config.

---

### 5.3 ¿Qué es la seguridad en el tránsito (data in transit)?

**Respuesta:** Datos cifrados durante la transmisión. En Android:
- `networkSecurityConfig` con `android:usesCleartextTraffic="false"`
- TLS 1.2 mínimo
- Certificate pinning para APIs críticas

---

## 6. TESTING

### 6.1 ¿Qué tipos de tests existen en Android?

**Respuesta:**
- **Unit tests**: Lógica pura, JVM, sin Android (JUnit, Mockito)
- **Instrumented tests**: En dispositivo/emulador (AndroidX Test)
- **UI tests**: Espresso, Compose Testing
- **Integration tests**: Múltiples componentes
- **E2E tests**: Flujos completos

---

### 6.2 ¿Cómo testearías un ViewModel?

**Respuesta:** Unit tests en JVM porque ViewModel no depende de Android:

```kotlin
@Test
fun `loadUser updates state`() = runTest {
    coEvery { repository.getUser() } returns user
    viewModel.loadUser()
    assertEquals(UiState.Success(user), viewModel.uiState.value)
}
```

Usar `runTest` para coroutines, MockK o Mockito para mocks.

---

### 6.3 ¿Qué es el testing con Hilt?

**Respuesta:** Usar `@HiltAndroidTest` para tests instrumentados que inyectan dependencias. Crear `@TestInstallIn` modules para reemplazar dependencias reales con fakes en tests.

---

## 7. UI Y COMPOSE

### 7.1 ¿Qué es Jetpack Compose y sus ventajas?

**Respuesta:** Toolkit declarativo de UI para Kotlin. Ventajas:
- Menos código
- Composable functions reutilizables
- State hoisting para lógica clara
- Preview en IDE
- Integración con ViewModel y Flow
- No más XML para UI

---

### 7.2 ¿Qué es el state hoisting en Compose?

**Respuesta:** Patrón donde el estado se eleva al composable padre que puede pasarlo a hijos y recibir callbacks para actualizarlo. El estado vive en el nivel más bajo donde es necesario para múltiples hijos.

---

### 7.3 ¿Qué es la recomposición y cómo optimizarla?

**Respuesta:** Recomposición es cuando Compose re-ejecuta composables cuando su estado cambia.

**Optimización:**
- `remember` para evitar recrear objetos
- `key()` en listas para identificación estable
- `derivedStateOf` para cálculos costosos
- Evitar crear objetos/lambdas en el cuerpo del composable
- `@Stable` en clases de estado

---

## 8. DEPENDENCY INJECTION

### 8.1 ¿Qué es Hilt y cómo funciona?

**Respuesta:** Hilt es DI para Android construido sobre Dagger. Proporciona contenedores por Activity, Fragment, ViewModel, etc.

- `@HiltAndroidApp` en Application
- `@AndroidEntryPoint` en Activity/Fragment
- `@Inject` para constructor injection
- `@Module` y `@Provides` para dependencias
- `@ViewModelInject` o `@HiltViewModel` para ViewModels

---

### 8.2 ¿Qué es un Scope en DI?

**Respuesta:** Define el ciclo de vida de una instancia. En Hilt: `@Singleton` (app), `@ActivityScoped`, `@FragmentScoped`, etc. Una instancia scoped se reutiliza mientras el componente exista.

---

## 9. BUILD Y GRADLE

### 9.1 ¿Qué es el build cache y cómo afecta los builds?

**Respuesta:** Gradle cachea outputs de tasks. Builds incrementales son más rápidos. `--build-cache` habilita cache local. Evitar tasks no determinísticas (timestamps, etc.) para cache hits.

---

### 9.2 ¿Qué es R8/ProGuard y para qué sirve?

**Respuesta:** Shrinking, obfuscation y optimization del bytecode. Reduce tamaño del APK, ofusca nombres de clases/métodos, elimina código muerto. ProGuard es el estándar; R8 es el reemplazo de Google más rápido.

---

### 9.3 ¿Qué son los build flavors y build types?

**Respuesta:**
- **buildTypes**: debug, release - diferentes configuraciones (minify, signing)
- **productFlavors**: Variantes de producto (free, paid; staging, prod)
- Combinación: freeDebug, freeRelease, paidDebug, paidRelease

---

## 10. CONCURRENCIA Y THREADING

### 10.1 ¿Qué es el Main Thread y por qué es importante?

**Respuesta:** El main/UI thread es donde ocurre todo el rendering y manejo de input. Bloquearlo causa ANR y jank. Solo operaciones rápidas (<16ms para 60fps) deben ejecutarse ahí.

---

### 10.2 ¿Qué son los Dispatchers en Kotlin?

**Respuesta:**
- **Dispatchers.Main**: UI thread
- **Dispatchers.IO**: Para I/O (red, disco) - thread pool optimizado
- **Dispatchers.Default**: CPU-intensive work
- **Dispatchers.Unconfined**: No confinado (raro)

---

### 10.3 ¿Qué es un Race Condition y cómo evitarlo?

**Respuesta:** Cuando el resultado depende del orden de ejecución de threads. Soluciones: mutex, synchronized, atomic operations, channels, o diseño con flujo unidireccional (MVI).

---

## 11. NETWORKING

### 11.1 ¿Cómo manejarías la paginación en una lista de red?

**Respuesta:** Paging 3 library con `PagingSource` o `RemoteMediator` para datos locales+remotos. Carga automática al scroll, manejo de loading/error states, integración con RecyclerView o LazyColumn en Compose.

---

### 11.2 ¿Qué es Retrofit y cómo configurarlo con coroutines?

**Respuesta:** Cliente HTTP type-safe. Interfaces con anotaciones @GET, @POST. Con coroutines: funciones `suspend` que retornan directamente el tipo. CallAdapterFactory para coroutines.

---

## 12. PREGUNTAS DE DISEÑO Y SISTEMA

### 12.1 ¿Cómo diseñarías una app offline-first?

**Respuesta:** 
- Local DB (Room) como fuente de verdad
- Sync con servidor en background (WorkManager)
- Conflict resolution strategy
- UI siempre lee de BD local
- Queue de operaciones pendientes cuando offline

---

### 12.2 ¿Cómo implementarías un sistema de notificaciones?

**Respuesta:** Firebase Cloud Messaging para push. NotificationManager para locales. Canales de notificación (Android 8+). Foreground service para notificaciones persistentes. Considerar Doze y restricciones de batería.

---

### 12.3 ¿Qué consideraciones hay para apps que soportan múltiples tamaños de pantalla?

**Respuesta:** 
- Layouts responsivos (ConstraintLayout, Compose)
- Resource qualifiers (sw600dp, layout-land)
- SlidingPaneLayout para tablets
- Navigation con diferentes flujos para phone/tablet
- Window size classes en Compose

---

## 13. PREGUNTAS COMPORTAMENTALES TÉCNICAS

### 13.1 Describe un bug complejo que hayas resuelto

**Estructura de respuesta:** Situación → Problema → Acción (debugging, análisis) → Resultado. Mencionar herramientas (Profiler, LeakCanary, logs).

---

### 13.2 ¿Cómo priorizarías el refactoring de una codebase legacy?

**Respuesta:** Identificar deuda técnica crítica (bugs recurrentes, áreas de cambio frecuente). Empezar por capas más internas (domain). Tests antes de refactor. Incremental, no big bang.

---

### 13.3 ¿Cómo manejarías un desacuerdo técnico con un compañero?

**Respuesta:** Presentar datos (benchmarks, ejemplos). Escuchar argumentos. Si persiste, escalar con tech lead. Documentar decisión y rationale. Post-mortem si la decisión resultó incorrecta.

---

---

## 14. KOTLIN AVANZADO

### 14.1 ¿Qué es la delegación en Kotlin y `by`?

**Respuesta:** Permite implementar interfaces delegando a otro objeto:

```kotlin
class MyClass(delegate: MyInterface) : MyInterface by delegate
```

El compilador genera los métodos que delegan automáticamente. Útil para decorators, composition over inheritance.

---

### 14.2 ¿Qué son las inline functions y cuándo usarlas?

**Respuesta:** `inline` hace que el compilador copie el cuerpo de la función en el sitio de llamada, evitando overhead de lambdas. Útil para funciones que reciben lambdas como parámetros (ej: `map`, `filter`). `reified` solo funciona con inline para preservar type parameters en runtime.

---

### 14.3 ¿Qué es la null safety en Kotlin?

**Respuesta:** El sistema de tipos distingue nullable (`String?`) de non-nullable (`String`). Operadores: `?.` (safe call), `?:` (Elvis), `!!` (assert non-null - evitar), `?.let` para ejecutar si no null.

---

### 14.4 ¿Qué son los extension functions?

**Respuesta:** Agregar funciones a clases existentes sin modificar su código:

```kotlin
fun String.isPalindrome(): Boolean = this == this.reversed()
```

No modifican la clase original, se resuelven estáticamente. Muy usados para DSLs y utilidades.

---

### 14.5 ¿Qué es la destructuring declaration?

**Respuesta:** Descomponer objetos en variables:

```kotlin
val (name, age) = user
val (key, value) = map.entries.first()
```

Requiere `component1()`, `component2()`... o usar `data class` que los genera automáticamente.

---

## 15. ANDROID AVANZADO

### 15.1 ¿Qué es un ContentProvider y cuándo usarlo?

**Respuesta:** Abstracción para compartir datos entre apps. Encapsula datos y define mecanismo de seguridad. Usado por: Contacts, MediaStore, custom data. También base para Search suggestions, FileProvider.

---

### 15.2 ¿Qué es un BroadcastReceiver y sus tipos?

**Respuesta:** Componente que responde a anuncios del sistema. **Manifest-registered**: recibe broadcasts incluso con app cerrada. **Context-registered**: solo mientras el contexto existe. Preferir WorkManager para trabajo diferido en lugar de broadcasts.

---

### 15.3 Explica los diferentes tipos de Services

**Respuesta:**
- **Foreground**: Notificación obligatoria, alta prioridad, no se mata fácilmente
- **Background**: Trabajo que no necesita ser visible (limitado en O+)
- **Bound**: Cliente se conecta, muere cuando no hay clientes
- **Started**: `startService()`, corre independientemente

---

### 15.4 ¿Qué es el Binder y el AIDL?

**Respuesta:** Binder es el mecanismo IPC de Android. AIDL (Android Interface Definition Language) define interfaces para comunicación entre procesos. Usado para bound services que permiten a otras apps conectarse.

---

### 15.5 ¿Qué son los Parcelable y Serializable?

**Respuesta:** Mecanismos para pasar objetos entre componentes (Intent, Bundle). **Parcelable**: más rápido, nativo de Android. **Serializable**: estándar Java, más lento. En Kotlin: `@Parcelize` genera Parcelable automáticamente.

---

## 16. RECYCLERVIEW Y LISTAS

### 16.1 ¿Qué es ViewHolder y por qué existe?

**Respuesta:** Patrón que cachea referencias a vistas de un item para evitar `findViewById` repetido. RecyclerView recicla ViewHolders al hacer scroll - reutiliza la vista pero actualiza el contenido. Mejora performance dramáticamente.

---

### 16.2 ¿Qué son DiffUtil y ListAdapter?

**Respuesta:** DiffUtil calcula la diferencia entre dos listas y genera operaciones de actualización óptimas (add, remove, move). ListAdapter lo usa internamente - solo hay que implementar `DiffUtil.ItemCallback`. Animaciones automáticas, menos `notifyDataSetChanged()`.

---

### 16.3 ¿Qué tipos de LayoutManager existen?

**Respuesta:** LinearLayoutManager (vertical/horizontal), GridLayoutManager, StaggeredGridLayoutManager. Custom LayoutManager para layouts especiales (carousel, etc.).

---

## 17. FRAGMENTS

### 17.1 ¿Cuál es el ciclo de vida de un Fragment?

**Respuesta:** `onAttach` → `onCreate` → `onCreateView` → `onViewCreated` → `onStart` → `onResume` → `onPause` → `onStop` → `onDestroyView` → `onDestroy` → `onDetach`. Importante: entre `onDestroyView` y `onDestroy` la vista ya no existe pero el Fragment sí.

---

### 17.2 ¿Fragment vs Activity? ¿Cuándo usar cada uno?

**Respuesta:** Activity: pantalla completa, punto de entrada. Fragment: sección reutilizable dentro de Activity. Con Navigation Component, patrón recomendado es Single Activity con múltiples Fragments. Fragments permiten composición, back stack flexible, compartir UI entre tablets/phones.

---

### 17.3 ¿Qué es setRetainInstance y por qué está deprecado?

**Respuesta:** Mantenía el Fragment a través de config changes sin recrear. Deprecado porque ViewModel cumple ese rol mejor y de forma más limpia. ViewModel es la solución moderna.

---

## 18. MATERIAL DESIGN Y UX

### 18.1 ¿Qué componentes de Material Design 3 usas comúnmente?

**Respuesta:** Material3 (Material You): dynamic color, componentes como Button, TextField, Card, BottomSheet, Snackbar, FAB, NavigationBar, Chips. Theming con color schemes generados desde una semilla.

---

### 18.2 ¿Qué es la accesibilidad en Android?

**Respuesta:** contentDescription para imágenes, TalkBack support, tamaño mínimo de touch targets (48dp), contraste de colores, labels para formularios. `AccessibilityNodeInfo`, `AccessibilityService` para custom.

---

## 19. KOTLIN FLOW Y REACTIVIDAD

### 19.1 ¿Qué es un Cold vs Hot stream?

**Respuesta:** **Cold**: Flow - cada collector inicia la ejecución desde el inicio. Como un CD - cada quien escucha desde el principio. **Hot**: StateFlow, SharedFlow - emiten independientemente de collectors. Como radio - transmite aunque nadie escuche.

---

### 19.2 ¿Qué operadores de Flow son más útiles?

**Respuesta:** `map`, `filter`, `flatMapConcat`, `catch`, `onStart`, `onCompletion`, `combine`, `zip`, `flowOn`, `distinctUntilChanged`. Para UI: `stateIn`, `shareIn` para convertir a StateFlow/SharedFlow.

---

### 19.3 ¿Cómo manejar errores en Flow?

**Respuesta:** `catch` operator para capturar excepciones en el upstream. Retornar valor por defecto o re-lanzar. `Result` wrapper. En ViewModel: `catch` + emitir estado de error en el StateFlow.

---

## 20. DAGGER/HILT AVANZADO

### 20.1 ¿Qué es un @Binds vs @Provides?

**Respuesta:** `@Binds`: para interfaces - método abstracto que retorna la implementación. Más eficiente. `@Provides`: para cuando no controlas la construcción (librerías externas, objetos que necesitan parámetros).

---

### 20.2 ¿Qué es @EntryPoint?

**Respuesta:** Para obtener dependencias en clases que no pueden ser @AndroidEntryPoint (ej: BroadcastReceiver, Service). Hilt genera una interfaz que permite obtener dependencias manualmente.

---

### 20.3 ¿Cómo inyectar en una clase que no es de Android?

**Respuesta:** Constructor injection si Hilt puede instanciarla. Si no: `@EntryPoint` + `EntryPointAccessors.fromApplication()`. O pasar dependencias manualmente desde un componente que sí tenga inyección.

---

## 21. CI/CD Y DEVOPS

### 21.1 ¿Qué pipelines usas para Android?

**Respuesta:** GitHub Actions, GitLab CI, Jenkins, Bitrise, Fastlane. Típico: lint → unit tests → build → instrumented tests → deploy to Play Store/internal testing.

---

### 21.2 ¿Qué es Fastlane?

**Respuesta:** Herramienta para automatizar releases: screenshots, metadata, build, upload a Play Store/TestFlight. Lanes para diferentes flujos (beta, production). Integración con CI.

---

### 21.3 ¿Cómo manejarías versionado de una app?

**Respuesta:** `versionCode` (entero, siempre creciente para Play Store) y `versionName` (string legible, semver recomendado). Automatizar incremento en CI. Flavor-specific versions si aplica.

---

## 22. PLAY STORE Y DISTRIBUCIÓN

### 22.1 ¿Qué es App Bundle y por qué usarlo?

**Respuesta:** Formato de publicación (aab) que permite Google Play generar APKs optimizados por dispositivo. Solo se descarga lo necesario (idioma, densidad, ABI). Reduce tamaño de descarga ~35% vs APK universal.

---

### 22.2 ¿Qué es la Play App Signing?

**Respuesta:** Google guarda tu app signing key. Tú firmas con upload key. Beneficios: recuperación de keys, optimización de firmas. Requerido para nuevos apps desde 2021.

---

### 22.3 ¿Qué son los track de publicación?

**Respuesta:** Internal testing (rápido), Closed testing (testers específicos), Open testing (cualquiera), Production. Cada uno puede tener diferente versión. Staged rollouts para producción.

---

## 23. DEBUGGING Y HERRAMIENTAS

### 23.1 ¿Qué herramientas del Android Studio Profiler usas?

**Respuesta:** **CPU**: traces para identificar métodos lentos. **Memory**: heap dumps, allocation tracking. **Network**: requests, timing. **Energy**: consumo de batería por componente. **Database**: queries de Room.

---

### 23.2 ¿Qué es StrictMode y para qué sirve?

**Respuesta:** Detecta operaciones incorrectas en el thread principal (disk read, network) y otras violaciones. Se activa en desarrollo, penaliza con logs o crashes. Ayuda a encontrar problemas antes de release.

---

### 23.3 ¿Cómo debuggear un crash en producción?

**Respuesta:** Crashlytics/Firebase Crashlytics para reportes. ProGuard mapping files para deobfuscate stack traces. Logs con niveles (solo error en prod). Reproducir con misma versión, dispositivo, pasos.

---

## 24. PREGUNTAS DE CÓDIGO (Conceptuales)

### 24.1 ¿Qué imprime este código y por qué?

```kotlin
fun main() {
    var x = 1
    val lambda = { x++ }
    lambda()
    lambda()
    println(x)
}
```

**Respuesta:** Imprime 3. La lambda captura `x` por referencia (closure). Cada llamada incrementa el mismo `x`.

---

### 24.2 ¿Cuál es el problema con este código?

```kotlin
class MyFragment : Fragment() {
    val adapter = MyAdapter(viewModel.data)
}
```

**Respuesta:** `viewModel` puede no estar inicializado cuando se crea el adapter. Además, `data` podría ser un Flow/LiveData - el adapter no se actualizaría. Usar `viewLifecycleOwner` para observar, o crear adapter en `onViewCreated` con datos observables.

---

### 24.3 ¿Por qué este código puede causar memory leak?

```kotlin
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        lifecycleScope.launch {
            delay(10000)
            updateUI()  // Activity puede estar destruida
        }
    }
}
```

**Respuesta:** La coroutine en `lifecycleScope` se cancela cuando la Activity se destruye, así que en realidad está bien. Pero si fuera `GlobalScope.launch`, la coroutine sobreviviría y `updateUI` accedería a Activity destruida = leak. Siempre usar scope con ciclo de vida.

---

## 25. PREGUNTAS ABIERTAS

### 25.1 ¿Qué libros o recursos recomendarías a un desarrollador Android?

**Respuesta:** Documentación oficial de Android, Android Developers blog, Kotlin docs. Libros: "Android Programming" Big Nerd Ranch. Cursos: Android Basics, Advanced Android (Google). Comunidad: Android Dev Reddit, Kotlin Slack.

---

### 25.2 ¿Cómo te mantienes actualizado con Android?

**Respuesta:** Android Developers blog, release notes de Android, Kotlin releases, conferencias (Android Dev Summit), Twitter/X de Android engineers, podcasts (Android Developers Backstage).

---

### 25.3 ¿Cuál ha sido tu mayor logro técnico en Android?

**Estructura:** Proyecto específico, problema que resolviste, impacto medible (performance, reducción de crashes, adopción). Mostrar pensamiento de arquitectura y liderazgo técnico.

---

*Documento creado para preparación de entrevistas Android Senior. ¡Buena suerte!*
