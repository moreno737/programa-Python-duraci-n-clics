# programa-Python-duraci-n-clics
# matriz de datos: [ID Cliente, Duracion (segundo), Eventos Clics]
sesiones = [
    [101, 240, 12],
    [102, 45, 2],
    [103, 120, 5],
    [104, 200, 7],
    [105, 30, 10]
]

# funcion para calcular la clasificacion de compromiso
def clasificar_compromiso(duracion, clics):

    if duracion > 180 and clics > 8:
        return "Alto"
    
    elif duracion < 60 or clics < 3:
        return "Bajo"
    
    else:
        return "Medio"
    
    # Generar reporte
    print("REPORTE DE COMPROMISO DE SESIONES")
    print("----------------------------------")

    for sesion in sesiones:
        id_cliente = sesion[0]
        duracion = sesion[1]
        clics = sesion[2]

        clasificion = clasificar_compromiso(duracion, clics)

        print(f"cliente {id_cliente}: {clasificacion}")
