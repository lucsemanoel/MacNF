# MacNF

Sistema de gestão de notas fiscais de fornecedores em várias lojas, com um fluxo de aprovação entre estoquista, compras e setor fiscal. Feito com Django e Django REST Framework.

Substituiu o controle de notas pelo WhatsApp na Mac Madeiras, onde está em produção em 3 lojas, com mais de 11 usuários e mais de 250 notas por mês.

O sistema valida CNPJ e chave de acesso de NFe com cálculo real de dígito verificador, comprime imagens enviadas automaticamente, mantém um histórico completo de ações por nota, e vem com um frontend de página única com modo claro e escuro.

---

## Funcionalidades

| Funcionalidade                  | Descrição                                                                                                    |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Gestão de Fornecedores          | CRUD de fornecedores com validação real de CNPJ (dígito verificador)                                         |
| Fluxo de Notas Fiscais          | A nota nova já entra `em_analise` e depois vai para `lancada`, quando fica travada                           |
| Permissões por Papel            | Três papéis via Grupos do Django; veja [Papéis](#papéis)                                                     |
| Validação de Chave de Acesso    | Chave de acesso da NFe validada com algoritmo real de dígito verificador (módulo 11)                         |
| Upload e Compressão de Arquivos | Aceita PDF/JPG/PNG/HEIC/WEBP (máx. 10 MB); JPG, PNG e WEBP são reduzidos e convertidos para JPEG             |
| Múltiplos Anexos                | Arquivos extras além do documento principal são salvos como anexos separados                                 |
| Observação e Resposta           | Estoquista pode deixar uma observação; fiscal/compras podem responder, com autor e data registrados          |
| Histórico de Ações              | Trilha de auditoria completa por nota (criada, editada, lançada, respondida)                                 |
| Busca e Filtros                 | Busca por número, chave de acesso, observação ou nome do fornecedor; filtro por fornecedor e data de criação |
| Estatísticas e Relatórios       | Totais, lançadas no mês e relatório por fornecedor, por ano/mês, com exportação em PDF                       |
| Suporte a Múltiplas Lojas       | Lojas já configuradas: Canguaretama, Praia de Pipa, São Miguel do Gostoso                                    |
| Autenticação por Token          | O login devolve o token e os papéis do usuário; 5 tentativas erradas bloqueiam o IP por 1 hora               |

---

## Papéis

| Ação                                 | `estoquista`     | `setor_compras` | `setor_fiscal` |
| ------------------------------------ | ---------------- | --------------- | -------------- |
| Cadastrar nota                       | Sim              | Sim             | Não            |
| Ver notas                            | Só as próprias   | Todas           | Todas          |
| Editar ou excluir, antes de lançar   | Só as próprias   | Todas           | Todas          |
| Lançar nota e ver o relatório        | Não              | Sim             | Sim            |
| Gerenciar fornecedores               | Sim              | Sim             | Sim            |

---

## Endpoints da API

Caminho base: `/api/`

**Autenticação**

| Método | Endpoint      | Descrição                                        |
| ------ | ------------- | ------------------------------------------------ |
| POST   | `/api/login/` | Autentica e retorna um token + papéis do usuário |

O token vai no cabeçalho `Authorization: Token <token>`.

**Fornecedores**

| Método | Endpoint                  | Descrição                                                   |
| ------ | ------------------------- | ----------------------------------------------------------- |
| GET    | `/api/fornecedores/`      | Lista fornecedores                                          |
| POST   | `/api/fornecedores/`      | Cadastra um fornecedor                                      |
| GET    | `/api/fornecedores/<id>/` | Detalha um fornecedor                                       |
| PUT    | `/api/fornecedores/<id>/` | Atualiza um fornecedor                                      |
| DELETE | `/api/fornecedores/<id>/` | Remove um fornecedor (bloqueado se houver notas vinculadas) |

**Notas Fiscais**

| Método | Endpoint                  | Descrição                                                          |
| ------ | ------------------------- | ------------------------------------------------------------------ |
| GET    | `/api/notas/`             | Lista notas (filtrável por `search`, `fornecedor`, `data_criacao`) |
| POST   | `/api/notas/`             | Cadastra uma nota (aceita múltiplos arquivos)                      |
| GET    | `/api/notas/<id>/`        | Detalha uma nota, com histórico e anexos                           |
| PUT    | `/api/notas/<id>/`        | Atualiza uma nota (bloqueado quando `lancada`)                     |
| DELETE | `/api/notas/<id>/`        | Remove uma nota (bloqueado quando `lancada`)                       |
| POST   | `/api/notas/<id>/lancar/` | Marca a nota como lançada (apenas fiscal/compras)                  |
| GET    | `/api/notas/stats/`       | Totais e contagem de notas lançadas no mês                         |
| GET    | `/api/notas/relatorio/`   | Relatório de notas lançadas por ano/mês, agrupado por fornecedor   |

---

## Screenshots

Os dados da empresa e dos usuários estão borrados.

| Lista de notas | Nova nota |
| --- | --- |
| ![Lista de notas](docs/screenshots/notas-list.png) | ![Nova nota](docs/screenshots/nota-create.png) |

| Relatório | Login |
| --- | --- |
| ![Relatório](docs/screenshots/relatorio.png) | ![Login](docs/screenshots/login.png) |

---

## Estrutura do Projeto

```
├── notas/                      # App principal
│   ├── models.py               # Fornecedor, NotaFiscal, AnexoNotaFiscal, HistoricoNotaFiscal
│   ├── serializers.py          # Validação de CNPJ / chave de acesso, validação de arquivo
│   ├── views.py                # ViewSets + ações customizadas (lancar, stats, relatorio)
│   ├── permissions.py          # Classes de permissão por papel
│   ├── signals.py              # Remove arquivos do storage ao excluir uma nota
│   ├── static/notas/style.css  # Estilo do frontend (modo claro/escuro, mobile-first)
│   ├── tests.py
│   └── urls.py                 # Rotas DRF
├── macnf/                      # Configurações do projeto Django
│   ├── settings.py
│   └── urls.py                 # URLconf raiz (/, /api/ e o admin opcional)
├── templates/
│   └── index.html              # Frontend de página única
├── Procfile                    # Comandos de publicação
├── runtime.txt                 # Versão do Python fixada
├── requirements.txt
└── manage.py
```

---

## Tecnologias

**Backend**

- Python 3.12
- Django 6.0.6
- Django REST Framework 3.17.1
- django-cors-headers — tratamento de CORS
- django-axes — proteção contra força bruta no login
- Pillow — compressão de imagens no upload
- validate-docbr — validação de CNPJ
- psycopg2-binary — driver PostgreSQL
- python-decouple — configuração via variáveis de ambiente
- whitenoise — servir arquivos estáticos
- django-storages + boto3 — armazenamento de arquivos compatível com S3

**Frontend**

- HTML5 e JavaScript (vanilla)
- CSS3 (customizado, mobile-first, modo claro/escuro)
- jsPDF — exportação do relatório

**Deploy**

- Gunicorn (servidor WSGI)
- Railway (`Procfile` + `runtime.txt`)
- PostgreSQL
- Cloudflare R2 — arquivos, com links assinados que expiram em 1 hora

---

## Como Executar

**1. Clonar o repositório**

```bash
git clone https://github.com/lucsemanoel/MacNF.git
cd MacNF
```

**2. Criar e ativar o ambiente virtual**

```bash
python -m venv venv
# Windows
.\venv\Scripts\Activate.ps1
# Linux/Mac
source venv/bin/activate
```

**3. Instalar as dependências**

```bash
pip install -r requirements.txt
```

**4. Configurar variáveis de ambiente**

Crie um arquivo `.env` na raiz do projeto:

```
SECRET_KEY=sua-chave-secreta
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
```

| Variável            | Padrão               | Para que serve                                                            |
| ------------------- | -------------------- | ------------------------------------------------------------------------- |
| `SECRET_KEY`        | valor inseguro       | Chave secreta do Django; em produção, defina sempre a sua                 |
| `DEBUG`             | `False`              | Com `False`, todo acesso é redirecionado para HTTPS                       |
| `ALLOWED_HOSTS`     | endereço de produção | Endereços aceitos, separados por vírgula                                  |
| `DATABASE_URL`      | `db.sqlite3`         | Banco, ex.: `postgres://usuario:senha@localhost:5432/notas_fiscais`       |
| `USE_CLOUDFLARE_R2` | `False`              | Com `True`, guarda os arquivos no R2 e exige as variáveis `AWS_*`         |
| `ENABLE_ADMIN`      | desligado            | Com `true`, liga o admin do Django; exige também `ADMIN_PATH`             |

**5. Aplicar as migrações**

```bash
python manage.py migrate
```

**6. Criar os grupos dos papéis e um superusuário**

```bash
python manage.py shell -c "from django.contrib.auth.models import Group; [Group.objects.get_or_create(name=n) for n in ('estoquista', 'setor_fiscal', 'setor_compras')]"
python manage.py createsuperuser
```

O superusuário tem todos os papéis.

**7. Iniciar o servidor**

```bash
python manage.py runserver
```

Acesse em `http://127.0.0.1:8000/`

**8. Dar papéis a outros usuários (opcional)**

Os usuários entram nos grupos pelo admin do Django, que vem desligado. `ENABLE_ADMIN` e `ADMIN_PATH` são lidos do ambiente do sistema, não do `.env`:

```bash
# Windows (PowerShell)
$env:ENABLE_ADMIN="true"; $env:ADMIN_PATH="admin/"; python manage.py runserver
# Linux/Mac
ENABLE_ADMIN=true ADMIN_PATH=admin/ python manage.py runserver
```

---

## Testes

```bash
python manage.py test
```

Os 4 testes cobrem busca e filtros, envio de vários arquivos, remoção dos arquivos ao excluir a nota e leitura das notas quando falta a tabela de anexos. Este último muda a estrutura do banco durante o teste e não roda no SQLite.

---

## Autor

- [Lucas Emanoel da Silva Freitas](https://www.linkedin.com/in/lucas-emanoel-38a440238/)

---

[Read in English](README.md)
