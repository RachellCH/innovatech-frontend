# Frontend - Innovatech Chile

## ¿Qué hace este proyecto?
Interfaz web desarrollada en React con Vite y TailwindCSS para gestionar las ventas y despachos de Innovatech Chile.

## Tecnologías usadas
- React 18
- Vite
- TailwindCSS
- Docker
- Nginx
- AWS EKS
- GitHub Actions

## Cómo correrlo localmente

Primero necesitas tener Docker instalado. Luego ejecuta:

```bash
docker run -d --name frontend-local \
  -p 80:80 \
  innovatech-frontend:latest
```

Una vez corriendo, accede en: `http://localhost`

## Despliegue automático

Cada vez que se hace push a la rama `deploy`, GitHub Actions construye la imagen Docker, la sube a Amazon ECR y la despliega automáticamente en el clúster EKS de AWS.

## Variables de entorno

El frontend se conecta a los backends mediante las URLs configuradas en el código fuente.