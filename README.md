# Api-Alquiler_Videos
Este proyecto implementas una API REST para una tienda virtual de video(Venta_Alquiler), construida con un lenguaje python y el framework FastApi. El objetivo es registrar un catalogo de discos 
de peliculas o videos digitales)junto con las operaciones de registro de usuario , ventas y alquileres 

## Estructura del proyecto 
|--Main.py #Punto de entrada de la aplicacion de la API REST 
|
  entidades/      #Directorio de paquetes que contiene todas las clases 
    |-__init__.py
    |-Disco.py
    |-Usuario.py
    |- Venta.py
    |- Alquiler.py
    |- Catalogo.py
## Instalacion y ejecucion 
  1. clonar el repositorio
     git clone https://github.com/usuario/Api-Alquiler_Videos.git
  2.cd Api-Alquilar_Videos
  3.crear y activar entorno virtual ( opciomal , recomendado)
  4.Python -venv new
  5.source venv/bin/activate #Linux/Mac
  6.venv\scripts\activate    #Windows
  7. instalar dependencias
     7.1.pip install fastapi uvicorn pydantic
  10. Ejecutar el servidor
      10.1 uvicorn main:app --reload
  11.Acceder a la API
    *Documentacion interactiva:http//127.0.0.1:8000/docs
    *Documentacion alternativa (ReDoc):http://127.0.0.1:8000/redoc

  ##Endpoints principales (version inicial)
  Metodo Endpoint  descripcion
  Get   /discos/   lista los discos disponibles
  Post  /discos/   Agregar un nuevo disco 
  put   /discos/{id} Actualizar informacion de un disco
  Delete /discos/{id} Eliminar un disco
  Post /usuario/   Registro de nuevo Usuario
  post /ventas/    Registra ventas 
  Post /Alquileres/ Regista un alquiler

  ##Tecnologias utilizadas
  *Python 3.12.8
  *FastApi
  *Uvicorn (Servidor ASGI)


  ## Proyecto desarrollado como casa de estudio 
  *Nombre:**Dylan Antuan L.** <dylanantuan341@gmail.com>
  *Github: AnLeo5555
