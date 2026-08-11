# FaccPass - Gerenciador de Senhas por Setores

Gerenciador de senhas corporativo com extensão Chrome, organizado por **setores** com controle de acesso baseado em papéis.

## Funcionalidades

- **Criptografia AES-256** para todas as senhas armazenadas
- **Organização por setores** — cada setor tem seu próprio cofre de senhas
- **4 papéis de acesso**: `viewer`, `admin`, `superadmin`, `mestre`
- **Acesso multi-setor** — um usuário pode ver senhas de múltiplos setores
- **Extensão Chrome** com preenchimento automático e gerenciamento
- **Registro de auditoria** de todas as ações
- **Gerador de senhas** seguras
- **Suporte LDAP/AD** para autenticação SSO

## Papéis de Acesso

| Papel | Descrição |
|-------|-----------|
| `viewer` | Visualiza senhas do seu setor |
| `admin` | CRUD de senhas no setor + resetar senhas de usuários |
| `superadmin` | Acesso ao setor pessoal + senhas do TI (via compartilhamento). Não cria superadmins |
| `mestre` | Dono do setor TI. Cria superadmins. Acesso total |

## Arquitetura

```
┌──────────────────────┐     HTTPS/JSON     ┌──────────────────────┐
│  Chrome Extension    │ ◄─────────────────► │  Flask API (Python)  │
│  (popup + background)│                     │  porta 5011          │
└──────────────────────┘                     └───────┬──────────────┘
                                                     │
                                          ┌──────────┴──────────┐
                                          │   SQLite / MySQL     │
                                          │   LDAP (opcional)    │
                                          └──────────────────────┘
```

## Modelo de Dados

```
sectors ──┬── users         (sector_id FK)
          ├── passwords     (sector_id FK)
          └── user_sector_access  (acesso extra a setores)

users ──┬── sessions
        └── audit_logs
```

## Início Rápido

### Pré-requisitos
- Python 3.8+
- Navegador Chrome

### Instalação

```bash
cd FaccPass
python -m venv venv
# Windows: venv\Scripts\activate
# Linux:   source venv/bin/activate
pip install -r backend/requirements.txt

# Iniciar servidor
cd backend
python run.py
# Servidor em http://localhost:5011
```

### Extensão Chrome
1. Abra `chrome://extensions/`
2. Ative "Modo de desenvolvedor"
3. "Carregar sem compactação" → selecione a pasta `extension`

### Login Padrão
| Usuário | Senha | Papel |
|---------|-------|-------|
| `suporte` | `suporte` | mestre (dono do TI) |
| `admin` | `admin123` | superadmin (TI) |
| `julia.santos` | `julia.santos` | superadmin (Julia + TI) |

**Altere a senha após o primeiro login!**

## Endpoints da API

### Autenticação
| Método | Rota | Descrição |
|--------|------|-----------|
| POST | `/api/auth/login` | Login |
| POST | `/api/auth/logout` | Logout |
| GET | `/api/auth/me` | Dados do usuário logado |
| POST | `/api/auth/register` | Criar usuário (só mestre/superadmin) |
| GET | `/api/auth/users` | Listar usuários |
| PUT | `/api/auth/users/<id>` | Atualizar usuário |
| DELETE | `/api/auth/users/<id>` | Excluir usuário |
| POST | `/api/auth/reset-password/<id>` | Resetar senha |
| POST | `/api/auth/set-temporary-password/<id>` | Definir senha temporária |

### Acesso Multi-Setor
| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/api/auth/sector-access` | Listar acessos extras |
| POST | `/api/auth/sector-access` | Conceder acesso extra |
| DELETE | `/api/auth/sector-access/<id>` | Revogar acesso extra |

### Senhas (escopadas por setor)
| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/api/passwords/` | Listar senhas (setor + extras) |
| POST | `/api/passwords/` | Criar senha (admin+) |
| GET | `/api/passwords/<id>` | Ver senha + descriptografar |
| PUT | `/api/passwords/<id>` | Atualizar senha (admin+) |
| DELETE | `/api/passwords/<id>` | Excluir senha (admin+) |

### Auditoria
| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/api/audit/logs` | Logs do setor |
| GET | `/api/audit/stats` | Estatísticas |

### Setores
| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/api/sectors/` | Listar setores |
| POST | `/api/sectors/` | Criar setor (admin+) |

## Estrutura do Projeto

```
FaccPass/
├── backend/
│   ├── app/
│   │   ├── models/        # User, Password, Sector, AuditLog, SectorAccess
│   │   ├── routes/        # auth, passwords, sectors, audit
│   │   ├── services/      # auth_service, crypto
│   │   ├── utils/         # decorators (require_auth, require_admin, require_mestre)
│   │   └── __init__.py    # factory + migrations automáticas
│   ├── instance/          # Banco SQLite (dev)
│   └── run.py
├── extension/
│   ├── popup/             # Interface (popup.html, popup.js, popup.css)
│   ├── background/        # Service worker
│   ├── content/           # Content scripts (autofill)
│   └── icons/
└── database/
    └── schema.sql         # Schema MySQL
```

## Variáveis de Ambiente

| Variável | Descrição | Padrão |
|----------|-----------|--------|
| `SECRET_KEY` | Chave secreta Flask | `faccpass-dev-secret-key...` |
| `DATABASE_URL` | Conexão BD | `sqlite:///.../faccpass.db` |
| `ENCRYPTION_KEY` | Chave AES-256 | `faccpass-encryption-key-32bytes!` |
| `LDAP_SERVER` | Servidor LDAP | `ldap://localhost` |
| `JWT_EXPIRATION_HOURS` | Expiração do token | 24 |

## Segurança

- Senhas criptografadas com AES-256 (IV único por senha)
- Autenticação via JWT com expiração
- Rate limiting contra brute force
- Auditoria de todas as operações
- CORS configurado para extensão Chrome
- Apenas `mestre` pode criar/excluir `superadmin`
