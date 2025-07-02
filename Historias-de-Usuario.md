## Historias de Usuario

**HU-001: Registro de Usuario**
- **Como** nuevo usuario
- **Quiero** registrarme en la plataforma con un nombre de usuario único
- **Para** poder acceder a los juegos multijugador y guardar mi progreso

**Criterios de Aceptación**:
- [ ] El usuario puede ingresar un nombre de usuario de 3-15 caracteres alfanuméricos
- [ ] El sistema valida que el nombre de usuario no esté en uso y también el correo electrónico
- [ ] El usuario recibe confirmación visual del registro exitoso
- [ ] El usuario es redirigido automáticamente al lobby principal
- [ ] El sistema guarda el usuario en la base de datos

**HU-002: Acceso al Lobby**
- **Como** usuario registrado
- **Quiero** acceder al lobby principal
- **Para** ver las salas disponibles y unirme a partidas

**Criterios de Aceptación**:
- [ ] El usuario puede ingresar su nombre de usuario para acceder
- [ ] El sistema muestra la lista de salas activas en tiempo real
- [ ] El usuario puede ver el número de jugadores en cada sala
- [ ] El usuario puede ver el modo de juego de cada sala
- [ ] La interfaz se actualiza automáticamente cuando cambian las salas disponibles


**HU-003: Crear Sala de Juego**
- **Como** usuario en el lobby
- **Quiero** crear una nueva sala de juego
- **Para** iniciar una partida con configuraciones específicas

**Criterios de Aceptación**:
- [ ] El usuario puede seleccionar el modo de juego (Competitivo, Equipos, Colaborativo)
- [ ] El usuario puede establecer el número máximo de jugadores (2-4)
- [ ] El usuario puede configurar el objetivo de puntuación 
- [ ] La sala se crea inmediatamente y aparece en el lobby
- [ ] El creador de la sala se convierte automáticamente en el host

**HU-004: Unirse a Sala Existente**
- **Como** usuario en el lobby
- **Quiero** unirme a una sala existente
- **Para** participar en una partida con otros jugadores

**Criterios de Aceptación**:
- [ ] El usuario puede hacer clic en cualquier sala disponible para unirse
- [ ] El sistema verifica que la sala no esté llena
- [ ] El usuario aparece inmediatamente en la lista de jugadores de la sala
- [ ] Todos los jugadores en la sala ven la actualización en tiempo real
- [ ] El usuario puede ver la configuración de la sala antes de que inicie el juego


**HU-005: Partida Competitiva Básica**
- **Como** jugador en modo competitivo
- **Quiero** controlar mi serpiente para recolectar frutas y crecer
- **Para** alcanzar el objetivo de puntuación antes que mis rivales

**Criterios de Aceptación**:
- [ ] El jugador controla su serpiente con las teclas de dirección (↑↓←→)
- [ ] La serpiente se mueve continuamente en la dirección seleccionada
- [ ] Al recolectar una fruta, la serpiente crece un segmento y gana x puntos
- [ ] Las frutas aparecen aleatoriamente cada 2-3 segundos
- [ ] El marcador se actualiza en tiempo real para todos los jugadores
- [ ] La partida termina cuando un jugador alcanza el objetivo o todos menos uno son eliminados

**HU-006: Eliminación por Colisión**
- **Como** jugador en modo competitivo
- **Quiero** que las colisiones eliminen serpientes
- **Para** tener una mecánica de riesgo/recompensa en el juego

**Criterios de Aceptación**:
- [ ] Una serpiente muere al chocar con las paredes del mapa
- [ ] Una serpiente muere al chocar con el cuerpo de otra serpiente (incluyendo la propia)
- [ ] Al morir, la serpiente desaparece inmediatamente del mapa
- [ ] El jugador eliminado puede observar el resto de la partida
- [ ] Los demás jugadores son notificados visualmente de la eliminación

**HU-007: Power-ups Básicos**
- **Como** jugador en modo competitivo
- **Quiero** usar power-ups estratégicamente
- **Para** obtener ventajas sobre mis rivales

**Criterios de Aceptación**:
- [ ] Los power-ups aparecen aleatoriamente en el mapa cada x segundos
- [ ] Existen 3 tipos de power-ups: Velocidad (5 seg), Escudo (3 seg), Bomba (uso inmediato)
- [ ] El power-up se activa automáticamente al ser recolectado
- [ ] Los efectos visuales indican claramente qué power-up está activo
- [ ] Solo puede estar activo un power-up por serpiente a la vez


**HU-008: Chat Rápido**
- **Como** jugador en cualquier modo
- **Quiero** comunicarme rápidamente con otros jugadores
- **Para** coordinar estrategias o expresar emociones

**Criterios de Aceptación**:
- [ ] El jugador puede enviar mensajes predefinidos con shortcuts de teclado
- [ ] Los mensajes incluyen: "¡Ayuda!" (H), "¡Bien hecho!" (B), "¡Ve allí!" (V)
- [ ] Los mensajes aparecen como burbujas sobre las serpientes por 3 segundos
- [ ] Los mensajes son visibles para todos los jugadores en la partida
- [ ] Los mensajes no interfieren con el control de la serpiente


**HU-009: Fin de Partida**
- **Como** jugador
- **Quiero** ver los resultados de la partida claramente
- **Para** entender mi desempeño y el de otros jugadores

**Criterios de Aceptación**:
- [ ] La partida termina cuando se cumple el objetivo o solo queda un jugador vivo
- [ ] Se muestra una pantalla de resultados con estadísticas de todos los jugadores
- [ ] Las estadísticas incluyen: puntos obtenidos y frutas recolectadas
- [ ] Se declara un ganador claramente visible
- [ ] Los jugadores pueden volver al lobby o iniciar una nueva partida

**HU-010: Retorno al Lobby**
- **Como** jugador que terminó una partida
- **Quiero** regresar al lobby fácilmente
- **Para** unirme a otra partida o crear una nueva sala

**Criterios de Aceptación**:
- [ ] Existe un botón "Volver al Lobby" visible en la pantalla de resultados
- [ ] Al hacer clic, el jugador regresa inmediatamente al lobby principal
- [ ] La sala de juego se limpia automáticamente si todos los jugadores se van
- [ ] El estado del lobby se actualiza para mostrar al jugador como disponible


**HU‑011: Visualizar Perfil con Estadísticas Básicas**
- **Como** jugador
- **Quiero** acceder a mi perfil de usuario desde el lobby
- **Para** consultar mis estadísticas generales y ver mi progreso

**Criterios de Aceptación**:

- [ ] El jugador puede abrir su perfil desde el menú del lobby mediante un botón “Mi Perfil”.
- [ ] La vista de perfil muestra al menos:
    Número de partidas jugadas,
    Partidas ganadas (o ratio de victorias),
    Puntaje total acumulado,
    Mejor puntuación en una sola partida.
- [ ] Los datos se obtienen del histórico de partidas de la base de datos y se actualizan en tiempo real tras cada partida.
- [ ] La interfaz muestra los valores en texto y con gráficas sencillas (por ejemplo, un pequeño gráfico de barras para comparativo de puntuaciones).
- [ ] Hay un botón “Cerrar” o “Volver al lobby” para regresar rápidamente.