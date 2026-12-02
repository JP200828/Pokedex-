# 🔴 Pokédex Beta - Pokémon Edition (Python & Tkinter)

Una Pokédex de escritorio moderna y funcional para Windows, inspirada en el diseño visual de los dispositivos Pokédex de los juegos de Pokémon. Desarrollada con **Python**, **Tkinter** y la **PokeAPI**.

---

## ⚡ Características Implementadas

- **Búsqueda por Nombre o Número:** Busca cualquier Pokémon por su nombre (ej. `pikachu`, `charizard`, `gengar`, `lucario`) o por su número de Pokédex nacional (ej. `25`, `6`, `94`, `448`).
- **Información General:** Muestra el número oficial (#0025), nombre, altura (m), peso (kg) e insignias de colores personalizadas para cada tipo elemental (Fuego, Agua, Eléctrico, Dragón, Fantasma, etc.).
- **Ilustraciones Oficiales en Alta Calidad:** Carga el artwork oficial directamente desde PokeAPI. Si no hay conexión o no existe imagen, muestra un gráfico alternativo estilo Pokéball.
- **Estadísticas Base con Barras Visuales:**
  - Puntos de Salud (PS)
  - Ataque
  - Defensa
  - Ataque Especial (Atq. Esp.)
  - Defensa Especial (Def. Esp.)
  - Velocidad
  - Total de Estadísticas Base
- **Habilidades y Descripción:** Descripción oficial en español (con fallback a inglés) y lista de habilidades del Pokémon.
- **Navegación Rápida:** Botones **◀ Anterior** y **Siguiente ▶** para explorar la Pokédex secuencialmente.
- **Accesos Rápidos Populares:** Botones directos de 1 clic para Pikachu, Charizard, Gengar y Lucario.
- **Multihilo (No se congela la interfaz):** Las peticiones a internet y descargas de imágenes se ejecutan en segundo plano (`threading.Thread`). La ventana responde siempre con fluidez y muestra un indicador de carga animado.
- **Manejo Robusto de Errores:** Avisos amigables si el Pokémon no existe o si la conexión a internet falla.

---

## 📁 Estructura del Proyecto

```text
pokedex_app/
│
├── main.py              # Interfaz gráfica (Tkinter), hilos y lógica de presentación
├── poke_api.py          # Cliente HTTP para consultar PokeAPI y procesar datos
├── requirements.txt     # Dependencias del proyecto (requests, pillow)
└── README.md            # Documentación e instrucciones de instalación y uso
```

---

## 🚀 Pasos para Instalar y Ejecutar en Windows

### 1. Requisitos Previos
- Contar con **Python 3.10 o superior** instalado en Windows.
- Asegúrate de haber marcado la casilla *"Add Python to PATH"* durante la instalación de Python.

### 2. Abrir la Terminal
Abre **PowerShell** o el **Símbolo del sistema (CMD)** y dirígete a la carpeta del proyecto:

```powershell
cd C:\Users\Aprendiz\.gemini\antigravity\scratch\pokedex_app
```

### 3. Instalar las Dependencias
Ejecuta el siguiente comando para instalar las librerías necesarias (`requests` y `pillow`):

```powershell
pip install -r requirements.txt
```

### 4. Iniciar la Pokédex
Ejecuta el archivo principal:

```powershell
python main.py
```

---

## 🎮 Guía Rápida de Uso

1. **Buscar un Pokémon:**
   - Escribe en la barra de búsqueda superior: por ejemplo `lucario` o `448`.
   - Haz clic en el botón **🔎 Buscar** o simplemente presiona la tecla **Enter**.
2. **Explorar Pokémon:**
   - Usa los botones **◀ Anterior** y **Siguiente ▶** en el panel izquierdo para moverte por la Pokédex.
3. **Botones Rápidos:**
   - Haz clic en cualquiera de los botones de la barra superior (**Pikachu**, **Charizard**, **Gengar**, **Lucario**) para cargarlos instantáneamente.
4. **Si el Pokémon no existe:**
   - La Pokédex te mostrará una alerta clara en la barra inferior (por ejemplo: *"⚠️ No se encontró ningún Pokémon con el identificador..."*) sin interrumpir ni cerrar el programa.
