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




