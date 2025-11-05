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
Z | Modo paint (ponerse junto a una pared)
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

<h3><strong>Versión 0.1 – Motor 3D básico</strong></h3>
<ul>
  <li>[x] Motor 3D básico con raycasting</li>
  <li>[x] Sistema de movimiento completo</li>
  <li>[x] Mapa expansivo 20x20</li>
  <li>[x] Sistema de stamina</li>
  <li>[x] Interfaz de usuario</li>
  <li>[x] Minimapa en tiempo real</li>
  <li>[x] Detección de colisiones</li>
</ul>
<p>
  <img width="993" height="749" alt="Captura de pantalla versión 0.1" src="https://github.com/user-attachments/assets/3c582330-03db-4ac9-91e9-4f1cc20ca2ae" />
</p>

<hr>

<h3><strong>Versión 0.2 – Simulador de Graffiti</strong></h3>
<ul>
  <li>[x] <strong>Transformación completa</strong> – De explorador 3D a simulador de graffiti urbano</li>
  <li>[x] <strong>Mapa de barrio</strong> – Diseño realista con casitas y calles para explorar</li>
  <li>[x] <strong>Sistema de graffiti</strong> – Rayar paredes con tecla Z y 8 colores de spray</li>
  <li>[x] <strong>Estética urbana</strong> – Paleta blanca/gris que resalta los graffitis coloridos</li>
  <li>[x] <strong>Interfaz rediseñada</strong> – UI reorganizada en las cuatro esquinas de la pantalla</li>
  <li>[x] <strong>Patrones aleatorios</strong> – Cada graffiti es único (puntos, líneas, salpicaduras)</li>
  <li>[x] <strong>Sistema persistente</strong> – Los graffitis permanecen en el mundo</li>
  <li>[x] <strong>Preview de colores</strong> – Visualización en tiempo real del spray seleccionado</li>
  <li>[x] <strong>Contador de arte</strong> – Seguimiento del progreso creativo del jugador</li>
</ul>
<p>
  <img width="997" height="749" alt="Captura de pantalla versión 0.2" src="https://github.com/user-attachments/assets/34c274f5-da0d-4fd7-831c-b715fb6a5e79" />
  <em>Vista del simulador mostrando el barrio con graffitis coloridos en las paredes</em>
</p>

<hr>

<h3><strong>Versión 0.3 – Graffiti con formas</strong></h3>
<ul>
  <li>[x] <strong>Color actual con preview</strong></li>
  <li>[x] <strong>Modo de dibujo actual</strong></li>
  <li>[x] <strong>Tamaño del spray</strong></li>
  <li>[x] <strong>Paleta de colores visual</strong></li>
  <li>[x] <strong>Indicador "SPRAYING!"</strong> cuando estás dibujando</li>
</ul>
<img width="997" height="754" alt="Captura de pantalla 2025-09-29 081816" src="https://github.com/user-attachments/assets/e2d0f583-ba7e-4644-b5f0-d33047b2f0a2" />

<h3><strong>Versión 0.4 – Dibujo avanzado y gráficos mejorados</strong></h3> 
<ul> 
<li>[x] <strong>Nuevo sistema de dibujo</strong> – Se reemplazó el sistema anterior por uno más fluido y preciso, con soporte para trazos continuos y formas personalizadas</li> 
<li>[x] <strong>Mejoras gráficas</strong> – Se optimizó el renderizado de graffitis, con bordes más definidos y efectos de iluminación en tiempo real</li> 
<li>[x] <strong>Selector de formas</strong> – Ahora puedes elegir entre círculos, cuadrados, líneas y patrones personalizados para tus graffitis</li> <li>[x] <strong>Animaciones de spray</strong> – El spray ahora tiene una animación visual que simula el movimiento real del aerosol</li> <li>[x] <strong>Sombras dinámicas</strong> – Los graffitis proyectan sombras según la luz del entorno, aumentando la inmersión</li> 
<li>[x] <strong>Modo de edición</strong> – Permite modificar graffitis existentes, cambiar colores o formas sin borrar completamente</li> </ul>
<img width="977" height="739" alt="Captura de pantalla 2025-10-01 165113" src="https://github.com/user-attachments/assets/b9a28ce4-18b5-4746-beb2-6bd0f9d4200b" />

<h3><strong>Versión 0.5– Modo paint </strong></h3> 
<li>[x] <strong>Mejoras modo paint</strong> – mejorado con depliege de ventada para la edicion</li> 
<li>[x] <strong>Mejora del motor grafico</strong> – mapa y efectos de iluminación mejorados a la vista</li>
 <li>[x] <strong>Mejora en la interfaz </strong> – Se cambiaron unas cosas sobre como ve el jugador</li>
<img width="1000" height="751" alt="Captura de pantalla 2025-11-05 145246" src="https://github.com/user-attachments/assets/6d503ef5-1683-4789-bf07-3b1b44855bd6" />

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

