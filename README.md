# Backend (Node + Express + MongoDB)

## Setup
```bash
cd backend
npm install
cp .env.example .env   # edit if needed
npm run dev            # start dev server with nodemon
```
Endpoints:
- `GET /` -> health
- `GET /products` -> list products
- `POST /products` -> add product `{name, price, image}`
- `POST /seed` -> add 4 sample products
