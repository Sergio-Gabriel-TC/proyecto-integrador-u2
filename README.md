# proyecto-integrador-u2
animación de diseños 
# Paso 1: Instalación y Configuración
Descarga: Ve a la página oficial de Blender y descarga la versión más reciente (actualmente la 4.x).

<img width="700" height="116" alt="image" src="https://github.com/user-attachments/assets/35ddb821-ffca-4622-a58a-065b548f1b79" />

Instalación: Sigue el asistente de instalación estándar.

Preparación del Entorno: * Abre Blender y selecciona el layout de "Scripting" en la barra superior.

<img width="1466" height="923" alt="image" src="https://github.com/user-attachments/assets/1a7c7269-d43f-4e7a-834a-631e906041c0" />

Dale a "New" para crear un nuevo script de Python

<img width="1470" height="731" alt="image" src="https://github.com/user-attachments/assets/2a52385c-26c1-4683-8e09-e2e2eab93b74" />

# Paso 2: Modelado Base (Referencia)
Para que el código funcione, necesitamos un objeto. No necesitamos que sea complejo para este ejercicio:

Crea el conejo: Puedes usar una "UVSphere" escalada para la cabeza y dos cilindros o cápsulas para las orejas.

Parenting: Selecciona las orejas, luego la cabeza y presiona Ctrl + P -> Object. Esto hace que al mover la cabeza, todo se mueva.

Nombre: Muy importante, nombra a tu objeto como "Conejo" en el panel de la derecha (Outliner).

# Paso 3: El Código (Scripting en Python)

    import bpy

    # 1. Configuración inicial
    objeto = bpy.data.objects.get("Conejo")
    escena = bpy.context.scene
    escena.frame_start = 1
    escena.frame_end = 100

    def animar_conejo():
        if objeto is None:
            print("Error: No se encontró el objeto 'Conejo'")
            return

        # Limpiar animaciones previas
        objeto.animation_data_clear()

        # --- FRAME 1: El conejo está oculto (Posición inicial) ---
        objeto.location = (0, 0, -2.0)
        objeto.keyframe_insert(data_path="location", frame=1)

        # --- FRAME 40: El conejo asoma la cabeza (Punto máximo) ---
        objeto.location = (0, 0, 1.5)
        objeto.keyframe_insert(data_path="location", frame=40)

        # --- FRAME 60: Se mantiene arriba (Pausa para efecto visual) ---
        objeto.location = (0, 0, 1.5)
        objeto.keyframe_insert(data_path="location", frame=60)

        # --- FRAME 100: Se vuelve a meter al hoyo ---
        objeto.location = (0, 0, -2.0)
        objeto.keyframe_insert(data_path="location", frame=100)

        print("Animación generada con éxito.")

    # Ejecutar la función
    animar_conejo()
# Paso 4: Ejecución y Render
Correr el Script: Haz clic en el botón de "Run Script" (el icono de play en el editor de texto).

Verificación: Verás que en la línea de tiempo (Timeline) aparecen unos rombos amarillos. Dale a la tecla Espacio y verás al conejo subir y bajar.

Renderizado: * Ve a las propiedades de salida (icono de impresora pequeña).

Elige el formato de archivo: FFmpeg Video.

En "Encoding", cambia el contenedor a MPEG-4.

Presiona Ctrl + F12 para renderizar la animación completa.

# dibujo 
puedes hacer un dibujo de preferencia en el apartado en 2d que aparece al inicio como se muestra en imagen 

![WhatsApp Image 2026-03-24 at 11 05 35 PM](https://github.com/user-attachments/assets/d4981007-5f4e-4fd0-8a64-b4f75e77bfcd)

y para darle movimineto en la aprte de abajo aparce una parte de la camara eso nos ayudara para hacer la gravacion de nuestro dibujo 
