# Biblioteca Digital

Aplicación web para consultar libros de una biblioteca con **Express**, **Redis** y **React**.
Usa índices en memoria (por título y por autor) y caché en Redis (60 s) para acelerar las búsquedas.

## Requisitos
- Node.js 18 o superior
- Docker (para Redis)

## Cómo ejecutarlo

1. Iniciar Redis:
   ```bash
   docker run -d --name redis-biblioteca -p 6379:6379 redis
   docker ps
   ```
2. Backend (puerto 3000):
   ```bash
   cd backend
   npm install
   npm run dev
   ```
3. Frontend (puerto 5173), en otra terminal:
   ```bash
   cd frontend
   npm install
   npm run dev
   ```
4. Abrir http://localhost:5173

## Funciones
- Catálogo de 12 libros con título, autor, categoría y disponibilidad
- Búsqueda normal, con Redis, por categoría y con índice por autor
- Contador de libros disponibles
- Tiempo de respuesta de cada búsqueda
- Claves guardadas en Redis: http://localhost:3000/api/cache/claves

## Endpoints
| Ruta | Descripción |
|---|---|
| GET /api/libros | Catálogo completo |
| GET /api/libros/disponibles | Conteo y lista de disponibles |
| GET /api/libros/sin-cache?q= | Búsqueda normal |
| GET /api/libros/buscar?q= | Índice + Redis |
| GET /api/libros/categoria?q= | Por categoría + Redis |
| GET /api/cache/claves | Claves y TTL en Redis |

## Comprobar Redis
```bash
docker exec -it redis-biblioteca redis-cli
KEYS biblioteca:*
TTL biblioteca:buscar:clean code
```

## Demo sin servidor
`demo/biblioteca.html` simula el backend y Redis en el navegador. Basta con abrirlo.

## Evidencias
Las capturas de pantalla están en la carpeta `evidencias/`.
