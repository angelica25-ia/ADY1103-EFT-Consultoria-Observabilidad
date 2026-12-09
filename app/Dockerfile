# Imagen base de Python
FROM python:3.11-slim

# Directorio de trabajo
WORKDIR /app

# Instalar dependencias
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copiar archivos de la aplicación
COPY app.py .
COPY load_generator.py .

# Puerto de la API
EXPOSE 5000

# Iniciar aplicación Flask
CMD ["python", "app.py"]
