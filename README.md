# 🐿️ PocketBase Deploy — PizzaManager Pro

## 📁 Estrutura de arquivos

```
pocketbase-deploy/
├── Dockerfile        ← Imagem Docker do PocketBase
├── railway.json      ← Config para Railway
├── render.yaml       ← Config para Render
└── README.md         ← Este arquivo
```

---

## 🥇 Deploy no Railway (Recomendado)

### Passo a passo:

1. Acesse https://railway.app e crie uma conta (grátis)
2. Clique em "New Project" → "Deploy from GitHub"
3. Conecte seu GitHub e faça upload desta pasta como repositório
4. Railway detecta o Dockerfile automaticamente
5. Vá em "Settings" → "Volumes" → adicione volume em `/pb/pb_data`
6. Aguarde o deploy (2-3 minutos)
7. Copie a URL gerada (ex: https://pizzamanager.up.railway.app)

### Variáveis de ambiente (opcional):
```
PORT=8090
```

### Volume persistente (OBRIGATÓRIO):
- Path: `/pb/pb_data`
- Size: 1GB (suficiente para anos de dados)

---

## 🥈 Deploy no Render

### Passo a passo:

1. Acesse https://render.com e crie uma conta
2. "New" → "Web Service" → conecte GitHub com estes arquivos
3. Runtime: Docker
4. Render detecta o render.yaml automaticamente
5. ⚠️ No plano FREE: disco é efêmero (dados perdidos ao reiniciar)
6. Para persistência: upgrade para "Starter" ($7/mês) com Disk

### URL gerada:
```
https://pizzamanager-pocketbase.onrender.com
```

---

## ⚙️ Após o deploy

1. Acesse: https://SUA-URL/_/
2. Crie o usuário admin (primeira vez)
3. Importe o schema: Settings → Import Collections → cole o pocketbase-schema.json
4. Atualize a URL no PizzaManager Pro:
   - Abra pizzamanager-pocketbase.html
   - No campo "URL do PocketBase", coloque: https://SUA-URL
5. Faça login e pronto! 🎉

---

## 🔒 Segurança em produção

### 1. Configurar CORS (no Dockerfile ou via painel):
```bash
./pocketbase serve --origins="https://seu-dominio.com"
```

### 2. Fazer backup automático:
```bash
# Baixar backup do banco via API
curl https://SUA-URL/api/collections -H "Authorization: Admin TOKEN" > backup.json
```

### 3. Variáveis de ambiente seguras:
Nunca exponha as credenciais do admin no código frontend.
Use sempre HTTPS (Railway e Render fornecem automaticamente).

---

## 💰 Custos estimados

| Plataforma | Custo | Inclui |
|------------|-------|--------|
| Railway Free | $0/mês | $5 crédito mensal grátis |
| Railway Starter | $5/mês | 8GB RAM, 100GB disco |
| Render Free | $0/mês | ⚠️ Disco efêmero |
| Render Starter | $7/mês | 512MB RAM + 1GB disco |

Para uma pizzaria pequena, **Railway Free** é suficiente por meses.
