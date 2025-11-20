
# GeoPins Advanced System

Sistema completo para:
- Login / registro de usuários (JWT)
- Múltiplos perfis por usuário
- Armazenar Google Maps API Key por usuário
- Upload de planilha XLSX com colunas:
  - Work Order, Address, City, State, Zip, Code, Due Date, Client
- Geocodificar endereços via Google Geocoding API
- Mostrar pins no mapa com cores configuráveis:
  - Por Due Date (urgente / DD3 / DD7 / DDX)
  - Por Code
- Exportar GPX com todos os pontos (lat/lng)

## Como rodar local

```bash
cd backend
pip install -r requirements.txt
cd ..
uvicorn backend.app:app --reload
```

Abra: http://localhost:8000

## No Railway

1. Crie um novo projeto e conecte seu repositório com esses arquivos.
2. Configure a variável de ambiente, se quiser usar Postgres:
   - `DATABASE_URL` (por exemplo, fornecida pelo plugin Postgres do Railway)
   - `JWT_SECRET` (uma string forte)
3. O `Dockerfile` e `railway.toml` já estão prontos:
   - O container sobe FastAPI e serve também o frontend estático.

Depois do deploy:
- Acesse a URL pública do Railway
- Registre um usuário
- Configure sua Google API Key na tela
- Faça upload da planilha XLSX
- Veja os pins no mapa e exporte GPX
