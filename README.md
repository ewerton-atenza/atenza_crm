# Atenza Produtos

Sistema de cadastro de produtos, planos e adicionais da Atenza.

## 🚀 Tecnologias

- **Frontend**: HTML5, CSS3, JavaScript (Vanilla)
- **Backend**: Supabase (PostgreSQL)
- **Deploy**: Docker + Nginx
- **Hospedagem**: VPS Hostinger

## 📋 Funcionalidades

### Produtos
- CRUD completo de produtos
- Ícone e cor personalizáveis
- Descrição para IA
- Ordenação customizada
- Status ativo/inativo

### Planos
- Vinculados a produtos
- Valor mensal e setup
- Limites (usuários, profissionais)
- Descrição para IA

### Adicionais
- Globais ou vinculados a produtos
- Tipos de cobrança: mensal, único, por uso
- Tipo de licença configurável

## 🔧 Configuração

### Variáveis de Ambiente

O sistema usa Supabase com as seguintes configurações:

```javascript
SUPABASE_URL = 'https://superbase.atenza.cloud'
SUPABASE_ANON_KEY = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...'
SCHEMA = 'crm'
```

### Tabelas no Supabase (Schema: crm)

```sql
-- Produtos
CREATE TABLE crm.produtos (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    nome VARCHAR(255) NOT NULL,
    slug VARCHAR(255) UNIQUE NOT NULL,
    descricao TEXT,
    descricao_ia TEXT,
    icone VARCHAR(10),
    cor_tema VARCHAR(20) DEFAULT '#6366f1',
    ordem INTEGER DEFAULT 0,
    ativo BOOLEAN DEFAULT true,
    created_at TIMESTAMPTZ DEFAULT now(),
    updated_at TIMESTAMPTZ DEFAULT now()
);

-- Planos
CREATE TABLE crm.planos (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    produto_id UUID REFERENCES crm.produtos(id) ON DELETE CASCADE,
    nome VARCHAR(255) NOT NULL,
    slug VARCHAR(255) NOT NULL,
    descricao TEXT,
    descricao_ia TEXT,
    valor_mensal DECIMAL(10,2) NOT NULL,
    valor_setup DECIMAL(10,2) DEFAULT 0,
    limite_tipo VARCHAR(50),
    limite_quantidade VARCHAR(50),
    ordem INTEGER DEFAULT 0,
    ativo BOOLEAN DEFAULT true,
    created_at TIMESTAMPTZ DEFAULT now(),
    updated_at TIMESTAMPTZ DEFAULT now()
);

-- Adicionais
CREATE TABLE crm.adicionais (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    produto_id UUID REFERENCES crm.produtos(id) ON DELETE SET NULL,
    nome VARCHAR(255) NOT NULL,
    slug VARCHAR(255) NOT NULL,
    descricao TEXT,
    descricao_ia TEXT,
    valor DECIMAL(10,2) NOT NULL,
    tipo_cobranca VARCHAR(50) DEFAULT 'mensal',
    tipo_licenca VARCHAR(100),
    ordem INTEGER DEFAULT 0,
    ativo BOOLEAN DEFAULT true,
    created_at TIMESTAMPTZ DEFAULT now(),
    updated_at TIMESTAMPTZ DEFAULT now()
);
```

## 🐳 Deploy com Docker

### docker-compose.yml

```yaml
services:
  atenza-produtos:
    image: nginx:alpine
    container_name: atenza-produtos
    restart: unless-stopped
    ports:
      - "3080:80"
    command: sh -c "wget -qO /usr/share/nginx/html/index.html 'https://raw.githubusercontent.com/atlofrern/atenza-produtos/main/index.html' && nginx -g 'daemon off;'"
    healthcheck:
      test: ["CMD", "wget", "-q", "--spider", "http://localhost/"]
      interval: 30s
      timeout: 10s
      retries: 3
```

### Deploy na VPS

```bash
# Subir container
docker compose up -d

# Ver logs
docker logs atenza-produtos

# Reiniciar
docker compose restart
```

## 🔐 HTTPS

O acesso HTTPS é feito via proxy reverso do nginx do i-educar:

```nginx
# /docker/nexus-edu/i-educar/docker/nginx/conf.d/produtos.conf
location /produtos/ {
    proxy_pass http://atenza-produtos:80/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
}
```

## 📍 URLs de Acesso

- **HTTP direto**: http://72.60.146.160:3080
- **HTTPS via proxy**: https://srv1192635.hstgr.cloud/produtos/

## 📁 Estrutura do Projeto

```
atenza-produtos/
├── index.html          # Aplicação single-page
├── docker-compose.yml  # Configuração Docker
└── README.md           # Documentação
```

## 👨‍💻 Autor

Atenza - Sistema desenvolvido para gestão de produtos HelenaCRM

## 📝 Licença

Proprietário - Atenza
