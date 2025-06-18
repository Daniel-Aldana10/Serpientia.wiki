# Snake Arena: Serpientia

## Autor
Daniel Aldana

## Resumen

Snake Arena es una aplicación web multijugador que reimagina el clásico juego Snake agregando colaboración en tiempo real y múltiples modos de juego. La plataforma permite a 2-4 usuarios jugar simultáneamente en diferentes modalidades: competitivo individual, equipos cooperativos, y modo colaborativo puro. El sistema utiliza WebSockets para garantizar sincronización en tiempo real, donde los jugadores pueden interactuar simultáneamente en el mismo espacio de juego, recolectar recursos, usar power-ups, y coordinar estrategias para alcanzar objetivos comunes o competir entre sí.

## Descripción

### Antecedentes

El juego Snake, creado en los años 70 y popularizado por Nokia en los 90, ha sido tradicionalmente una experiencia individual donde un solo jugador controla una serpiente que debe recolectar alimentos mientras evita colisionar consigo misma o con las paredes. A pesar de su simplicidad, este juego ha mantenido su popularidad debido a su mecánica adictiva y fácil comprensión.

Sin embargo, en la era actual de la conectividad digital y los juegos sociales, existe una oportunidad de evolucionar este concepto clásico hacia una experiencia colaborativa y multijugador que mantenga la esencia del juego original pero agregue dimensiones sociales y estratégicas más complejas.

### Problema que se Resuelve

**Problema Principal**: Los juegos clásicos como Snake carecen de experiencias colaborativas en tiempo real que permitan a múltiples usuarios trabajar juntos o competir de manera sincronizada.

**Problemas Específicos**:
1. **Falta de interacción social**: Snake tradicional es una experiencia solitaria
2. **Limitaciones de rejugabilidad**: Una vez dominado, el juego pierde interés
3. **Ausencia de estrategia colaborativa**: No existen mecánicas que fomenten el trabajo en equipo
4. **Experiencia estática**: Siempre el mismo objetivo y mecánicas

### Solución Propuesta

Snake Arena transforma el concepto tradicional en una plataforma multijugador con tres modos de juego distintos:

1. **Modo Competitivo**: 2-4 jugadores compiten por eliminar rivales o alcanzar objetivos de puntuación
2. **Modo Equipos**: 2 equipos de 2 jugadores colaboran internamente mientras compiten entre equipos
3. **Modo Colaborativo**: Todos los jugadores trabajan juntos para superar desafíos y completar objetivos comunes

### Valor Agregado

- **Colaboración en tiempo real**: Múltiples jugadores interactúan simultáneamente en el mismo espacio
- **Variedad de experiencias**: Tres modos distintos que ofrecen diferentes tipos de diversión
- **Sistema de power-ups**: Elementos estratégicos que añaden profundidad al gameplay
- **Comunicación integrada**: Chat rápido para coordinación entre jugadores
- **Progresión**: Sistema de experiencia y logros que mantiene el interés a largo plazo

### Arquitectura del Sistema

https://miro.com/app/board/uXjVInOGQFM=/

### Tecnologías Propuestas

- **Frontend**: React con TypeScript y Phaser 
- **Backend**: Java con Spring Boot 
- **Base de Datos**: PostgreSQL: usuarios, partidas finalizadas y estadísticas históricas. Redis: Estado transitorio de cada sala de juego (posición de serpientes, power‑ups).
- **Despliegue**: AWS.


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

