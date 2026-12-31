# Inventario · Compras, ventas y kárdex

[English](README.en.md) · [CI](https://github.com/HeberYesid/inventory-system/actions/workflows/ci.yml) · [Licencia MIT](LICENSE)

Aplicación full stack para controlar existencias por peso. Al registrar una venta, la API descuenta los kilos y guarda el saldo resultante en el kárdex, el historial de movimientos por producto.

## Demo visual

La grabación muestra la interfaz de React con datos ficticios servidos por una API simulada. Recorre el panel de existencias y filtra el kárdex para ver la entrada, la salida y el saldo de un producto.

![Panel de existencias con datos ficticios](docs/demo/dashboard.png)

[Ver video corto (WebM)](https://raw.githubusercontent.com/HeberYesid/inventory-system/main/docs/demo/walkthrough.webm) · [Ver captura del kárdex](docs/demo/kardex.png)

## Arquitectura

- [Interfaz React y TypeScript](frontend/src/pages/SalesPage.tsx) para registrar compras y ventas y consultar existencias.
- [API REST NestJS](backend/src/sales/sales.controller.ts) con autenticación JWT y permisos por rol para las operaciones de catálogo.
- [Prisma y PostgreSQL 15](backend/prisma/schema.prisma). La [transacción de venta](backend/src/sales/sales.service.ts) guarda la venta, descuenta el peso y registra el movimiento en una sola operación. La [consulta del kárdex](backend/src/kardex/kardex.controller.ts) admite filtros por producto y fecha.

## Demo local con datos de ejemplo

Necesitas Node.js 24.15 o posterior de la rama 24, npm y Docker Compose para PostgreSQL. Ejecuta desde la raíz del repositorio en Bash.

```bash
docker compose up -d --wait postgres
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
cd backend
npm ci
npm run prisma:generate
npx prisma migrate deploy
npx prisma db seed
npm run start:dev
```

En PowerShell puedes cambiar `cp` por `Copy-Item`. Ejecuta el seed una sola vez sobre una base vacía y dedicada a la demo. Crea cuentas de prueba y una compra inicial.

Abre otra terminal en la raíz del repositorio.

```bash
cd frontend
npm ci
npm run dev
```

1. Comprueba que [la API responde](http://localhost:3000/api/health). Abre [la interfaz](http://localhost:5173), entra con `admin` / `admin123` y resuelve la suma del formulario.
2. En **Productos**, confirma que **Arroz Blanco Premium** tiene **100 kg** después de aplicar el seed.
3. En **Ventas**, registra **2,5 kg** del producto a **3.000 COP/kg**. El total esperado es **7.500 COP**.
4. En **Kardex**, selecciona el producto y comprueba una salida de **2,5 kg** con **97,5 kg** de saldo y referencia `SALE-…`.

## Pruebas y CI

| Desde | Comandos |
| --- | --- |
| `frontend/` | `npm test -- --run` y `npm run build` |
| `backend/` | `npm run prisma:generate`, `npm test -- --runInBand` y `npm run build` |
| `backend/` con PostgreSQL de pruebas migrado y sembrado | `npm run test:e2e -- --runInBand` |

[GitHub Actions](.github/workflows/ci.yml) ejecuta las pruebas, compila las dos aplicaciones y construye sus imágenes Docker en cada PR y push a `main`. El backend usa una base PostgreSQL temporal para las pruebas E2E. La [suite E2E](backend/test/app.e2e-spec.ts) comprueba ventas y compras y escribe sus movimientos de prueba.

## Alcance actual

La demo se ejecuta en local. Las credenciales sembradas son para esa demo y el reto aritmético del acceso se valida en la interfaz. El ejemplo de venta supone operaciones secuenciales. El control de existencias previo a la escritura queda fuera de la transacción, así que el flujo necesita validación adicional para ventas simultáneas.

[Documentación del proyecto](docs/README.md) · [API](docs/API_DOCUMENTATION.md) · [Esquema](backend/prisma/schema.prisma)
