# Diseño, Modelado Formal e Implementación Web de un Sistema Operativo Modular bajo Arquitectura Microkernel/Minikernel

**Autores:** Brayan Estiven Aguirre Aristizabal (20231020156), Juan David Cardozo Trujillo (20231020155), Josep Emanuel Leon Joya (20231020160), Sara Sofia Castro Quiroga (20231020212)  
**Docente:** Gerals Breek Fuenmayor Rivadeneira  
**Institución:** Universidad Distrital Francisco José de Caldas, Facultad de Ingeniería, Proyecto Curricular de Ingeniería de Sistemas, Bogotá D.C., Colombia (2026)  
**Asignatura:** Sistemas Operativos — Evaluación Práctica Integradora (30%)  
**Estándar de Documentación:** Norma Técnica IEEE (*Institute of Electrical and Electronics Engineers*)

---

## *Abstract*
This technical report documents the architectural specification, formal software engineering modeling, and interactive web simulation of an educational Operating System structured around a **Microkernel / Minikernel** design. Rather than placing process scheduling, memory allocation, file systems, device drivers, and access control inside a single privileged address space, the `Kernel` restricts itself to master clock stepping with explicit context-switch overhead ($T_{cs}$), prioritized interrupt vectoring (`InterruptController`), and an immutable message-passing bus (`IPCBus` / `IPCMessage`). Five user-space servers (`ProcessManager`, `MemoryManager`, `FileManager`, `DeviceDriver`, and `SecurityController`) communicate exclusively through `Kernel.sendIPC()`, alongside a dedicated `UI_MONITOR` endpoint for read-only telemetry. This final report reconciles the conceptual baseline from the First Delivery (`PRIMERA_ENTREGA_SO`, originally scoped at 41 functional requirements, 14 non-functional requirements, and 12 use cases) with the live ES6 codebase, the relational schema (`ModeloER/minikernel_esquema.dbml`), and the automated verification suite (`tests/verify_minikernel.js`), which passes across 74 dispatched IPC messages, 4 chained audit entries, and 100 verified DOM identifiers.

**Palabras Clave (*Index Terms*)—** *Microkernel, Minikernel, Inter-Process Communication (IPC), Process Control Block (PCB), Banker's Algorithm, Memory Fragmentation, FAT, Inodes, Disk Arm Scheduling, Direct Memory Access (DMA), Access Control List (ACL), CRC-32, fsck.*

---

## I. INTRODUCCIÓN Y ARQUITECTURA MANDATORIA MICROKERNEL

Cuando un controlador de disco intenta escribir por DMA sobre la dirección física de un proceso que ya no existe (por ejemplo, el PID `4242` en una prueba de inyección de fallas), el sistema operativo revela de inmediato si su arquitectura es modular o si funciona como un monolito encubierto. En esta implementación, `DeviceDriver` no puede leer la tabla de particiones de `MemoryManager` ni escribir en la bitácora de `SecurityController` mediante una referencia directa en memoria: debe enviar `MEM_QUERY_REGION` a través de `Kernel.sendIPC()`, recibir `null`, abortar la transferencia con `DMA_MEM_FAULT`, disparar la interrupción `IRQ_DMA_FAULT` hacia `InterruptController` y dejar que la rutina ISR notifique a `SECURITY_SERVER` con `SEC_REPORT_DMA_FAULT`. Si algún módulo omite registrar su endpoint o rompe el contrato del payload, el fallo queda expuesto en la traza del bus en lugar de corromper silenciosamente otro subsistema.

Ese límite resultó determinante durante la integración de las ramas paralelas del equipo (`sofia` y `main`, commit `4217697`). Mientras un frente ampliaba `FileManager` con inodos, permisos `rwx` y verificación `fsck()`, otro frente reescribía `DeviceDriver` con direccionamiento LBA/CHS, sumas de comprobación `crc32` por sector y sockets con fragmentación por `MTU`, y un tercero migraba la interfaz a un tema oscuro basado en GNOME/Libadwaita (`styles/main.css`). La razón por la que esos cambios convergieron sin reescribir el núcleo fue que el contrato de `IPCMessage`, fundamentado en el principio de mínimo privilegio de Liedtke [3] y la separación entre mecanismo y política descrita por Tanenbaum y Bos [1], obligó a negociar cada frontera de forma explícita: `FileManager` adaptó sus lecturas y escrituras al protocolo `logicalBlock` / `blockSizeBytes` / `byteCount` / `data`, y `MemoryManager` pasó a publicar reportes de solo lectura (`IPC_MEM_STATUS_REPORT`) hacia el endpoint `UI_MONITOR`.

No se trata de un microkernel sobre silicio ni pretende serlo. Se ejecuta en un único hilo de JavaScript ES6 dentro del navegador, lo cual impone concesiones técnicas concretas: `Kernel.sendIPC()` despacha de manera síncrona dentro del turno de evento en lugar de conmutar pilas de hardware en `Ring 0`/`Ring 3`, y la inmutabilidad de `SecurityAuditLog` o `FragmentationReport` depende de `Object.freeze()` antes que de una MMU física. Dentro de esas restricciones, el aislamiento entre servidores se sostiene sin excepciones.

### A. Aislamiento de Servidores e Intercambio de Mensajes (IPC)

Ningún servidor importa ni referencia directamente a otro servidor. Toda interacción atraviesa `IPCBus` bajo la mediación previa de `SecurityController`:

```mermaid
flowchart LR
    subgraph UserSpace ["Espacio de Usuario (Servidores Desacoplados)"]
        PS["Servidor de Procesos\n(ProcessManager / PCB)"]
        MM["Servidor de Memoria\n(MemoryManager)"]
        FS["Servidor de Archivos\n(FileManager: FAT / Inodos / fsck)"]
        IO["Servidor de E/S y Red\n(DeviceDriver / DMA / Sockets)"]
        SEC["Servidor de Seguridad\n(SecurityController / ACL)"]
        UI["Monitor de Telemetría\n(UI_MONITOR / AppController)"]
    end

    subgraph KernelSpace ["Espacio Privilegiado (Minikernel Core)"]
        K["Kernel Core\n(SystemClock + Context Switch T_cs + cpuTimeline)"]
        IPC["Bus Central IPC\n(IPCBus / IPCMessage)"]
        IRQ["Controlador de Interrupciones\n(InterruptController / IVT)"]
    end

    PS <-->|"IPCMessage"| IPC
    MM <-->|"IPCMessage"| IPC
    FS <-->|"IPCMessage"| IPC
    IO <-->|"IPCMessage / MEM_QUERY_REGION"| IPC
    SEC <-->|"Hook ACL / SEC_REPORT_DMA_FAULT"| IPC
    MM -->|"IPC_MEM_STATUS_REPORT"| UI
    IO -.->|"IRQ_DMA_DONE / IRQ_DMA_FAULT / IRQ_DISK_ERROR"| IRQ
    MM -.->|"TRAP_SIGSEGV"| IRQ
    IRQ --> K
    K <--> IPC
```

---

## II. INGENIERÍA DE REQUERIMIENTOS (FUNCIONALES Y NO FUNCIONALES)

La Tabla I recoge los **30 Requerimientos Funcionales (`RF-01` a `RF-30`)** verificados contra la implementación actual en `src/` y `tests/verify_minikernel.js`.

### A. Matriz de Requerimientos Funcionales (`RF-01` a `RF-30`)

| Código | Módulo | Nombre del Requerimiento | Entrada | Procesamiento | Salida | Restricción de Arquitectura Minikernel |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **RF-01** | Core / IPC | Reloj Maestro del Sistema (`SystemClock`) | Frecuencia $\Delta t \in [80, 3000]\text{ ms}$, comandos `START`, `PAUSE`, `STEP`, `RESET`. | Incrementa atómicamente `currentTick`, dispara el ciclo maestro del núcleo y registra `cpuTimeline` (ventana deslizante de 400 ticks). | Pulso `currentTick` actualizado, traza de Gantt y telemetría emitida a la UI. | El reloj maestro reside exclusivamente en `Kernel`; los servidores no poseen temporizadores propios. |
| **RF-02** | Core / IPC | Overhead de Cambio de Contexto ($T_{cs}$) | Parámetro configurable $T_{cs} \in [0, 10]$ ticks, `PCB` saliente y `PCB` entrante. | Durante $T_{cs}$ ticks coloca la CPU en `CONTEXT_SWITCHING` (`PSW = KERNEL_CS`), guarda registros (`PC`, `SP`, `Acc`) y restaura los del entrante. | Contabilización exacta de ticks de overhead en `cpuTimeline` (`cs = true`) y restauración de registros. | El núcleo solo conmuta registros; la selección del siguiente `PID` proviene de `PROCESS_SERVER`. |
| **RF-03** | Core / IPC | Enrutamiento en el Bus IPC (`IPCBus`) | Instancia `IPCMessage` (`id`, `tick`, `sender`, `receiver`, `action`, `payload`, `status`, `authContext`). | Valida el endpoint receptor (incluyendo `UI_MONITOR`), ejecuta el hook ACL, entrega el mensaje al handler destino y guarda el historial. | `IPCMessage` con estado `SUCCESS` o `REJECTED` y traza en vivo en el monitor IPC. | Prohibido el acoplamiento directo entre clases de servidores; 100% del tráfico pasa por `IPCBus`. |
| **RF-04** | Core / IPC | Despacho de Llamadas al Sistema (`SyscallDispatcher`) | Código de syscall (`SYS_FORK`, `SYS_ALLOC`, `SYS_FREE`, `SYS_READ_FILE`, `SYS_IO_DISK_REQ`, `SYS_NET_BIND`, etc.). | Traduce la petición en un `IPCMessage` dirigido al servidor competente con el contexto de sesión vigente. | Resultado de la operación o código de error (`-EINVAL`, `-ECONNREFUSED`, etc.) devuelto al emisor. | El despachador en el núcleo no implementa lógica de archivos, memoria, red ni E/S. |
| **RF-05** | Core / IPC | Vectorización de Interrupciones (`InterruptController`) | Solicitud `InterruptRequest` (`irqCode`, `type`, `priority`, `targetPid`, `data`). | Encola por prioridad (`TRAP_SIGSEGV`, `IRQ_DMA_DONE`, `IRQ_DMA_FAULT`, `IRQ_NET_RX`, `IRQ_NET_TX_READY`, `IRQ_DISK_ERROR`) y despacha la ISR en `ivt`. | Despacho de ISR, despertar `IPC_IO_WAKEUP`, confirmación `IPC_IO_COMPLETED` o reporte `SEC_REPORT_DMA_FAULT`. | Las rutinas ISR en el núcleo son mínimas (*Top-Half*) y delegan el manejo a los servidores vía IPC. |
| **RF-06** | Core / IPC | Mediación Pre-Despacho ACL en Bus IPC | `IPCMessage` en tránsito con `authContext` (`userId`, `username`, `role`). | Antes de entregar el mensaje al servidor destino, consulta `SecurityController.validateIPCMessage(msg)`. | Autorización (`ACCEPTED`) o rechazo inmediato (`REJECTED`) con entrada en `SecurityAuditLog`. | Implementa el patrón *Reference Monitor* desacoplado entre `IPCBus` y `SecurityController`. |
| **RF-07** | 2.1 Procesos | Creación de Aplicaciones y Procesos (`SYS_FORK`) | Nombre de app, tipo (`COMPILED` / `INTERPRETED`), prioridad, ráfaga CPU ($T_{burst}$), memoria requerida ($M_{req}$ KB). | Solicita reserva de RAM a `MEMORY_SERVER` vía IPC; si tiene éxito, instancia `PCB` con `PID` único en estado `READY`. | Objeto `PCB` insertado en `Ready Queue` y vinculado a su partición RAM. | Si `MEMORY_SERVER` rechaza la reserva, `PROCESS_SERVER` aborta la admisión sin corromper las colas. |
| **RF-08** | 2.1 Procesos | Estructura Dinámica del `PCB` y Registros CPU | Pulso de ejecución de CPU sobre el proceso activo. | Actualiza dinámicamente `PID`, `state`, registros simulados (`PC`, `SP`, `Acc`), `priority`, `cpuTimeUsed`, `remainingTime`, `waitingTime` y punteros a memoria (`baseAddress`, `limitAddress`). | Tarjeta, diagrama de Gantt e inspector de `PCB` actualizados en tiempo real. | El `PCB` almacena los punteros `baseAddress` y `limitAddress` otorgados por `MemoryManager`. |
| **RF-09** | 2.1 Procesos | Planificación de CPU Parametrizable (`RR`, `Prioridades`, `SJF/SRTF`) | Algoritmo seleccionado (`RR` con Quantum $Q$, `PRIORITY_PREEMPTIVE`, `SRTF`) y cola de listos. | Evalúa en cada tick: en `RR` rota por expiración de Quantum $Q$; en `PRIORITY_PREEMPTIVE` expropia ante menor valor numérico; en `SRTF` expropia ante menor ráfaga restante ($T_r$). | Decisión de despacho o expropiación (`contextSwitchRequired`) enviada al `Kernel`. | La política algorítmica reside en `ProcessManager` y el mecanismo de cambio de contexto en `Kernel`. |
| **RF-10** | 2.1 Procesos | Transiciones y Visualización de Colas en Tiempo Real | Eventos de admisión, despacho, bloqueo (`PROC_BLOCK_IO` / semáforo), despertar por IRQ y terminación. | Mueve dinámicamente cada `PCB` entre `Ready Queue`, `Running (CPU)`, `Blocked Queue` y `Terminated`. | Representación gráfica instantánea de las colas y su línea temporal en la UI. | Al terminar (`remainingTime == 0`), emite automáticamente `SYS_FREE` al `MEMORY_SERVER` vía IPC. |
| **RF-11** | 2.1 Procesos | Sincronización mediante Semáforos y Mutex | Operación `WAIT` ($P$) o `SIGNAL` ($V$) sobre un `Semaphore` (`MUTEX_PRINTER`, `SEM_DB_POOL`) y `PID`. | En `WAIT` decrementa contador y bloquea al proceso si es $<0$; en `SIGNAL` incrementa y despierta en orden FIFO al primer proceso en espera. | Estado del semáforo (`value`, `holderPid`, `waitingPids`) y transición de cola del proceso. | Canalizado como llamada `SYS_SEM_OP` a través del bus IPC del Microkernel. |
| **RF-12** | 2.1 Procesos | Prevención de Interbloqueos con Algoritmo del Banquero | Matrices `Allocation`, `Max`, vector `Available`, solicitud `Request` de un proceso $P_i$. | Calcula $Need = Max - Allocation$, valida $Request \le Need$ y $Request \le Available$, simula asignación provisoria y busca secuencia segura $\langle P_{s_1}, \dots, P_{s_n} \rangle$. | Veredicto `SAFE` (con secuencia segura) o `UNSAFE` (rollback preventivo), además de liberación `BANKER_RELEASE`. | Impide interbloqueos antes de comprometer recursos compartidos entre procesos. |
| **RF-13** | 2.1 Procesos | Métricas de Rendimiento y Overhead de Conmutación | Historial `cpuTimeline`, ticks en `CONTEXT_SWITCHING` y tiempos de espera ($W_t$). | Calcula el tiempo de espera acumulado por proceso y los ticks invertidos en cambios de contexto ($T_{cs}$). | Indicadores en tiempo real de conmutaciones de CPU y ticks de penalización. | Coherencia exacta entre el parámetro $T_{cs}$ del `Kernel` y las pausas de conmutación en CPU. |
| **RF-14** | 2.2 Memoria | Esquema de Memoria Estática (Particiones Fijas) | Selección de modo `STATIC_FIXED` y solicitud $(PID, M_{req})$. | Administra particiones fijas (`128, 256, 128, 256, 128 KB` + `128 KB` Kernel); bloquea cambio de esquema (`ERR_SCHEME_CHANGE_BLOCKED`) si hay procesos ocupando RAM. | Partición fija asignada y cálculo de su fragmentación interna ($S_{part} - M_{req}$). | Gestionado por `MemoryManager` tras recibir `SYS_ALLOC` vía IPC y verificado por `verifyInvariants()`. |
| **RF-15** | 2.2 Memoria | Esquema de Memoria Dinámica (`First-Fit`, `Best-Fit`, `Worst-Fit`) | Selección de modo `DYNAMIC_VARIABLE`, algoritmo y solicitud $(PID, M_{req})$. | Selecciona el hueco libre según la política activa, divide el bloque (*Splitting*) ajustándolo a $M_{req}$ y fusiona huecos libres adyacentes (*Coalescing*) al liberar. | Mapa dinámico de bloques RAM actualizado, consulta `MEM_QUERY_REGION` para DMA y publicación `IPC_MEM_STATUS_REPORT`. | En modo dinámico las particiones se crean del tamaño exacto solicitado (`FI = 0 KB`). |
| **RF-16** | 2.2 Memoria | Análisis Matemático y Gráfico de Fragmentación Interna y Externa | Mapa actual de particiones ocupadas y libres en `MemoryManager`. | Calcula $FI = \sum (S_i - M_{req,i})$, $FE = \max(0, M_{free} - M_{max\_hole})$ y evalúa `hasCriticalExternalFragmentation` frente a `lastFailedReqKB`. | Objeto inmutable `FragmentationReport` emitido vía `IPC_MEM_STATUS_REPORT` hacia `UI_MONITOR`. | Distingue rigurosamente entre Fragmentación Interna y Externa en ambos esquemas. |
| **RF-17** | 2.3 Archivos | Estructura Jerárquica de Directorios y Metadatos (`FSNode`) | Ruta (`/`, `/bin`, `/etc`, `/home`, `/pub`), propietario, permisos `rwx` / octales y contenido. | Mantiene el árbol `FSNode`, rechaza nombres reservados (`.` / `..`) y valida consistencia árbol-tablas mediante `fsck()`. | Árbol interactivo de directorios y panel de metadatos en la interfaz web. | Ningún proceso muta nodos directamente; toda operación se solicita a `FS_SERVER` vía IPC. |
| **RF-18** | 2.3 Archivos | Formateo Parametrizable del Sistema de Archivos (`FAT` vs. `Inodos`) | Tipo de formato (`FAT` o `INODES`) y tamaño de bloque/cluster (`512 B`, `1024 B`, `4096 B`). | Reinicializa `fatTable` o `inodeTable` y recrea el árbol base; al restaurar snapshots normaliza formatos previos y ejecuta `fsck()` antes de montar. | Volumen formateado y visualización inmediata de la tabla FAT o tabla de Inodos. | Requiere rol `ROOT` validado por `SecurityController` antes de permitir `SYS_FORMAT_FS`. |
| **RF-19** | 2.3 Archivos | Operaciones CRUD de Archivos y Directorios | Operaciones `SYS_CREATE_NODE`, `SYS_READ_FILE`, `SYS_WRITE_FILE`, `SYS_RENAME_NODE`, `SYS_DELETE_NODE`. | Asigna o libera bloques según el tamaño en bytes y emite peticiones físicas al `IO_SERVER` usando el protocolo `logicalBlock` / `blockSizeBytes` / `byteCount` / `data`. | Actualización en vivo del explorador, visor de contenido y mapa de bloques. | Cada lectura/escritura genera una solicitud `SYS_IO_DISK_REQ` hacia `DeviceDriver`. |
| **RF-20** | 2.4 E/S | Parametrización Geométrica de Disco (`DiskGeometry`) | Cilindros, pistas por cilindro, sectores por pista, tamaño de sector y RPM. | Modela la geometría física con conversión biyectiva `lbaToCHS()` / `chsToLBA()`, valida rangos (`-EINVAL` + `IRQ_DISK_ERROR`) y descarta `sectorTable` si cambia la geometría. | Configuración geométrica activa y tabla de sectores con `checksum_crc32` en `DeviceDriver`. | Encapsulado en `IO_SERVER`; el resto del sistema opera con bloques lógicos o rutas. |
| **RF-21** | 2.4 E/S | Planificación de Brazo de Disco (`FCFS`, `SSTF`, `SCAN`, `C-SCAN`) | Cola de peticiones (`requestQueue`), cilindro actual, dirección (`UP`/`DOWN`) y algoritmo. | Ordena y atiende según **FCFS**, **SSTF**, **SCAN** o **C-SCAN** y permite comparación de algoritmos (`IO_COMPARE_ALGORITHMS`). | Gráfica cartesiana en tiempo real del recorrido del cabezal y distancia total (`totalSeekDistance`). | Permite avance tick a tick o ejecución comparativa de lote completo (`EXEC_DISK_BATCH`). |
| **RF-22** | 2.4 E/S | Canal DMA (`DMAController`) e Interrupciones (`IRQ_DMA_DONE` / `IRQ_DMA_FAULT`) | Solicitud de transferencia entre disco y memoria RAM de un `PID`. | Consulta límites reales mediante `MEM_QUERY_REGION` a `MEMORY_SERVER`; si el `PID` es inválido aborta con `DMA_MEM_FAULT` e `IRQ_DMA_FAULT`. Si es válido transfiere sin ocupar la CPU y verifica `crc32` al leer. | Monitor de estado DMA (`IDLE`, `TRANSFERRING`, `IRQ_ASSERTED`) y despertar automático (`BLOCKED -> READY`). | Demuestra concurrencia real entre transferencia DMA y ejecución en CPU sin acoplar servidores. |
| **RF-23** | 2.4 E/S | Interfaces de Red Simuladas mediante Sockets (`TX` / `RX`) | Socket origen/destino, puerto (`SYS_NET_BIND`, `SYS_NET_CLOSE`) y payload (`SYS_NET_SEND`, `SYS_NET_RECV`). | Fragmenta mensajes largos según `mtuBytes` con `crc32` por fragmento, reensambla al recibir y rechaza puertos sin escucha (`-ECONNREFUSED`) o inválidos (`-EINVAL`). | Visualización de paquetes fragmentados/reensamblados en los buffers `TX` y `RX`. | Gestionado por `DeviceDriver` mediante llamadas IPC de red entre procesos. |
| **RF-24** | Persistencia | Persistencia Híbrida en `LocalStorage` e `IndexedDB` | Estado de usuarios, configuración, árbol FS, tablas FAT/Inodos, `disk_sectors` y logs de seguridad. | `PersistenceStore` guarda estado ligero y `DISK_CONFIGS` en `LocalStorage`, y almacena el snapshot completo (incluidos sectores con `crc32`) en `IndexedDB`. | Estado persistente entre recargas del navegador y exportación/importación JSON. | Al importar FS ejecuta `fsck()`; si detecta corrupción rechaza el montaje. |
| **RF-25** | 2.5 Seguridad | Autenticación y Gestión de Perfiles (`ROOT`, `STANDARD`, `GUEST`) | Selección o login de usuario (`root`, `std_user`, `guest`) con contraseña (`SYS_AUTH_LOGIN`). | Verifica credenciales en `UserAccount`, actualiza la sesión activa y asigna rol, `UID` y cuota de memoria. | Cambio de perfil activo en la barra global y registro `AUTH_LOGIN_SUCCESS` / `FAILED`. | Cada `IPCMessage` emitido por la UI o procesos lleva adjunto el `authContext` del perfil activo. |
| **RF-26** | 2.5 Seguridad | Control de Acceso sobre Procesos, Cuotas y Disco (`ACL`) | Solicitudes `SYS_FORK`, `SYS_KILL`, `EXEC_DISK_BATCH` y `SYS_IO_DISK_REQ` según rol. | Impide que `GUEST` mate procesos (`SYS_KILL`), supere su cuota (`128 KB`) o encole E/S directa de disco (`ACL_IO_VIOLATION`, excepto vía `FS_SERVER`). | Autorización o rechazo IPC inmediato con causa detallada. | Validado en el hook pre-despacho del `IPCBus` antes de tocar el servidor destino. |
| **RF-27** | 2.5 Seguridad | Protección de Fronteras de Memoria (`Base/Límite` y Espacio de Kernel) | Solicitud `SYS_MEM_ACCESS` o transferencia DMA fuera de rango. | Verifica que ningún proceso acceda a `< 128 KB` ni fuera de `[baseAddress, limitAddress)`. Si infringe, emite `TRAP_SIGSEGV` o `DMA_MEMORY_VIOLATION`. | Terminación o aborto inmediato y alerta crítica en la consola de seguridad. | Simula la protección MMU coordinada entre `MemoryManager`, `DeviceDriver`, `SecurityController` y `Kernel`. |
| **RF-28** | 2.5 Seguridad | Evaluación de Matriz ACL y Permisos `rwx` en el Sistema de Archivos | Operaciones CRUD sobre rutas del FS. | `ROOT` posee control total; `STANDARD` tiene `rwx` en `/home` y solo lectura en `/etc`; `GUEST` está limitado a lectura en `/pub` y `/home`, bloqueando escritura o lectura de `/etc`. | Rechazo `REJECTED` en el bus IPC ante violaciones `rwx` y preservación intacta del nodo. | Ninguna mutación llega a `FileManager` si `SecurityController` deniega el permiso. |
| **RF-29** | 2.5 Seguridad | Detección de Escalamiento de Privilegios Fallido | Intento de un usuario no-Root de formatear el FS (`SYS_FORMAT_FS`), reprogramar el disco o ejecutar `setuid(0)`. | Intercepta la llamada privilegiada, la bloquea antes de su ejecución y la clasifica como `PRIVILEGE_ESCALATION_FAILED` con severidad `CRITICAL`. | Bloqueo de la operación y alerta roja en la consola de auditoría. | Protege las operaciones críticas de administración del Minikernel. |
| **RF-30** | 2.5 Seguridad | Registro Inmutable de Auditoría Forense (`SecurityAuditLog`) | Eventos de autenticación, acceso denegado, `TRAP_SIGSEGV`, `DMA_MEMORY_VIOLATION` o escalamiento fallido. | Crea objetos congelados (`Object.freeze`) con secuencia, tick, severidad (`INFO`, `WARNING`, `CRITICAL`) y hash encadenado (`prevHash -> hash`). | Bitácora forense en tiempo real en la Consola de Seguridad y Terminal Web. | Los registros de `SecurityAuditLog` son inmutables (*Append-Only*) durante la simulación. |

---

### B. Matriz de Requerimientos No Funcionales (`RNF-01` a `RNF-12`)

| Código | Nombre | Especificación Técnica y Restricción de Arquitectura Minikernel |
| :--- | :--- | :--- |
| **RNF-01** | Desacoplamiento Microkernel Estricto | Cero referencias directas entre servidores (`ProcessManager`, `MemoryManager`, `FileManager`, `DeviceDriver`, `SecurityController`); 100% de comunicación vía `Kernel.sendIPC(IPCMessage)`. |
| **RNF-02** | Determinismo Secuencial por Tick | Ejecución determinista del ciclo de reloj: `1. Arbitraje IRQ` $\rightarrow$ `2. Avance DMA/Disco/Sockets` $\rightarrow$ `3. Overhead Context Switch` $\rightarrow$ `4. Planificación y Ejecución CPU`. |
| **RNF-03** | Observabilidad Reactiva en Tiempo Real | Actualización sincrónica de los 5 paneles Adwaita Dark, la gráfica Gantt (`cpuTimeline`) y el monitor IPC mediante suscripción a `UI_MONITOR` sin recargar la página. |
| **RNF-04** | Fidelidad Matemática de Algoritmos | Cálculo exacto de espera/retorno, estado seguro en Banquero ($Need = Max - Allocation$), fragmentación interna/externa, distancia de cabezal (`FCFS: 276`, `SSTF: 162`, `SCAN: 314`, `C-SCAN: 382` para la muestra de prueba) y `crc32`. |
| **RNF-05** | Aislamiento de Espacio de Direcciones | Reserva estricta de los primeros `128 KB` de RAM física para el Microkernel y validación de límites por partición tanto en CPU como en transferencias DMA (`MEM_QUERY_REGION`). |
| **RNF-06** | Integridad de Invariantes de Recursos | Verificación en tiempo de ejecución mediante `MemoryManager.verifyInvariants()`: suma de particiones igual a `1024 KB`, continuidad sin huecos ni solapes, tamaños positivos y unicidad de `PID`. |
| **RNF-07** | Coherencia entre Árbol FS y Tablas de Bloques | Toda operación CRUD actualiza atómicamente `FSNode` y `FAT`/`Inodos`, respaldada por `fsck()` previo al montaje de snapshots restaurados. |
| **RNF-08** | Concurrencia Asíncrona de Canal DMA | El controlador DMA transfiere sectores a RAM mientras la CPU principal continúa ejecutando otros procesos de la `Ready Queue`. |
| **RNF-09** | Persistencia Resiliente Multi-Motor | Almacenamiento automático híbrido en `LocalStorage` e `IndexedDB` con exportación/importación JSON y restauración a estado de fábrica. |
| **RNF-10** | Mediación Completa Zero-Trust (ACL) | Toda llamada al sistema originada por un usuario o proceso atraviesa el validador ACL del `SecurityController` antes de llegar al servidor destino. |
| **RNF-11** | Inmutabilidad Criptográfica de Auditoría | Cada entrada `SecurityAuditLog` se sella con `Object.freeze()` y encadena el hash hexadecimal del registro previo (`prevHash`). |
| **RNF-12** | Verificación Cruzada Cero Inconsistencias | Correspondencia 1:1 verificada automáticamente por `tests/verify_minikernel.js` entre requerimientos, casos de uso, diagramas y código fuente ES6. |

---

## III. ESPECIFICACIÓN DE LOS 10 CASOS DE USO Y DIAGRAMAS DE ACTIVIDAD UML

A continuación se documentan los **10 Casos de Uso principales (`CU-01` a `CU-10`)** y sus respectivos **Diagramas de Actividad UML**, actualizados con las rutas reales de excepción, interrupción y telemetría implementadas.

---

### A. `CU-01`: Despachar Mensaje IPC y Syscall entre Módulos Desacoplados

| Campo | Especificación |
| :--- | :--- |
| **ID / Nombre** | `CU-01`: Despachar Mensaje IPC y Syscall entre Módulos Desacoplados |
| **Actores** | Proceso de Usuario / Módulo Emisor, `Kernel`, `IPCBus`, `SecurityController`, Servidor Receptor (incluyendo `UI_MONITOR`). |
| **Módulo** | Núcleo Mínimo (Minikernel) e IPC (`RF-03`, `RF-04`, `RF-06`). |
| **Precondiciones** | El `Kernel` está inicializado y los servidores más `UI_MONITOR` han registrado sus endpoints en `IPCBus`. |
| **Postcondiciones** | El `IPCMessage` es validado por ACL, procesado por el servidor destino y registrado en el historial con estado `SUCCESS` o `REJECTED`. |
| **Flujo Principal** | 1. El emisor invoca `Kernel.sendIPC({ sender, receiver, action, payload })`.<br>2. El `Kernel` instancia un `IPCMessage` con `id` único, `tick` actual y `authContext` de la sesión activa.<br>3. El `IPCBus` intercepta el mensaje y ejecuta el hook `securityGuard(message)` ante el `SecurityController`.<br>4. El `SecurityController` autoriza la operación según la Matriz ACL.<br>5. El `IPCBus` marca el mensaje como `ACCEPTED` y ejecuta el handler registrado del `receiver`.<br>6. El servidor destino procesa el `payload` de forma desacoplada y retorna la respuesta.<br>7. El `IPCBus` marca el mensaje como `SUCCESS`, lo inserta en el historial y notifica a la UI. |
| **Flujos Alternos / Excepciones** | **EX-01 (Rechazo ACL):** Si `SecurityController` deniega el permiso, `IPCBus` marca el mensaje `REJECTED`, registra un `SecurityAuditLog` y aborta el envío.<br>**EX-02 (Excepción en Servidor):** Si el servidor lanza un error (`-EINVAL`, `-ECONNREFUSED`, `ERR_SCHEME_CHANGE_BLOCKED`, etc.), el mensaje pasa a `REJECTED` con la causa exacta en `errorReason`. |

```mermaid
flowchart TD
    Start(["Inicio CU-01: Emisión de Syscall / Solicitud IPC"]) --> CreateMsg["Kernel instancia IPCMessage con tick actual y authContext"]
    CreateMsg --> DispatchBus["IPCBus.dispatch(message, securityGuard)"]
    DispatchBus --> CheckACL{"¿SecurityController autoriza la operación según Matriz ACL?"}
    CheckACL -- "No (EX-01: Violación ACL)" --> MarkRejectACL["Marcar message.status = REJECTED y registrar SecurityAuditLog"]
    MarkRejectACL --> NotifyUI["Registrar en historial IPC y actualizar Monitor Web"]
    CheckACL -- "Sí (Permitido)" --> CheckEndpoint{"¿Existe handler para message.receiver?"}
    CheckEndpoint -- "No" --> MarkNoEnd["Marcar message.status = REJECTED (Endpoint no registrado)"]
    MarkNoEnd --> NotifyUI
    CheckEndpoint -- "Sí" --> MarkAccept["Marcar message.status = ACCEPTED y ejecutar handler del Servidor"]
    MarkAccept --> ServerResult{"¿El Servidor completó la operación sin excepciones?"}
    ServerResult -- "Excepción (EX-02)" --> MarkErr["Capturar error y marcar message.status = REJECTED"]
    ServerResult -- "Éxito" --> MarkSuccess["Guardar respuesta y marcar message.status = SUCCESS"]
    MarkErr --> NotifyUI
    MarkSuccess --> NotifyUI
    NotifyUI --> End(["Fin CU-01: Transacción IPC Finalizada"])
```

---

### B. `CU-02`: Ejecutar Ciclo de Reloj, Interrupción y Cambio de Contexto ($T_{cs}$)

| Campo | Especificación |
| :--- | :--- |
| **ID / Nombre** | `CU-02`: Ejecutar Ciclo de Reloj, Interrupción y Cambio de Contexto ($T_{cs}$) |
| **Actores** | `SystemClock`, `Kernel`, `InterruptController`, `ProcessManager`, `DeviceDriver`, `SecurityController`. |
| **Módulo** | Núcleo Mínimo y Módulo 2.1 Procesos (`RF-01`, `RF-02`, `RF-05`, `RF-13`). |
| **Precondiciones** | Reloj configurado con intervalo $\Delta t$ y penalización de cambio de contexto $T_{cs} \ge 0$ ticks. |
| **Postcondiciones** | Se atienden las IRQs pendientes, se descuenta el overhead $T_{cs}$ si hay conmutación, se actualiza `cpuTimeline` y el proceso activo ejecuta 1 tick. |
| **Flujo Principal** | 1. `SystemClock.step()` incrementa `currentTick` y dispara `Kernel.executeClockCycle(tick)`.<br>2. El `Kernel` revisa `InterruptController.hasPendingIRQs()` y ejecuta las rutinas ISR por prioridad (despertando procesos vía `IPC_IO_WAKEUP`, confirmando `IPC_IO_COMPLETED` a `IO_SERVER` o reportando `SEC_REPORT_DMA_FAULT`).<br>3. El `Kernel` envía `IO_CLOCK_TICK` vía IPC al `IO_SERVER` para avanzar transferencias DMA, disco y buffers de red.<br>4. El `Kernel` verifica si `remainingContextSwitchTicks > 0`; si no, envía `PROC_CLOCK_TICK` al `PROCESS_SERVER` y registra el tick en `cpuTimeline` (`RUN`, `CS` o `IDLE`).<br>5. Si `PROCESS_SERVER` reporta `contextSwitchRequired: true`, el `Kernel` incrementa `totalContextSwitches`, conmuta a `CONTEXT_SWITCHING` durante $T_{cs}$ ticks y al finalizar restaura `PC`, `SP` y `Acc` del nuevo `PCB`. |
| **Flujos Alternos / Excepciones** | **FA-01 (Continúa el mismo proceso):** Si `contextSwitchRequired == false`, el `Kernel` actualiza los registros visibles (`PC`, `SP`, `Acc`) en modo `USER_RUNNING` sin penalización.<br>**FA-02 (Cola de listos vacía):** Si no hay procesos listos ni en ejecución, la CPU permanece en estado `IDLE` y se registra en `cpuTimeline`. |

```mermaid
flowchart TD
    Start(["Inicio CU-02: Pulso de SystemClock (tick++)"]) --> CheckIRQ{"¿Hay interrupciones pendientes en InterruptController?"}
    CheckIRQ -- "Sí" --> HandleISR["Extraer IRQ de mayor prioridad, pasar CPU a KERNEL_ISR y ejecutar ISR (Wakeup / IO_COMPLETED / DMA_FAULT)"]
    HandleISR --> CheckIRQ
    CheckIRQ -- "No" --> StepIO["Enviar IPC IO_CLOCK_TICK a IO_SERVER (Avance autónomo de DMA, Disco y Red)"]
    StepIO --> CheckCSActive{"¿remainingContextSwitchTicks > 0?"}
    CheckCSActive -- "Sí (Overhead T_cs en curso)" --> ConsumeCS["Registrar CS en cpuTimeline, mantener CONTEXT_SWITCHING y decrementar remainingContextSwitchTicks--"]
    ConsumeCS --> DoneCS{"¿remainingContextSwitchTicks llegó a 0?"}
    DoneCS -- "Sí" --> RestorePCB["Enviar IPC PROC_FINISH_CONTEXT_SWITCH, cargar PC/SP/Acc del nuevo PCB y pasar a USER_RUNNING"]
    DoneCS -- "No" --> EndTick(["Fin del Tick de Reloj"])
    CheckCSActive -- "No" --> EvalSched["Enviar IPC PROC_CLOCK_TICK a PROCESS_SERVER"]
    EvalSched --> NeedCS{"¿Planificador solicita Cambio de Contexto?"}
    NeedCS -- "Sí" --> InitCS["Registrar en cpuTimeline, incrementar totalContextSwitches y aplicar penalización T_cs ticks"]
    InitCS --> RestoreOrWait{"¿T_cs completado en este tick?"}
    RestoreOrWait -- "Sí" --> RestorePCB
    RestoreOrWait -- "No" --> EndTick
    NeedCS -- "No (FA-01 / FA-02)" --> HasActive{"¿Existe proceso activo en RUNNING?"}
    HasActive -- "Sí" --> UpdateRegs["Registrar RUN en cpuTimeline y reflejar PC, SP, Acc en USER_RUNNING"]
    HasActive -- "No" --> SetIdle["Registrar IDLE en cpuTimeline y establecer CPU en IDLE"]
    RestorePCB --> EndTick
    UpdateRegs --> EndTick
    SetIdle --> EndTick
```

---

### C. `CU-03`: Crear Proceso, Asignar PCB y Planificar CPU (`RR`, `Prioridades`, `SJF/SRTF`)

| Campo | Especificación |
| :--- | :--- |
| **ID / Nombre** | `CU-03`: Crear Proceso, Asignar PCB y Planificar CPU (`RR`, `Prioridades`, `SJF/SRTF`) |
| **Actores** | Usuario Operador, `ProcessManager`, `MemoryManager`, `SecurityController`. |
| **Módulo** | Módulo 2.1 Administración de Procesos (`RF-07`, `RF-08`, `RF-09`, `RF-10`). |
| **Precondiciones** | Servidor de Procesos y Servidor de Memoria operativos; sesión de usuario activa. |
| **Postcondiciones** | Se crea el `PCB` con memoria asignada y el proceso es planificado en CPU según el algoritmo seleccionado hasta su terminación. |
| **Flujo Principal** | 1. El usuario solicita crear un proceso especificando `name`, `appType`, `priority`, `burstTime` y `memorySizeKB`.<br>2. `ProcessManager` recibe `SYS_FORK`, instancia el `PCB` en estado `NEW` y solicita memoria enviando `SYS_ALLOC` a `MEMORY_SERVER` vía IPC.<br>3. `MemoryManager` adjudica una partición y retorna `baseAddress`, `sizeKB` e `id`.<br>4. `ProcessManager` enlaza los punteros en `pcb.memory`, cambia el estado a `READY` y lo registra en `pcbTable` y en el Banquero.<br>5. En cada tick, `ProcessManager.onClockTick()` evalúa la política activa (`RR`, `PRIORITY_PREEMPTIVE` o `SRTF`), actualiza `waitingTime`, ejecuta `stepExecution()` (`PC += 4`, `SP -= 2`, `Acc`, `remainingTime--`) y libera la memoria vía `SYS_FREE` cuando `remainingTime == 0`. |
| **Flujos Alternos / Excepciones** | **FA-01 (Expropiación por Quantum / Prioridad / SRTF):** Si se agota el Quantum en `RR` o llega un proceso con mejor prioridad o menor ráfaga restante en `SRTF`, el proceso actual vuelve a `READY` y se solicita cambio de contexto.<br>**EX-01 (Fallo de Memoria / Cuota):** Si no hay memoria disponible o `GUEST` supera `128 KB`, la creación se rechaza y el proceso pasa a `TERMINATED`. |

```mermaid
flowchart TD
    Start(["Inicio CU-03: Solicitud SYS_FORK de Nuevo Proceso"]) --> InstPCB["ProcessManager instancia PCB con PID único y estado NEW"]
    InstPCB --> ReqRAM["Enviar IPC SYS_ALLOC a MEMORY_SERVER por memorySizeKB"]
    ReqRAM --> AllocOK{"¿Memoria asignada exitosamente?"}
    AllocOK -- "No (EX-01: OOM / Fragmentación / Cuota)" --> AbortProc["Marcar PCB como TERMINATED y retornar excepción al usuario"]
    AbortProc --> EndFail(["Fin CU-03: Admisión Rechazada"])
    AllocOK -- "Sí" --> BindRAM["Vincular baseAddress, limitAddress y partitionId en PCB y pasar a estado READY"]
    BindRAM --> SchedLoop["En cada Tick: Evaluar Ready Queue según algoritmo activo (RR, Prioridades, SRTF)"]
    SchedLoop --> StepCPU["Ejecutar instrucción en proceso RUNNING (PC+=4, SP-=2, Acc, remainingTime--)"]
    StepCPU --> IsFinished{"¿remainingTime == 0?"}
    IsFinished -- "Sí" --> KillAndFree["Cambiar estado a TERMINATED y enviar IPC SYS_FREE a MEMORY_SERVER"]
    KillAndFree --> EndOK(["Fin CU-03: Proceso Terminado y Memoria Liberada"])
    IsFinished -- "No" --> CheckPreempt{"¿Expiró Quantum (RR) o hay candidato más prioritario / más corto (SRTF)?"}
    CheckPreempt -- "Sí (FA-01)" --> Preempt["Devolver proceso actual a READY y solicitar Context Switch al Kernel"]
    CheckPreempt -- "No" --> ContinueRun["Mantener proceso actual en RUNNING para el siguiente tick"]
    Preempt --> SchedLoop
    ContinueRun --> SchedLoop
```

---

### D. `CU-04`: Evaluar Estado Seguro y Prevenir Interbloqueo mediante el Algoritmo del Banquero

| Campo | Especificación |
| :--- | :--- |
| **ID / Nombre** | `CU-04`: Evaluar Estado Seguro y Prevenir Interbloqueo mediante el Algoritmo del Banquero |
| **Actores** | Usuario / Proceso solicitante, `ProcessManager` (`BankerAlgorithm`). |
| **Módulo** | Módulo 2.1 Administración de Procesos — Sincronización e Interbloqueos (`RF-11`, `RF-12`). |
| **Precondiciones** | Matrices `Allocation`, `Max`, `Need` y vector `Available` inicializados en estado seguro. |
| **Postcondiciones** | Si el estado resultante es seguro, se asignan los recursos y se muestra la secuencia segura; si es inseguro, se revierte la operación evitando el *deadlock*. |
| **Flujo Principal** | 1. Se envía `SYS_BANKER_REQ` con el `pid` y el vector `requestVector = [r1, r2, r3]`.<br>2. `BankerAlgorithm` calcula $Need = Max - Allocation$ y verifica $Request \le Need$ y $Request \le Available$.<br>3. Simula provisoriamente $Available' = Available - Request$, $Allocation' = Allocation + Request$, $Need' = Need - Request$.<br>4. Ejecuta `evaluateSafety()` buscando iterativamente procesos con $Need'_i \le Work$ y acumulando $Work \leftarrow Work + Allocation'_i$.<br>5. Si todos los procesos logran terminar (`isSafe == true`), confirma la asignación y retorna la secuencia segura. |
| **Flujos Alternos / Excepciones** | **EX-01 (`ERR_MAX_CLAIM_EXCEEDED`):** Si $Request > Need$, se rechaza por exceder la demanda máxima declarada.<br>**EX-02 (Estado Inseguro / Prevención de Deadlock):** Si ningún proceso puede satisfacer $Need'_i \le Work$, se ejecuta *rollback* inmediato y se alerta el bloqueo preventivo. |

```mermaid
flowchart TD
    Start(["Inicio CU-04: Solicitud de Recursos SYS_BANKER_REQ(pid, Request)"]) --> CalcNeed["Calcular matriz Need = Max - Allocation"]
    CalcNeed --> ValidateMax{"¿Se cumple Request <= Need para todo recurso?"}
    ValidateMax -- "No (EX-01)" --> ErrMax["Rechazar con ERR_MAX_CLAIM_EXCEEDED"]
    ErrMax --> EndReject(["Fin CU-04: Solicitud Rechazada"])
    ValidateMax -- "Sí" --> ValidateAvail{"¿Se cumple Request <= Available?"}
    ValidateAvail -- "No" --> ErrAvail["Rechazar temporalmente por falta de recursos disponibles"]
    ErrAvail --> EndReject
    ValidateAvail -- "Sí" --> SimAlloc["Simular asignación provisoria: Available', Allocation', Need'"]
    SimAlloc --> SafetyLoop["Ejecutar Algoritmo de Seguridad con vector Work = Available'"]
    SafetyLoop --> AllFinish{"¿Existe secuencia segura donde todos los procesos finalizan?"}
    AllFinish -- "No (EX-02: Peligro de Deadlock)" --> Rollback["Revertir asignación provisoria (Rollback) y emitir alerta de Estado Inseguro"]
    Rollback --> EndReject
    AllFinish -- "Sí (Estado Seguro)" --> Commit["Confirmar matrices Allocation y Available y retornar secuencia segura <P_i, ...>"]
    Commit --> EndSafe(["Fin CU-04: Recursos Asignados en Estado Seguro"])
```

---

### E. `CU-05`: Asignar, Consultar y Liberar Memoria RAM (`Estática`/`Dinámica`) y Reportar Fragmentación

| Campo | Especificación |
| :--- | :--- |
| **ID / Nombre** | `CU-05`: Asignar, Consultar y Liberar Memoria RAM (`First-Fit`, `Best-Fit`, `Worst-Fit`) y Publicar Fragmentación |
| **Actores** | `ProcessManager`, `DeviceDriver` (vía `MEM_QUERY_REGION`), Usuario, `MemoryManager`, `UI_MONITOR`. |
| **Módulo** | Módulo 2.2 Administración de Memoria (`RF-14`, `RF-15`, `RF-16`). |
| **Precondiciones** | `MemoryManager` inicializado con `1024 KB` totales (`128 KB` reservados para el Kernel y `896 KB` para procesos de usuario). |
| **Postcondiciones** | Se adjudica, consulta o libera la partición solicitada, se verifican invariantes (`verifyInvariants()`) y se publica `IPC_MEM_STATUS_REPORT` hacia `UI_MONITOR`. |
| **Flujo Principal** | 1. `MemoryManager` recibe `SYS_ALLOC(pid, processName, sizeKB)` y valida que `sizeKB > 0` y que el `pid` no posea ya una partición.<br>2. Filtra las particiones libres con `sizeKB >= reqKB`.<br>3. Selecciona la partición según `FIRST_FIT`, `BEST_FIT` o `WORST_FIT`.<br>4. En `STATIC_FIXED` ocupa la partición fija completa y reporta fragmentación interna ($S_{part} - M_{req}$). En `DYNAMIC_VARIABLE` divide el bloque al tamaño exacto $M_{req}$ y crea un hueco libre con el remanente.<br>5. Ejecuta `verifyInvariants()`, recalcula `FragmentationReport` y emite `IPC_MEM_STATUS_REPORT` al endpoint `UI_MONITOR`. |
| **Flujos Alternos / Excepciones** | **FA-01 (Liberación y Coalescing):** Al recibir `SYS_FREE(pid)`, libera el bloque, fusiona bloques libres adyacentes en modo dinámico y publica el nuevo estado.<br>**FA-02 (Consulta de Región DMA):** `DeviceDriver` consulta `MEM_QUERY_REGION(pid)` antes de transferir por DMA.<br>**EX-01 (`ERR_EXTERNAL_FRAGMENTATION` / `ERR_SCHEME_CHANGE_BLOCKED`):** Si hay memoria libre suficiente no contigua, registra `lastFailedReqKB` y marca `hasCriticalExternalFragmentation = true`; si se intenta cambiar de esquema con procesos activos, lanza `ERR_SCHEME_CHANGE_BLOCKED`. |

```mermaid
flowchart TD
    Start(["Inicio CU-05: Solicitud IPC a MemoryManager (SYS_ALLOC / SYS_FREE / MEM_QUERY_REGION)"]) --> CheckOp{"¿Tipo de operación de memoria?"}
    CheckOp -- "MEM_QUERY_REGION (FA-02)" --> RetRegion["Retornar baseBytes y limitBytes del PID (o null) para validación DMA"]
    RetRegion --> EndMem(["Fin CU-05"])
    CheckOp -- "SYS_ALLOC (Asignar)" --> FindHoles["Validar tamaño/PID y filtrar particiones libres con sizeKB >= reqKB"]
    FindHoles --> HasHoles{"¿Existen bloques candidatos?"}
    HasHoles -- "No" --> CheckExtFrag{"¿totalFreeKB >= reqKB?"}
    CheckExtFrag -- "Sí (EX-01)" --> RetExtFrag["Marcar hasCriticalExternalFragmentation, retornar ERR_EXTERNAL_FRAGMENTATION y publicar IPC_MEM_STATUS_REPORT"]
    CheckExtFrag -- "No" --> RetOOM["Retornar ERR_OUT_OF_MEMORY y publicar IPC_MEM_STATUS_REPORT"]
    RetExtFrag --> EndMem
    RetOOM --> EndMem
    HasHoles -- "Sí" --> ApplyPolicy["Aplicar algoritmo activo: First-Fit, Best-Fit o Worst-Fit"]
    ApplyPolicy --> CheckScheme{"¿Esquema de Memoria Activo?"}
    CheckScheme -- "STATIC_FIXED (Particiones Fijas)" --> OccupyFixed["Ocupar partición fija y calcular Fragmentación Interna = sizeKB - reqKB"]
    CheckScheme -- "DYNAMIC_VARIABLE (Particiones Variables)" --> SplitDyn["Ajustar bloque a reqKB y dividir remanente en nuevo hueco libre (Splitting)"]
    OccupyFixed --> VerifyInv["Ejecutar verifyInvariants() y publicar IPC_MEM_STATUS_REPORT a UI_MONITOR"]
    SplitDyn --> VerifyInv
    CheckOp -- "SYS_FREE (Liberar - FA-01)" --> FreePart["Liberar partición del PID y fusionar huecos adyacentes (Coalescing)"]
    FreePart --> VerifyInv
    VerifyInv --> EndMem
```

---

### F. `CU-06`: Formatear Sistema de Archivos (`FAT` / `Inodos`), Validar con `fsck()` y Ejecutar CRUD

| Campo | Especificación |
| :--- | :--- |
| **ID / Nombre** | `CU-06`: Formatear Sistema de Archivos (`FAT` / `Inodos`), Validar `fsck()` y Ejecutar CRUD Jerárquico |
| **Actores** | Usuario Operador, `FileManager`, `DeviceDriver`, `SecurityController`. |
| **Módulo** | Módulo 2.3 Administración de Archivos (`RF-17`, `RF-18`, `RF-19`, `RF-24`). |
| **Precondiciones** | Usuario autenticado con permisos suficientes en la Matriz ACL. |
| **Postcondiciones** | Árbol de directorios y tabla de asignación (`FAT` o `Inodos`) actualizados y sincronizados con peticiones `logicalBlock` / `blockSizeBytes` hacia `DeviceDriver`. |
| **Flujo Principal** | 1. El usuario solicita formatear (`SYS_FORMAT_FS` con tipo `FAT`/`INODES` y tamaño de bloque) o realizar una operación CRUD (`SYS_CREATE_NODE`, `SYS_READ_FILE`, `SYS_WRITE_FILE`, `SYS_RENAME_NODE`, `SYS_DELETE_NODE`).<br>2. `SecurityController` valida los permisos `rwx` y rol del usuario en el bus IPC.<br>3. `FileManager` valida nombres reservados (`.` / `..`), calcula bloques ($\lceil \text{sizeBytes} / \text{blockSizeBytes} \rceil$), actualiza `fatTable` o `inodeTable` y muta el árbol `FSNode`.<br>4. `FileManager` envía `SYS_IO_DISK_REQ` al `IO_SERVER` con `{ logicalBlock, blockSizeBytes, byteCount, data }` para reflejar el acceso físico en disco. |
| **Flujos Alternos / Excepciones** | **FA-01 (Restauración e Importación con `fsck()`):** Al restaurar un snapshot, `FileManager` normaliza estructuras heredadas y corre `fsck()`; si detecta inconsistencias entre árbol y tablas, aborta el montaje.<br>**EX-01 (`ENOSPC`):** Si no hay suficientes bloques libres, aborta la creación.<br>**EX-02 (`ENOTEMPTY` / `EPERM` / `EINVAL`):** Impide borrar directorios del sistema (`/`, `/etc`, `/home`, `/pub`) o directorios no vacíos. |

```mermaid
flowchart TD
    Start(["Inicio CU-06: Operación sobre el Sistema de Archivos"]) --> ValidateACL{"¿SecurityController aprueba el permiso rwx / Rol?"}
    ValidateACL -- "No" --> DenyFS["Rechazar en Bus IPC y registrar violación ACL en SecurityAuditLog"]
    DenyFS --> EndFS(["Fin CU-06"])
    ValidateACL -- "Sí" --> CheckType{"¿Tipo de operación FS?"}
    CheckType -- "RESTORE_SNAPSHOT (FA-01)" --> RunFsck["Normalizar snapshot y ejecutar fsck()"]
    RunFsck --> FsckOK{"¿fsck() reporta 0 inconsistencias?"}
    FsckOK -- "No" --> AbortMount["Rechazar montaje del volumen por corrupción"]
    FsckOK -- "Sí" --> EndFS
    AbortMount --> EndFS
    CheckType -- "SYS_FORMAT_FS (Solo ROOT)" --> InitTables["Reiniciar fatTable / inodeTable con blockSizeBytes y recrear árbol raíz"]
    InitTables --> EndFS
    CheckType -- "CRUD (Crear / Leer / Escribir / Renombrar / Eliminar)" --> CheckSpace{"¿Hay bloques libres suficientes y ruta/nombre válido?"}
    CheckSpace -- "No (EX-01 / EX-02)" --> ThrowFSErr["Lanzar excepción ENOSPC, EEXIST, ENOENT, ENOTEMPTY o EINVAL"]
    ThrowFSErr --> EndFS
    CheckSpace -- "Sí" --> UpdateAlloc["Actualizar árbol FSNode y encadenamiento en Tabla FAT o Tabla de Inodos"]
    UpdateAlloc --> TriggerDiskIO["Enviar IPC SYS_IO_DISK_REQ (logicalBlock, blockSizeBytes, byteCount, data) a IO_SERVER"]
    TriggerDiskIO --> EndFS
```

---

### G. `CU-07`: Planificar Brazo de Disco (`FCFS`, `SSTF`, `SCAN`, `C-SCAN`) y Transferir por Canal DMA

| Campo | Especificación |
| :--- | :--- |
| **ID / Nombre** | `CU-07`: Planificar Brazo de Disco (`FCFS`, `SSTF`, `SCAN`, `C-SCAN`) y Transferir Datos vía Canal DMA con Verificación CRC-32 |
| **Actores** | `FileManager` / Usuario, `DeviceDriver`, `DMAController`, `MemoryManager`, `Kernel`, `ProcessManager`, `SecurityController`. |
| **Módulo** | Módulo 2.4 Administración de Entrada/Salida (`RF-20`, `RF-21`, `RF-22`). |
| **Precondiciones** | Geometría de disco configurada (`lbaToCHS` / `chsToLBA`) y cola de solicitudes (`requestQueue`) activa. |
| **Postcondiciones** | El cabezal se desplaza según el algoritmo elegido, el canal DMA valida la región en RAM vía `MEM_QUERY_REGION`, transfiere con `crc32` sin bloquear la CPU y emite `IRQ_DMA_DONE` (o `IRQ_DMA_FAULT`). |
| **Flujo Principal** | 1. Se encola `SYS_IO_DISK_REQ` indicando cilindro/CHS o `logicalBlock` (opcionalmente bloqueando al proceso con `PROC_BLOCK_IO`).<br>2. `DeviceDriver` valida el cilindro y LBA; si excede la geometría lanza `-EINVAL` y dispara `IRQ_DISK_ERROR`.<br>3. `computeScheduleOrder()` ordena las peticiones según `FCFS`, `SSTF`, `SCAN` o `C-SCAN`, desplazando el brazo y acumulando `totalSeekDistance`.<br>4. `DMAController` consulta `MEM_QUERY_REGION(pid)` en `MEMORY_SERVER` vía IPC; si la región es válida, transfiere bytes en ticks de reloj y guarda/verifica `checksum_crc32` en `sectorTable`.<br>5. Al finalizar, dispara `IRQ_DMA_DONE` al `Kernel`, cuya ISR despierta al proceso (`IPC_IO_WAKEUP`) y libera el canal DMA (`IPC_IO_COMPLETED`). |
| **Flujos Alternos / Excepciones** | **FA-01 (Ejecución comparativa):** `EXEC_DISK_BATCH` o `IO_COMPARE_ALGORITHMS` evalúan toda la cola de cilindros.<br>**EX-01 (`DMA_MEM_FAULT`):** Si `MEM_QUERY_REGION` devuelve `null` (ej. `PID` inexistente), `DeviceDriver` aborta la transferencia, registra `DMA_MEM_FAULT` y dispara `IRQ_DMA_FAULT`, generando `DMA_MEMORY_VIOLATION` en `SecurityController`. |

```mermaid
flowchart TD
    Start(["Inicio CU-07: Petición SYS_IO_DISK_REQ en Cola de Disco"]) --> ValidGeo{"¿Cilindro y LBA válidos en DiskGeometry?"}
    ValidGeo -- "No (-EINVAL)" --> RaiseDiskErr["Disparar IRQ_DISK_ERROR y rechazar petición"]
    RaiseDiskErr --> EndIO(["Fin CU-07"])
    ValidGeo -- "Sí" --> CheckBlock{"¿La petición bloquea al proceso emisor?"}
    CheckBlock -- "Sí" --> SendBlockIPC["Enviar IPC PROC_BLOCK_IO a PROCESS_SERVER (BLOCKED)"]
    CheckBlock -- "No" --> OrderQueue["Ordenar cola según FCFS, SSTF, SCAN o C-SCAN"]
    SendBlockIPC --> OrderQueue
    OrderQueue --> MoveArm["Mover cabezal a nextReq.cylinder y sumar |Delta| a totalSeekDistance"]
    MoveArm --> QueryMem["Consultar IPC MEM_QUERY_REGION(pid) a MEMORY_SERVER"]
    QueryMem --> ValidDMA{"¿Región RAM válida para el PID?"}
    ValidDMA -- "No (EX-01: DMA_MEM_FAULT)" --> RaiseFault["Disparar IRQ_DMA_FAULT -> ISR notifica SEC_REPORT_DMA_FAULT"]
    RaiseFault --> EndIO
    ValidDMA -- "Sí" --> TransferCRC["DMAController transfiere bytes y valida/calcula checksum_crc32 en sectorTable"]
    TransferCRC --> RaiseIRQ["Disparar IRQ_DMA_DONE hacia InterruptController"]
    RaiseIRQ --> WakeupProc["ISR envía IPC_IO_WAKEUP a PROCESS_SERVER e IPC_IO_COMPLETED a IO_SERVER"]
    WakeupProc --> EndIO
```

---

### H. `CU-08`: Transmitir Paquetes entre Procesos mediante Sockets de Red Simulados (`TX`/`RX`)

| Campo | Especificación |
| :--- | :--- |
| **ID / Nombre** | `CU-08`: Transmitir Paquetes entre Procesos mediante Sockets de Red Simulados (MTU, CRC-32 y Buffers `TX`/`RX`) |
| **Actores** | Proceso Emisor, Proceso Receptor, `DeviceDriver` (`SimulatedSocket`). |
| **Módulo** | Módulo 2.4 Administración de Entrada/Salida — Interfaces de Red Simuladas (`RF-23`). |
| **Precondiciones** | Sockets inicializados o vinculados mediante `SYS_NET_BIND` en puertos válidos `[1, 65535]`. |
| **Postcondiciones** | El mensaje se fragmenta según `mtuBytes`, transita de `txBuffer` a `rxBuffer`, verifica `crc32` y se reensambla al leerse con `SYS_NET_RECV`. |
| **Flujo Principal** | 1. El emisor invoca `SYS_NET_SEND` indicando socket origen, puerto destino y `payload`.<br>2. `DeviceDriver` verifica que exista un socket escuchando en `destPort`, fragmenta el payload en trozos de tamaño `mtuBytes` con `checksum: crc32(chunk)` y los encola en `txBuffer`.<br>3. En el pulso de reloj (`flushNetworkBuffers()`), los fragmentos pasan del `txBuffer` origen al `rxBuffer` destino (`DELIVERED_RX`) y disparan `IRQ_NET_RX` / `IRQ_NET_TX_READY`.<br>4. Al invocar `SYS_NET_RECV`, `receivePacket()` verifica el `crc32` de cada fragmento y reensambla el mensaje original. |
| **Flujos Alternos / Excepciones** | **EX-01 (`-ECONNREFUSED`):** Si ningún socket escucha en `destPort`, rechaza el envío con `-ECONNREFUSED`.<br>**EX-02 (`-EINVAL` / `ENOBUFS`):** Si el puerto está fuera de rango o `txBuffer` está saturado, rechaza la operación. |

```mermaid
flowchart TD
    Start(["Inicio CU-08: Solicitud SYS_NET_SEND en Socket Simulado"]) --> CheckPort{"¿Existe socket escuchando en destPort?"}
    CheckPort -- "No (EX-01)" --> ErrConn["Rechazar con -ECONNREFUSED y registrar NET_ECONNREFUSED"]
    ErrConn --> EndNet(["Fin CU-08"])
    CheckPort -- "Sí" --> CheckCap{"¿txBuffer tiene capacidad para los fragmentos MTU?"}
    CheckCap -- "No (EX-02)" --> ErrBuf["Lanzar excepción ENOBUFS (Buffer TX saturado)"]
    ErrBuf --> EndNet
    CheckCap -- "Sí" --> FragTX["Fragmentar por mtuBytes, calcular crc32 por fragmento y encolar en txBuffer"]
    FragTX --> TransferCycle["flushNetworkBuffers(): mover fragmentos de txBuffer a rxBuffer y emitir IRQ_NET_RX"]
    TransferCycle --> Reassemble["SYS_NET_RECV: validar crc32 y reensamblar payload completo"]
    Reassemble --> EndNet
```

---

### I. `CU-09`: Autenticar Usuario y Gestionar Sesión de Perfil de Seguridad (`ROOT`, `STANDARD`, `GUEST`)

| Campo | Especificación |
| :--- | :--- |
| **ID / Nombre** | `CU-09`: Autenticar Usuario y Gestionar Sesión de Perfil de Seguridad (`ROOT`, `STANDARD`, `GUEST`) |
| **Actores** | Usuario Operador, `SecurityController`. |
| **Módulo** | Módulo 2.5 Administración de Seguridad (`RF-25`, `RF-30`). |
| **Precondiciones** | Catálogo de usuarios (`root`, `std_user`, `guest`) cargado en `SecurityController`. |
| **Postcondiciones** | Sesión activa actualizada al perfil autenticado y evento registrado en `SecurityAuditLog`. |
| **Flujo Principal** | 1. El usuario selecciona el perfil (`root`, `std_user` o `guest`) e ingresa sus credenciales enviando `SYS_AUTH_LOGIN`.<br>2. `SecurityController.authenticate()` busca la cuenta en `this.users` y verifica la contraseña.<br>3. Si es válida, establece `this.activeUser = account` y genera un registro inmutable `AUTH_LOGIN_SUCCESS` en `SecurityAuditLog`. |
| **Flujos Alternos / Excepciones** | **EX-01 (`AUTH_BAD_CREDENTIALS`):** Si la contraseña no coincide, rechaza el cambio de sesión y añade un registro `WARNING` en `SecurityAuditLog`. |

```mermaid
flowchart TD
    Start(["Inicio CU-09: Solicitud de Cambio de Sesión (SYS_AUTH_LOGIN)"]) --> FindUser{"¿Existe el usuario en el catálogo de SecurityController?"}
    FindUser -- "No" --> LogNoUser["Registrar AUTH_LOGIN_FAILED (WARNING) en SecurityAuditLog"]
    LogNoUser --> EndAuthFail(["Fin CU-09: Autenticación Fallida"])
    FindUser -- "Sí" --> CheckPass{"¿Credencial / Contraseña válida?"}
    CheckPass -- "No (EX-01)" --> LogBadPass["Registrar AUTH_BAD_CREDENTIALS (WARNING) en SecurityAuditLog"]
    LogBadPass --> EndAuthFail
    CheckPass -- "Sí" --> SwitchSession["Establecer activeUser (ROOT / STANDARD / GUEST) y ajustar cuotas y permisos"]
    SwitchSession --> LogAuthOK["Registrar AUTH_LOGIN_SUCCESS (INFO) con hash encadenado en SecurityAuditLog"]
    LogAuthOK --> EndAuthOK(["Fin CU-09: Sesión Activa Actualizada"])
```

---

### J. `CU-10`: Validar Matriz de Control de Acceso (ACL) en Llamada IPC y Registrar Auditoría

| Campo | Especificación |
| :--- | :--- |
| **ID / Nombre** | `CU-10`: Validar Matriz de Control de Acceso (ACL) en Llamada IPC y Registrar Auditoría de Seguridad |
| **Actores** | Proceso / Usuario Emisor, `IPCBus`, `SecurityController`, `MemoryManager`, `DeviceDriver`. |
| **Módulo** | Módulo 2.5 Administración de Seguridad (`RF-26`, `RF-27`, `RF-28`, `RF-29`, `RF-30`). |
| **Precondiciones** | Reglas de la Matriz ACL y límites de memoria inicializados. |
| **Postcondiciones** | Toda operación no autorizada (violación `rwx`, acceso fuera de segmento, E/S directa como `GUEST`, falla DMA o escalamiento) es bloqueada y sellada en `SecurityAuditLog`. |
| **Flujo Principal** | 1. Ante cualquier `IPCMessage` en el bus, `SecurityController.validateIPCMessage(msg)` inspecciona el `role`, `sender`, la acción y el recurso objetivo.<br>2. Verifica las políticas de procesos (`SYS_FORK`, `SYS_KILL`), archivos (`rwx` y `SYS_FORMAT_FS`), hardware (`SET_DISK_CONFIG`) y restricción de E/S directa (`GUEST` no puede ejecutar `EXEC_DISK_BATCH` ni `SYS_IO_DISK_REQ` fuera de `FS_SERVER`).<br>3. Ante `SYS_MEM_ACCESS`, verifica que no invada `< 128 KB` ni salga de `[baseAddress, limitAddress)`.<br>4. Si falla, retorna `{ allowed: false, reason }`, sella una entrada inmutable en `SecurityAuditLog` y, en violaciones de memoria, dispara `TRAP_SIGSEGV`. |
| **Flujos Alternos / Excepciones** | **EX-01 (`MEMORY_SEGMENTATION_FAULT` / `DMA_MEMORY_VIOLATION`):** Dispara `TRAP_SIGSEGV` o procesa `SEC_REPORT_DMA_FAULT` en `SecurityController`.<br>**EX-02 (`PRIVILEGE_ESCALATION_FAILED` / `ACL_RWX_VIOLATION` / `ACL_IO_VIOLATION`):** Bloquea la syscall en el bus IPC sin alterar el servidor destino. |

```mermaid
flowchart TD
    Start(["Inicio CU-10: Intercepción de IPCMessage o Acceso a Recurso Protegido"]) --> EvalDomain{"¿Qué dominio de seguridad se evalúa?"}
    EvalDomain -- "Memoria RAM (SYS_MEM_ACCESS)" --> CheckBounds{"¿Dirección >= 128 KB (Kernel) y dentro de [Base, Límite) del PCB?"}
    CheckBounds -- "No (EX-01: Violación de Segmento)" --> LogSegv["Registrar MEMORY_SEGMENTATION_FAULT (CRITICAL) en SecurityAuditLog"]
    LogSegv --> RaiseSegv["Emitir interrupción TRAP_SIGSEGV al Kernel para abortar el proceso"]
    RaiseSegv --> EndDenied(["Fin CU-10: Acceso Bloqueado y Auditado"])
    CheckBounds -- "Sí" --> AllowOp["Autorizar operación (verdict = ALLOW)"]
    EvalDomain -- "Archivos / Procesos / Disco / Red" --> CheckRoleACL{"¿La Matriz ACL autoriza al Rol (ROOT / STANDARD / GUEST)?"}
    CheckRoleACL -- "No (EX-02: RWX / IO / Escalamiento)" --> LogACL["Registrar ACL_RWX_VIOLATION, ACL_IO_VIOLATION o PRIVILEGE_ESCALATION_FAILED"]
    LogACL --> RejectBus["Retornar allowed = false al IPCBus (Mensaje pasa a REJECTED)"]
    RejectBus --> EndDenied
    CheckRoleACL -- "Sí" --> AllowOp
    AllowOp --> EndAllowed(["Fin CU-10: Operación Autorizada"])
```

---

## IV. ARQUITECTURA ORIENTADA A OBJETOS Y DIAGRAMA DE CLASES UML

El Diagrama de Clases UML unifica las 7 clases centrales del proyecto (`Kernel`, `PCB`, `MemoryManager`, `FileManager`, `DeviceDriver`, `SecurityController`, `IPCMessage`) junto con sus estructuras de soporte y los métodos añadidos tras la integración (`cpuTimeline`, `verifyInvariants()`, `getProcessRegion()`, `fsck()`, `crc32`, `lbaToCHS()`/`chsToLBA()`).

```mermaid
classDiagram
    direction TB

    class Kernel {
        +SystemClock clock
        +InterruptController interruptController
        +IPCBus ipcBus
        +string cpuMode
        +number contextSwitchCostTicks
        +number remainingContextSwitchTicks
        +number totalContextSwitchTicks
        +number totalContextSwitches
        +Object cpuRegisters
        +number activePid
        +List~Object~ cpuTimeline
        +registerServer(endpointName: string, handlerFn: Function) void
        +setSecurityGuard(guardFn: Function) void
        +sendIPC(params: Object) IPCMessage
        +raiseInterrupt(irqParams: Object) InterruptRequest
        +setContextSwitchOverhead(ticks: number) void
        +executeClockCycle(tick: number) void
    }

    class SystemClock {
        +number currentTick
        +number intervalMs
        +boolean isRunning
        +step() number
        +start() void
        +pause() void
        +setFrequency(intervalMs: number) void
        +reset() void
    }

    class InterruptController {
        +List~InterruptRequest~ irqQueue
        +List~InterruptRequest~ irqHistory
        +Map~string, Function~ ivt
        +registerISR(irqCode: string, handlerFn: Function) void
        +raiseIRQ(irq: InterruptRequest) void
        +hasPendingIRQs() boolean
        +dequeueNextIRQ() InterruptRequest
    }

    class IPCBus {
        +Map~string, Function~ handlers
        +List~IPCMessage~ messageQueue
        +List~IPCMessage~ history
        +registerEndpoint(endpointName: string, handlerFn: Function) void
        +dispatch(message: IPCMessage, securityGuard: Function) IPCMessage
    }

    class IPCMessage {
        +string id
        +number timestamp
        +number tick
        +string sender
        +string receiver
        +string action
        +Object payload
        +string status
        +Object authContext
        +Object response
        +string errorReason
        +markAccepted() IPCMessage
        +markSuccess(responsePayload: Object) IPCMessage
        +markRejected(reason: string) IPCMessage
    }

    class ProcessManager {
        +Kernel kernel
        +Map~number, PCB~ pcbTable
        +string algorithm
        +number quantum
        +BankerAlgorithm banker
        +Map~string, Semaphore~ semaphores
        +handleIPC(msg: IPCMessage) Object
        +createProcess(params: Object) PCB
        +killProcess(pid: number, reason: string) PCB
        +blockProcess(pid: number, reason: string) PCB
        +wakeupProcess(pid: number) PCB
        +setSchedulerConfig(algorithm: string, quantum: number) Object
        +getQueues() Object
        +onClockTick() Object
    }

    class PCB {
        +number pid
        +string name
        +string appType
        +string state
        +number priority
        +number burstTime
        +number remainingTime
        +number cpuTimeUsed
        +number waitingTime
        +Object registers
        +Object memory
        +Object owner
        +stepExecution() void
    }

    class BankerAlgorithm {
        +List~string~ resourceNames
        +List~number~ total
        +List~number~ available
        +List~Object~ processes
        +getNeedMatrix() List~Object~
        +evaluateSafety(customProcs: List, customAvail: List) Object
        +requestResources(pid: number, requestVector: List~number~) Object
    }

    class MemoryManager {
        +Kernel kernel
        +number totalMemoryKB
        +number kernelReservedKB
        +string scheme
        +string fitAlgorithm
        +number lastFailedReqKB
        +List~MemoryPartition~ partitions
        +handleIPC(msg: IPCMessage) Object
        +publishStatusReport() IPCMessage
        +reconfigureMemory(scheme: string, fitAlgorithm: string) Object
        +allocateMemory(pid: number, processName: string, sizeKB: number) Object
        +freeMemory(pid: number) Object
        +coalesceFreeBlocks() void
        +validateMemoryAccess(pid: number, targetAddressKB: number) Object
        +getProcessRegion(pid: number) Object
        +verifyInvariants() boolean
        +getStatusReport() Object
        +calculateFragmentation() FragmentationReport
    }

    class MemoryPartition {
        +string id
        +number baseAddress
        +number sizeKB
        +boolean isKernel
        +boolean isOccupied
        +number allocatedPid
        +number requestedSizeKB
        +internalFragmentationKB() number
    }

    class FileManager {
        +Kernel kernel
        +string formatType
        +number blockSizeBytes
        +number totalBlocks
        +Map~string, FSNode~ nodes
        +List~Object~ fatTable
        +List~Object~ inodeTable
        +handleIPC(msg: IPCMessage) Object
        +formatFileSystem(formatType: string, blockSizeBytes: number) Object
        +createNode(params: Object) FSNode
        +readFile(path: string) FSNode
        +writeFile(path: string, newContent: string, newPermissions: string) FSNode
        +renameNode(path: string, newName: string) FSNode
        +deleteNode(path: string) Object
        +fsck(state: Object) List~string~
        +restoreState(state: Object) Object
    }

    class DeviceDriver {
        +Kernel kernel
        +DiskGeometry geometry
        +string diskAlgorithm
        +number currentHeadCylinder
        +List~DiskRequest~ requestQueue
        +Map~number, Object~ sectorTable
        +List~Object~ headHistory
        +number totalSeekDistance
        +DMAController dma
        +List~SimulatedSocket~ sockets
        +handleIPC(msg: IPCMessage) Object
        +updateDiskConfig(params: Object) Object
        +enqueueDiskRequest(params: Object) Object
        +computeScheduleOrder() List~DiskRequest~
        +computeSchedulePlan() Object
        +sendNetworkPacket(params: Object) Object
        +flushNetworkBuffers() List~SimulatedSocket~
        +receivePacket(params: Object) Object
        +exportState() Object
        +restoreState(state: Object) boolean
    }

    class SecurityController {
        +Kernel kernel
        +List~UserAccount~ users
        +UserAccount activeUser
        +List~Object~ aclMatrix
        +List~SecurityAuditLog~ auditLogs
        +handleIPC(msg: IPCMessage) Object
        +authenticate(username: string, password: string) UserAccount
        +validateIPCMessage(msg: IPCMessage) Object
        +simulateSecurityAttack(attackType: string) Object
        +recordAudit(params: Object) SecurityAuditLog
    }

    class PersistenceStore {
        +string storageKey
        +saveSnapshot(modules: Object) Object
        +loadSnapshot() Object
        +clearSnapshot() void
    }

    Kernel *-- "1" SystemClock
    Kernel *-- "1" InterruptController
    Kernel *-- "1" IPCBus
    IPCBus o-- "0..*" IPCMessage
    ProcessManager *-- "0..*" PCB
    ProcessManager *-- "1" BankerAlgorithm
    MemoryManager *-- "1..*" MemoryPartition
    Kernel <.. ProcessManager : se comunica vía IPCBus
    Kernel <.. MemoryManager : se comunica vía IPCBus
    Kernel <.. FileManager : se comunica vía IPCBus
    Kernel <.. DeviceDriver : se comunica vía IPCBus
    Kernel <.. SecurityController : valida ACL y audita
```

---

## V. MAPA DE NAVEGACIÓN WEB (UX/UI)

La interfaz web (`index.html`, `styles/main.css` y `src/ui/AppController.js`) adopta un sistema visual **GNOME / Libadwaita Adwaita Dark** (`--bg-window: #1E1E1E`, `--bg-view: #242424`, `--bg-header: #2A2A2A`, `--bg-card: #303030`) con acentos pastel diferenciados por módulo (`--accent-primary: #78AEED`). `AppController` se registra en el endpoint `UI_MONITOR` para recibir `IPC_MEM_STATUS_REPORT` y renderizar el diagrama de Gantt (`#gantt-chart`) directamente desde `kernel.cpuTimeline`.

```mermaid
flowchart TD
    Entry(["Carga de Simulación Web (index.html - Adwaita Dark)"]) --> Hydrate["PersistenceStore hidrata desde LocalStorage + IndexedDB (sectores y fsck)"]
    Hydrate --> Header["Headerbar Libadwaita del Minikernel:\n1. Reloj Maestro (Play / Pause / +1 Tick / Frecuencia ms / Overhead T_cs)\n2. Selector de Sesión Activa (ROOT / STANDARD / GUEST)\n3. Auditoría Anti-Fallas & Snapshot JSON"]

    Header --> NavTabs{"Navegación por los 5 Módulos del Minikernel"}

    NavTabs --> Tab1["Módulo 2.1: Procesos, PCB y Banquero\n- Crear Proceso (Compilado/Interpretado)\n- Selector RR (Quantum), Prioridades, SJF/SRTF\n- Colas en vivo + Diagrama de Gantt (cpuTimeline)\n- Inspector de Registros PCB (PC, SP, Acc, Base/Límite)\n- Matrices del Banquero (Allocation, Max, Need, Available)"]
    NavTabs --> Tab2["Módulo 2.2: Memoria y Fragmentación\n- Selector Estática (Fijas) vs Dinámica (Variables)\n- Selector First-Fit, Best-Fit, Worst-Fit\n- Mapa Gráfico de Bloques RAM vía IPC_MEM_STATUS_REPORT\n- Medidores de Fragmentación Interna, Externa y Alerta Crítica\n- Simulador de Acceso Base/Límite"]
    NavTabs --> Tab3["Módulo 2.3: Sistema de Archivos (FAT / Inodos)\n- Formateador (FAT vs Inodos, Bloque 512B/1KB/4KB)\n- Explorador Jerárquico (/, /bin, /etc, /home, /pub)\n- Operaciones CRUD + validación fsck()\n- Tabla Visual de Bloques FAT e Inodos"]
    NavTabs --> Tab4["Módulo 2.4: Entrada/Salida, Disco, DMA y Red\n- Geometría LBA/CHS (Cilindros, Pistas, Sectores, RPM)\n- Algoritmo de Brazo (FCFS, SSTF, SCAN, C-SCAN) + Comparativa\n- Lienzo del Recorrido del Cabezal y Distancia Seek\n- Canal DMA con CRC-32 e IRQ_DMA_DONE / IRQ_DMA_FAULT\n- Sockets TX/RX con fragmentación MTU"]
    NavTabs --> Tab5["Módulo 2.5: Seguridad, Matriz ACL y Auditoría\n- Autenticación de Perfiles (root, std_user, guest)\n- Tabla de Matriz de Control de Acceso (ACL)\n- Pruebas de Intrusión (RAM, Escalamiento, rwx, E/S directa)\n- Terminal CLI Interactiva y Bitácora Inmutable SecurityAuditLog"]

    Tab1 & Tab2 & Tab3 & Tab4 & Tab5 --> LiveIPC["Monitor Permanente del Bus IPC y Cola de Interrupciones (Tiempo Real)"]
```

---

## VI. MODELO DEL ESQUEMA RELACIONAL Y PERSISTENCIA (`LocalStorage` / `IndexedDB`)

La persistencia separa los metadatos ligeros (`LocalStorage`, incluyendo `DISK_CONFIGS`) de los registros volumétricos como `DISK_SECTORS` (`IndexedDB`), preservando los `checksum_crc32` de cada sector escrito por DMA:

```mermaid
erDiagram
    USERS ||--o{ PCB_PROCESSES : "ejecuta (owner)"
    USERS ||--o{ FS_NODES : "posee (owner)"
    USERS ||--o{ SECURITY_AUDIT_LOGS : "genera"
    USERS ||--o{ ACL_RULES : "sujeto_a"
    MEMORY_PARTITIONS ||--o| PCB_PROCESSES : "aloja_en_ram"
    FS_NODES ||--o{ FAT_BLOCKS : "encadena_clusters"
    FS_NODES ||--o| INODE_TABLE : "indexa_bloques"
    DISK_CONFIG ||--o{ DISK_REQUESTS : "planifica_cabezal"
    DISK_CONFIG ||--o{ DISK_SECTORS : "almacena_crc32"

    USERS {
        string userId PK
        int uid
        string username
        string role "ROOT | STANDARD | GUEST"
        string homeDir
        int memoryQuotaKB
    }

    ACL_RULES {
        string resourceDomain PK
        string description
        string rootPerms
        string standardPerms
        string guestPerms
    }

    PCB_PROCESSES {
        int pid PK
        string name
        string state "NEW | READY | RUNNING | BLOCKED | TERMINATED"
        int priority
        int burstTime
        int remainingTime
        int pcRegister
        int spRegister
        int accRegister
        int baseAddress
        int limitAddress
    }

    MEMORY_PARTITIONS {
        string id PK
        int baseAddress
        int sizeKB
        boolean isKernel
        boolean isOccupied
        int allocatedPid FK
        int requestedSizeKB
    }

    FS_NODES {
        string path PK
        string parentPath
        string name
        string type "FILE | DIRECTORY"
        int sizeBytes
        string owner FK
        string permissions "rwxr-xr-x"
        int firstBlock
        int inodeNumber
    }

    FAT_BLOCKS {
        int blockIndex PK
        string status "FREE | USED | EOF | RESERVED"
        int nextBlock
        string ownerPath FK
    }

    INODE_TABLE {
        int inodeNumber PK
        string ownerPath FK
        int sizeBytes
        string directBlocks
        int indirectBlock
    }

    DISK_CONFIG {
        int configId PK
        int cylinders
        int tracksPerCylinder
        int sectorsPerTrack
        int rpm
        string diskAlgorithm "FCFS | SSTF | SCAN | C-SCAN"
        int currentHeadCylinder
    }

    DISK_SECTORS {
        int lba PK
        int cylinder
        int track
        int sector
        string checksum_crc32
        string raw_data_bytes
    }

    SECURITY_AUDIT_LOGS {
        int seq PK
        int tick
        string timestamp
        string eventType
        string severity "INFO | WARNING | CRITICAL"
        string username FK
        string role
        string action
        string verdict "ALLOW | DENY"
        string prevHash
        string hash
    }
```

---

## VII. VERIFICACIÓN DE CONSISTENCIA Y RESULTADOS DE PRUEBA

La Tabla II enlaza cada módulo con su archivo fuente y los casos verificados por la batería `tests/verify_minikernel.js`, cuya ejecución tras la última integración reportó `ALL TESTS PASSED: { ipcMessagesDispatched: 74, auditLogCount: 4, verifiedDomIds: 100 }`.

| Módulo / Artefacto | Clase UML Nominal | Archivo Fuente Implementado | Casos de Uso Cubiertos | Requerimientos Verificados |
| :--- | :--- | :--- | :--- | :--- |
| **Protocolo y Bus IPC** | `IPCMessage`, `IPCBus`, `InterruptRequest` | `src/core/IPCMessage.js` | `CU-01`, `CU-02` | `RF-03`, `RF-05`, `RF-06`, `RNF-01` |
| **Núcleo Microkernel** | `Kernel`, `SystemClock`, `InterruptController` | `src/core/Kernel.js` | `CU-01`, `CU-02` | `RF-01`, `RF-02`, `RF-04`, `RNF-02` |
| **Módulo 2.1 Procesos** | `ProcessManager`, `PCB`, `BankerAlgorithm`, `Semaphore` | `src/servers/ProcessManager.js` | `CU-03`, `CU-04` | `RF-07` a `RF-13`, `RNF-04` |
| **Módulo 2.2 Memoria** | `MemoryManager`, `MemoryPartition`, `FragmentationReport` | `src/servers/MemoryManager.js` | `CU-05` | `RF-14` a `RF-16`, `RNF-05`, `RNF-06` |
| **Módulo 2.3 Archivos** | `FileManager`, `FSNode` | `src/servers/FileManager.js` | `CU-06` | `RF-17` a `RF-19`, `RNF-07` |
| **Módulo 2.4 E/S y Red** | `DeviceDriver`, `DiskGeometry`, `DMAController`, `SimulatedSocket` | `src/servers/DeviceDriver.js` | `CU-07`, `CU-08` | `RF-20` a `RF-23`, `RNF-08` |
| **Módulo 2.5 Seguridad** | `SecurityController`, `UserAccount`, `SecurityAuditLog` | `src/servers/SecurityController.js` | `CU-09`, `CU-10` | `RF-25` a `RF-30`, `RNF-10`, `RNF-11` |
| **Persistencia Local** | `PersistenceStore` | `src/persistence/PersistenceStore.js` | `CU-06`, `CU-09`, `CU-10` | `RF-24`, `RNF-09` |
| **Integración Web & QA** | `AppController` | `src/ui/AppController.js`, `index.html`, `styles/main.css` | `CU-01` a `CU-10` | `RNF-03`, `RNF-12` |

---

## VIII. CONGRUENCIA Y ANÁLISIS DE DIFERENCIAS FRENTE A LA PRIMERA ENTREGA

El proyecto partió de la línea base formulada en el documento de avance inicial (`docs/PRIMERA_ENTREGA_SO (1).pdf`) y en el modelo entidad-relación (`ModeloER/minikernel_esquema.dbml`). Si bien la arquitectura mandatoria de microkernel con cinco servidores desacoplados se mantuvo intacta entre la Primera Entrega y el repositorio final (`src/`), la implementación en JavaScript ES6 y la verificación cruzada exigida por la guía introdujeron ajustes concretos en granularidad de requerimientos, nomenclatura de clases, capacidades de bajo nivel y estrategia de persistencia. La Tabla III resume estas diferencias.

| Dimensión | Primera Entrega (`PRIMERA_ENTREGA_SO`) y `ModeloER` | Repositorio Final (`src/`, `tests/`, `index.html`) | Justificación Técnica del Cambio |
| :--- | :--- | :--- | :--- |
| **Catálogo de Requerimientos y Casos de Uso** | `41 RF` (`RF-01` a `RF-41`), `14 RNF` (`RNF-01` a `RNF-14`) y `12 CU` (`CU-01` a `CU-12`). | `30 RF` (`RF-01` a `RF-30`), `12 RNF` (`RNF-01` a `RNF-12`) y `10 CU` (`CU-01` a `CU-10`). | Consolidación de operaciones atómicas (por ejemplo, agrupar crear, leer, renombrar y eliminar nodos de `RF-23`..`RF-26` en `RF-19`, y unificar `RF-05`..`RF-07` de planificación CPU en `RF-09`) para mantener trazabilidad 1:1 con `tests/verify_minikernel.js` sin perder cobertura funcional. |
| **Nomenclatura y Descomposición de Clases** | Servidores nombrados `ProcessServer`, `MemoryServer`, `FileServer` e `IOServer`; `Kernel` con `Scheduler` acoplado; `User` y `AuditEvent`. | `Kernel`, `SystemClock`, `InterruptController`, `IPCBus`, `IPCMessage`, `ProcessManager`, `MemoryManager`, `FileManager`, `DeviceDriver`, `SecurityController`, `UserAccount`, `SecurityAuditLog`, `PersistenceStore` y `AppController`. | Separación explícita entre los nombres de endpoints en el bus (`PROCESS_SERVER`, `MEMORY_SERVER`, `FS_SERVER`, `IO_SERVER`, `SECURITY_SERVER`, `UI_MONITOR`) y las clases ES6 que implementan cada servidor, ajustándose a las clases obligatorias exigidas en la Sección 3 de la guía (`Kernel`, `PCB`, `MemoryManager`, `FileManager`, `DeviceDriver`, `SecurityController`, `IPCMessage`). |
| **Núcleo y Planificación** | `Scheduler` modelado dentro del diagrama cercano a `Kernel`; métricas básicas de CPU y overhead de cambio de contexto. | Política algorítmica encapsulada en `ProcessManager`; `Kernel` conserva solo `SystemClock`, `InterruptController`, `IPCBus`, contador $T_{cs} \in [0, 10]$ y `cpuTimeline` (ventana de 400 ticks). | En la Primera Entrega la ubicación de `Scheduler` dejaba ambigua la frontera entre mecanismo y política. Trasladar la selección del siguiente `PID` a `ProcessManager` y limitar `Kernel` al cambio de contexto y trazado Gantt elimina el acoplamiento del núcleo. |
| **Memoria y Protección DMA** | Esquemas estático y dinámico (`First/Best/Worst-Fit`) con cálculo de fragmentación interna y externa. | Añade bloqueo `ERR_SCHEME_CHANGE_BLOCKED` con procesos activos, invariantes en tiempo de ejecución (`MemoryManager.verifyInvariants()`), consulta `MEM_QUERY_REGION` para DMA y reporte `IPC_MEM_STATUS_REPORT` hacia `UI_MONITOR`. | En el avance inicial no se contemplaba la verificación de fronteras físicas durante transferencias DMA. Sin `MEM_QUERY_REGION`, `DeviceDriver` habría tenido que leer las particiones de `MemoryManager` por referencia directa, violando `RNF-01`. |
| **Archivos, Disco y Red** | Árbol `FSNode`, formato `FAT`/Inodos, geometría básica, `FCFS/SSTF/SCAN/C-SCAN`, DMA y buffers simples de socket. | Añade conversión biyectiva `lbaToCHS()`/`chsToLBA()`, checksum `crc32` por sector y fragmento de red, validación `fsck()` en `FileManager`, fragmentación por `mtuBytes` y errores `-EINVAL` / `-ECONNREFUSED`. | Al integrar las ramas `sofia` y `main` (commit `4217697`), se requería garantizar integridad de bloques entre `FileManager` y `DeviceDriver` mediante el contrato `logicalBlock`/`blockSizeBytes`/`byteCount`/`data`, evitando escrituras corruptas tras cambios de geometría o importación de snapshots. |
| **Seguridad y Autenticación** | Entidad `User` con `passwordHash`, `salt`, `intentosFallidos`, `bloqueadoHasta` y método `lockUser()`. | `UserAccount` en `SecurityController.js` valida credenciales en memoria con `uid`, `homeDir` y `memoryQuotaKB`; `SecurityAuditLog` usa `Object.freeze()` y hash FNV-1a encadenado (`prevHash` $\rightarrow$ `hash`). | Se priorizó la mediación pre-despacho en `IPCBus` (*Reference Monitor*), el control de cuotas de RAM y la inmutabilidad forense de la bitácora sobre el bloqueo temporal por intentos fallidos, dado que la aplicación opera localmente en el navegador sin servidor de autenticación externo. |
| **Persistencia y Escenarios** | Tablas relacionales SQLite (`ModeloER/minikernel_esquema.dbml`), incluyendo `Scenario`, `ScenarioProcess`, `SimulationConfig`, `sesion` y `mensaje_ipc`. | Persistencia híbrida en `PersistenceStore.js`: `LocalStorage` (estado ligero y `minikernel_disk_config`) e `IndexedDB` (`UDMinikernelDB_2026` v2 para `snapshots`, `disk_configs`, `disk_sectors` y `system_logs`). | Ejecutar SQLite completo en cliente añadía complejidad innecesaria sin backend. Por lo tanto, el modelo relacional se conserva como especificación conceptual en `ModeloER/`, mientras `PersistenceStore` materializa la persistencia real en almacenamiento nativo del navegador; los escenarios predefinidos de `Scenario` no se persisten como tabla aparte, sino que se cargan desde el controlador de UI y pruebas. |

### A. Trazabilidad Consolidada desde la Primera Entrega

La consolidación de 41 a 30 requerimientos funcionales y de 12 a 10 casos de uso no suprimió capacidades especificadas en la Primera Entrega, salvo el bloqueo temporal de cuenta (`lockUser()`) y las tablas de escenarios predefinidos en SQLite. En particular:

1. **Núcleo y Despacho (`RF-01` a `RF-03` y `RF-41` de Entrega 1):** Quedaron cubiertos en `RF-01` a `RF-06` y `CU-01`/`CU-02` del informe final, ampliados con la mediación ACL pre-despacho en `IPCBus` y la vectorización priorizada de interrupciones en `InterruptController`.
2. **Procesos y Concurrencia (`RF-04` a `RF-14` de Entrega 1):** Se mapearon hacia `RF-07` a `RF-13` y `CU-03`/`CU-04` (creación de `PCB`, algoritmos `RR`, `PRIORITY_PREEMPTIVE` y `SRTF`, semáforos `WAIT`/`SIGNAL`, Algoritmo del Banquero y métricas de cambio de contexto $T_{cs}$).
3. **Memoria, Archivos, E/S y Seguridad (`RF-15` a `RF-40` de Entrega 1):** Convergieron en `RF-14` a `RF-30` y `CU-05` a `CU-10`, incorporando además las verificaciones de integridad (`verifyInvariants()`, `fsck()`, `crc32`, `DMA_MEM_FAULT`) exigidas al pasar del diseño conceptual en papel a código ejecutable.

---

## IX. CONCLUSIONES Y COMPROMISOS DE DISEÑO

1. El aislamiento por `IPCBus` sobrevivió a una fusión real de ramas con cambios profundos en tres subsistemas (`FileManager`, `DeviceDriver` y `MemoryManager`) sin introducir dependencias directas entre servidores. El costo de esa disciplina es un mayor volumen de contratos explícitos (`MEM_QUERY_REGION`, `IPC_MEM_STATUS_REPORT`, `logicalBlock`/`blockSizeBytes`), pero cualquier violación queda trazada en el bus en lugar de ocultarse detrás de llamadas entre clases.
2. Algunas restricciones de seguridad y consistencia tuvieron que resolverse bloqueando transiciones antes que ocultándolas: `MemoryManager` rechaza cambiar de esquema con `ERR_SCHEME_CHANGE_BLOCKED` mientras haya procesos activos, `DeviceDriver` descarta `sectorTable` cuando cambia la geometría física del disco y `FileManager` impide montar un snapshot si `fsck()` reporta corrupción.
3. Persisten compromisos propios de una simulación web en JavaScript de un solo hilo y de la transición desde la Primera Entrega: `Kernel.sendIPC()` es sincrónico dentro del ciclo de reloj, `UserAccount` no implementa bloqueo temporal por intentos fallidos (`lockUser()`), y la persistencia de sectores pesados depende de transacciones asíncronas en `IndexedDB` (`PersistenceStore`) en lugar de un motor relacional SQLite en cliente.

---

## REFERENCIAS (NORMA IEEE)

[1] A. S. Tanenbaum and H. Bos, *Modern Operating Systems*, 5th ed. Boston, MA, USA: Pearson, 2022.  
[2] A. Silberschatz, P. B. Galvin, and G. Gagne, *Operating System Concepts*, 10th ed. Hoboken, NJ, USA: Wiley, 2018.  
[3] J. Liedtke, "On micro-kernel construction," in *Proc. 15th ACM Symp. Operating Systems Principles (SOSP)*, Copper Mountain, CO, USA, 1995, pp. 237–250.  
[4] E. W. Dijkstra, "Cooperating sequential processes," in *Programming Languages*, F. Genuys, Ed. New York, NY, USA: Academic Press, 1968, pp. 43–112.  
[5] W. Stallings, *Operating Systems: Internals and Design Principles*, 9th ed. Harlow, U.K.: Pearson Education, 2018.
