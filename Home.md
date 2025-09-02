<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🎮 Videojuego 3D nada definido por el momento</h1>

<p><img src="https://img.shields.io/badge/Python-3.7+-blue.svg" alt="Python">
<img src="https://img.shields.io/badge/Pygame-2.5.2-green.svg" alt="Pygame">
<img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License"></p>
<p><em>Un motor 3D con Python y Pygame</em></p>

<hr>
<h2>🌟 Características Principales</h2>
<ul>
<li><strong>🎯 Motor 3D Completo</strong> - Renderizado 3D usando raycasting clásico</li>
<li><strong>🗺️ Mundo Expansivo</strong> - Mapa 20x20 con laberintos y salas interconectadas</li>
<li><strong>🏃‍♂️ Sistema de Movimiento</strong> - Caminar, correr con stamina y movimiento lateral</li>
<li><strong>📊 Interfaz Rica</strong> - HUD con stamina, minimapa y controles visuales</li>
</ul>
<hr>
<h2>🚀 Instalación</h2>
<h3><strong>Requisitos</strong></h3>
<ul>
<li>Python 3.7 o superior</li>
<li>Pygame 2.5.2</li>
</ul>
<h3><strong>Instalación Rápida</strong></h3>
<pre><code class="language-bash"># Clonar el repositorio
git clone https://github.com/DiegoLizarraga/juego-3d-python.git
cd juego-3d-python

# Instalar dependencias
pip install -r requirements.txt

# Ejecutar el juego
python main.py
</code></pre>
<hr>
<h2>🎮 Controles</h2>

Tecla | Acción
-- | --
W / ↑ | Avanzar
S / ↓ | Retroceder
A / ← | Girar izquierda
D / → | Girar derecha
Q | Moverse lateralmente izquierda
E | Moverse lateralmente derecha
SHIFT | Correr (consume stamina)
ESC | Salir


<hr>
<h2>🛠️ Tecnología</h2>
<ul>
<li><strong>Lenguaje</strong>: Python 3.7+</li>
<li><strong>Gráficos</strong>: Pygame 2.5.2</li>
<li><strong>Técnica</strong>: Raycasting para renderizado 3D</li>
<li><strong>Arquitectura</strong>: Programación orientada a objetos</li>
</ul>
<hr>
<h2>🔧 Personalización</h2>
<h3><strong>Modificar el Mapa</strong></h3>
<pre><code class="language-python"># Editar en main.py
WORLD_MAP = [
    [1, 1, 1, 1, 1],  # 1 = Pared básica
    [1, 0, 0, 2, 1],  # 2 = Pared especial
    [1, 0, 0, 0, 1],  # 0 = Espacio vacío
    [1, 2, 0, 0, 1],
    [1, 1, 1, 1, 1],
]
</code></pre>
<h3><strong>Personalizar Velocidades</strong></h3>
<pre><code class="language-python">PLAYER_SPEED = 2.5  # Velocidad al caminar
RUN_SPEED = 4.5     # Velocidad al correr
TURN_SPEED = 3      # Velocidad de rotación
</code></pre>
<hr>
<h2>🚀 Desarrollo</h2>
<h3><strong>Versión Actual (0.1)</strong></h3>
<ul>
<li>[x] Motor 3D básico con raycasting</li>
<li>[x] Sistema de movimiento completo</li>
<li>[x] Mapa expansivo 20x20</li>
<li>[x] Sistema de stamina</li>
<li>[x] Interfaz de usuario</li>
<li>[x] Minimapa en tiempo real</li>
<li>[x] Detección de colisiones</li>
<img width="993" height="749" alt="Captura de pantalla 2025-09-01 125131" src="https://github.com/user-attachments/assets/3c582330-03db-4ac9-91e9-4f1cc20ca2ae" />
</ul>
### **Versión 0.2 - Simulador de Graffiti**

- [x] **Transformación completa** - De explorador 3D a simulador de graffiti urbano
- [x] **Mapa de barrio** - Diseño realista con casitas y calles para explorar
- [x] **Sistema de graffiti** - Rayar paredes con tecla Z y 8 colores de spray
- [x] **Estética urbana** - Paleta blanca/gris que resalta los graffitis coloridos
- [x] **Interfaz rediseñada** - UI reorganizada en las cuatro esquinas de la pantalla
- [x] **Patrones aleatorios** - Cada graffiti es único (puntos, líneas, salpicaduras)
- [x] **Sistema persistente** - Los graffitis permanecen en el mundo
- [x] **Preview de colores** - Visualización en tiempo real del spray seleccionado
- [x] **Contador de arte** - Seguimiento del progreso creativo del jugador
<img width="997" height="749" alt="Captura de pantalla 2025-09-01 221936" src="https://github.com/user-attachments/assets/34c274f5-da0d-4fd7-831c-b715fb6a5e79" />


*Vista del simulador mostrando el barrio con graffitis coloridos en las paredes*

<hr>
<h2>🤝 Contribución</h2>
<p>¡Las contribuciones son bienvenidas!</p>
<ol>
<li>Fork el repositorio</li>
<li>Crea una rama para tu característica</li>
<li>Commit tus cambios</li>
<li>Push a la rama</li>
<li>Crea un Pull Request</li>
</ol>
<hr>
<h2>👨‍💻 Autor</h2>
<ul>
<li>🌐 <strong>GitHub</strong>: <a href="https://github.com/DiegoLizarraga">@Diego Lizarraga</a></li>
<li>📧 <strong>Email</strong>: <a href="mailto:lizarragasanchezdiego@gmail.com">lizarragasanchezdiego@gmail.com</a></li>
<li>💼 <strong>LinkedIn</strong>: <a href="https://www.linkedin.com/in/diegolizarragasanchez">Perfil</a></li>
</ul>
<hr>


<h3>⭐ ¡Si te gusta el proyecto, dale una estrella! ⭐</h3>

