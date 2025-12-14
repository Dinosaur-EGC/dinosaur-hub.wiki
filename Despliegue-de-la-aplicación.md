A continuación se ofrecen las distintas formas de despliegue de la aplicación.

# Despliegue en local

1. Clonar el repositorio.  
```bash
git clone https://github.com/Dinosaur-EGC/dinosaur-hub.git
```

2. Crear entorno virtual.  
```bash
cd dinosaur-hub
python -m venv .venv
```

3. Entrar al entorno e instalar dependencias.  
```bash
source .venv/bin/activate
pip install -r requirements.txt
```

4. Ejecutar aplicación.  
```bash
flask run --host=0.0.0.0 --reload --debug
```

4.1 También posible el comando personalizado de rosemary "devrun"
```bash
rosemary devrun
```

_______

# Despliegue en línea (Render & Filess.io)

### Aplicación final
Accede a: https://dinosaur-hub.onrender.com

### Aplicación en preproducción
Accede a: https://dinosaur-hub-dev.onrender.com/