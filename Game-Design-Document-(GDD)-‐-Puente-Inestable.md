# Game Design Document (GDD) - Puente Inestable

## 1. Resumen del Juego
**Género:** Party Game, Cooperativo

**Plataforma:** PC, Consolas (opcional)

**Jugadores:** 2-4 (local u online)

**Objetivo:** Los jugadores deben cruzar un puente inestable sin caer al vacío. El puente se mueve según la distribución del peso de los personajes. Se requieren coordinación y equilibrio para avanzar sin que el puente se incline demasiado.

## 2. Mecánicas de Juego

### 2.1. Movimiento del Personaje
- **Desplazamiento:** Los jugadores pueden moverse en las cuatro direcciones (izquierda, derecha, adelante, atrás).
- **Velocidad:** Movimientos con velocidad media, sin aceleración brusca.
- **Peso del jugador:** Cada personaje afecta la inclinación del puente según su posición.
- **Salto:** No hay salto. Se trata de caminar y equilibrar el puente.

### 2.2. Física del Puente
- **Inclinación Dinámica:** Se calcula en tiempo real según la cantidad de jugadores en cada zona.
- **Oscilación Natural:** Se mantiene un ligero balanceo incluso si los jugadores están quietos.
- **Rotura y Pérdida:** Si el puente se inclina demasiado, los jugadores caen y reaparecen en un punto de control (o pierden si no hay vidas restantes).

### 2.3. Cooperación
- **Peso Compartido:** Los jugadores deben comunicarse para distribuirse correctamente.
- **Puntos de Control:** Al llegar a ciertas zonas, los jugadores pueden reaparecer ahí si caen.
- **Tiempo Límite:** Algunos niveles pueden tener un cronómetro para aumentar la tensión.

## 3. Diseño de Niveles

### 3.1. Tipos de Niveles
Cada nivel tiene una temática y variaciones en la mecánica del puente:
1. **Bosque** - Puente de madera con balanceo ligero.
2. **Cueva** - Puente de piedra con secciones que se derrumban.
3. **Ciudad Futurista** - Plataforma flotante con fluctuaciones de gravedad.
4. **Volcán** - Puente de roca con secciones que explotan.
5. **Hielo** - Superficie resbaladiza con movimiento inercial.

### 3.2. Elementos del Entorno
- **Obstáculos Dinámicos:** Ráfagas de viento, caída de rocas, trampas.
- **Zonas de Descanso:** Pequeñas plataformas donde el puente no se mueve.
- **Puntos de Control:** Estaciones intermedias para continuar en caso de caída.

## 4. Dirección Artística

### 4.1. Estilo Visual
- **Gráficos Coloridos:** Inspirado en juegos de fiesta y plataformas.
- **Modelado Low-Poly:** Estética simplificada para mantener claridad visual.
- **Animaciones Exageradas:** Expresividad para reforzar el humor del juego.

### 4.2. UI/UX
- **HUD Minimalista:** Muestra el tiempo restante, número de intentos y un contador de distancia recorrida.
- **Menús:**
  - **Pantalla de Inicio:** Contiene opciones de "Jugar", "Opciones" y "Salir".
  - **Selección de Nivel:** Los jugadores pueden elegir el escenario en el que jugarán.
  - **Menú de Pausa:** Permite reanudar, reiniciar o salir de la partida.
  - **Pantalla de Resultados:** Muestra estadísticas del juego, como tiempo total, número de caídas y rendimiento en equipo.

## 5. Programación

### 5.1. Física y Movimiento
- Implementar un sistema de física que calcule en tiempo real el balanceo del puente.
- Ajustar el desplazamiento de los jugadores para evitar errores de colisión con el puente.
- Sincronización del puente en partidas multijugador para evitar desincronización.

### 5.2. Inteligencia Artificial (Opcional para Modo Single Player)
- Implementar bots que simulen el comportamiento de jugadores reales.
- Los bots deben moverse de forma reactiva para equilibrar el puente.

### 5.3. Multijugador Online
- Implementación de sincronización de posiciones con lag mínimo.
- Uso de servidores o conexión P2P según la infraestructura elegida.
- Chat de texto o ping de señales para comunicación entre jugadores.

## 6. Sonido y Música

### 6.1. Música
- Canciones dinámicas que aumentan en intensidad según la inclinación del puente.
- Estilo variado según la temática del nivel.

### 6.2. Efectos de Sonido
- Sonidos de madera crujiendo, metal doblándose, hielo resbalando.
- Voces o gritos de los personajes cuando están a punto de caer.

## 7. Plan de Desarrollo

### 7.1. Etapas
1. **Prototipo:** Implementar la física del puente y el movimiento del jugador.
2. **Pruebas Internas:** Ajustar la dificultad y balance del juego.
3. **Arte y Animaciones:** Integración de modelos y efectos visuales.
4. **Multijugador:** Sincronización de estados y pruebas de conexión.
5. **Pulido y Optimización:** Corrección de errores y mejoras de rendimiento.
6. **Publicación y Marketing:** Lanzamiento en plataformas y promoción del juego.

### 7.2. Recursos Necesarios
- **Diseñadores de niveles:** Creación de mapas con diferentes mecánicas.
- **Artistas 3D:** Modelado de personajes, escenarios y animaciones.
- **Programadores:** Implementación de física, movimiento y multijugador.
- **Compositores y Sonidistas:** Creación de música y efectos de sonido.

## 6. Monetización

- Publicación en **Itch.io** (gratuito, con opción de pago voluntario).
- Publicación en **Steam** ($100 USD por juego, 30% de comisión en ventas).
- Posibles fuentes de financiación:
  - Crowdfunding (Kickstarter, Indiegogo).
  - Preventas y acceso anticipado.
  - Programas de incubadoras y subvenciones.
  - Merchandising y contenido adicional descargable.

## 7. Planificación y Recursos

### 7.1. Estimación de Recursos
| Recurso          | Cantidad | Costo Estimado |
|-----------------|---------|---------------|
| Desarrollo      | 6 meses | $5,000 USD    |
| Arte y Animación | 4 meses | $3,000 USD    |
| Sonido          | 3 meses | $2,000 USD    |
| Marketing       | 2 meses | $1,500 USD    |
| Publicación     | -       | $100 USD (Steam) |
| **Total**       | -       | **$11,600 USD** |

### 7.2. Viabilidad
El proyecto es viable con un equipo pequeño y con estrategias de financiación adecuadas, como crowdfunding y acceso anticipado en plataformas digitales.

### 7.3. Mantenimiento de Calidad
- Pruebas de jugabilidad frecuentes para balancear la dificultad.
- Revisión de feedback de jugadores en fases de prueba.
- Actualizaciones post-lanzamiento para corregir errores y mejorar la experiencia.

## 8. Análisis DAFO

| **Fortalezas**                           | **Oportunidades**                       |
|------------------------------------------|-----------------------------------------|
| Concepto original y cooperativo.        | Expansión con contenido descargable.    |
| Mecánicas basadas en la física.         | Crecimiento en plataformas digitales.   |
| Estilo artístico atractivo.              | Apoyo de la comunidad indie.           |

| **Debilidades**                          | **Amenazas**                            |
|------------------------------------------|-----------------------------------------|
| Recursos limitados para marketing.      | Competencia con otros juegos indie.    |
| Equipo pequeño de desarrollo.           | Dificultad en la monetización.         |
| Requiere pruebas constantes.            | Riesgo de baja visibilidad en Steam.   |

## 9. Conclusión

"Puente Inestable" es un juego cooperativo basado en mecánicas de equilibrio y coordinación. Con un enfoque en accesibilidad y diversión, el proyecto tiene potencial para destacar en el mercado indie. Con una estrategia de financiación adecuada y una planificación eficiente, puede convertirse en una experiencia única y exitosa para los jugadores.
