# MacNF

Management system for supplier invoices (_notas fiscais_) across several stores, with an approval workflow between stock clerks, purchasing and the fiscal department. Built with Django and Django REST Framework.

It replaced invoice tracking over WhatsApp at Mac Madeiras, where it runs in production in 3 stores, with 11+ users and 250+ invoices per month.

The system validates CNPJ and NFe access keys with real check-digit calculations, compresses uploaded images automatically, keeps a full action history per invoice, and ships with a single-page frontend with light and dark mode.

> The interface is in Brazilian Portuguese.

---

## Features

| Feature                   | Description                                                                                                      |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Supplier Management       | CRUD for suppliers (_fornecedores_) with real CNPJ validation (check digit)                                      |
| Invoice Workflow          | A new invoice goes straight to `em_analise` (under review) and then to `lancada` (posted), when it is locked     |
| Role-Based Permissions    | Three roles via Django Groups; see [Roles](#roles)                                                               |
| NFe Key Validation        | Access key (`chave_acesso`) validated with a real modulo-11 check-digit algorithm                                |
| File Upload & Compression | Accepts PDF/JPG/PNG/HEIC/WEBP (max 10 MB); JPG, PNG and WEBP are resized and converted to JPEG on save           |
| Multiple Attachments      | Extra files beyond the main invoice document are stored as separate attachments                                  |
| Observation & Reply       | Stock clerk can leave a note; fiscal/purchasing can reply, tracked with author and timestamp                     |
| Action History            | Full audit trail per invoice (created, edited, posted, replied)                                                  |
| Search & Filters          | Search by invoice number, access key, observation, or supplier name; filter by supplier and creation date        |
| Stats & Reports           | Totals, posted count for the month, and a report by supplier per year/month, with PDF export                     |
| Multi-Store Support       | Built-in store options: Canguaretama, Praia de Pipa, São Miguel do Gostoso                                       |
| Token Authentication      | Login returns a token plus the user's roles; 5 wrong attempts block the IP for 1 hour                            |

---

## Roles

| Action                              | `estoquista` (stock clerk) | `setor_compras` (purchasing) | `setor_fiscal` (fiscal) |
| ----------------------------------- | -------------------------- | ---------------------------- | ----------------------- |
| Create an invoice                   | Yes                        | Yes                          | No                      |
| See invoices                        | Only their own             | All                          | All                     |
| Edit or delete, before it is posted | Only their own             | All                          | All                     |
| Post an invoice, view the report    | No                         | Yes                          | Yes                     |
| Manage suppliers                    | Yes                        | Yes                          | Yes                     |

---

## API Endpoints

Base path: `/api/`

**Authentication**

| Method | Endpoint      | Description                                    |
| ------ | ------------- | ---------------------------------------------- |
| POST   | `/api/login/` | Authenticates and returns a token + role flags |

The token goes in the `Authorization: Token <token>` header.

**Suppliers**

| Method | Endpoint                  | Description                                          |
| ------ | ------------------------- | ---------------------------------------------------- |
| GET    | `/api/fornecedores/`      | List suppliers                                       |
| POST   | `/api/fornecedores/`      | Create a supplier                                    |
| GET    | `/api/fornecedores/<id>/` | Retrieve a supplier                                  |
| PUT    | `/api/fornecedores/<id>/` | Update a supplier                                    |
| DELETE | `/api/fornecedores/<id>/` | Delete a supplier (blocked if linked invoices exist) |

**Invoices**

| Method | Endpoint                  | Description                                                          |
| ------ | ------------------------- | -------------------------------------------------------------------- |
| GET    | `/api/notas/`             | List invoices (filterable by `search`, `fornecedor`, `data_criacao`) |
| POST   | `/api/notas/`             | Create an invoice (accepts multiple files)                           |
| GET    | `/api/notas/<id>/`        | Retrieve an invoice, with history and attachments                    |
| PUT    | `/api/notas/<id>/`        | Update an invoice (blocked once `lancada`)                           |
| DELETE | `/api/notas/<id>/`        | Delete an invoice (blocked once `lancada`)                           |
| POST   | `/api/notas/<id>/lancar/` | Mark an invoice as posted (fiscal/purchasing only)                   |
| GET    | `/api/notas/stats/`       | Totals and invoices posted this month                                |
| GET    | `/api/notas/relatorio/`   | Report of posted invoices by year/month, grouped by supplier         |

---

## Screenshots

Company and user data is blurred.

| Invoice list | New invoice |
| --- | --- |
| ![Invoice list](docs/screenshots/notas-list.png) | ![New invoice](docs/screenshots/nota-create.png) |

| Report | Login |
| --- | --- |
| ![Report](docs/screenshots/relatorio.png) | ![Login](docs/screenshots/login.png) |

---

## Project Structure

```
├── notas/                      # Main app
│   ├── models.py               # Fornecedor, NotaFiscal, AnexoNotaFiscal, HistoricoNotaFiscal
│   ├── serializers.py          # CNPJ / access-key validation, file validation
│   ├── views.py                # ViewSets + custom actions (lancar, stats, relatorio)
│   ├── permissions.py          # Role-based permission classes
│   ├── signals.py              # Deletes stored files when an invoice is removed
│   ├── static/notas/style.css  # Frontend styling (light/dark mode, mobile-first)
│   ├── tests.py
│   └── urls.py                 # DRF router
├── macnf/                      # Django project settings
│   ├── settings.py
│   └── urls.py                 # Root URLconf (/, /api/ and the optional admin)
├── templates/
│   └── index.html              # Single-page frontend
├── Procfile                    # Release and web commands for deployment
├── runtime.txt                 # Python version pin
├── requirements.txt
└── manage.py
```

---

## Technologies

**Backend**

- Python 3.12
- Django 6.0.6
- Django REST Framework 3.17.1
- django-cors-headers — CORS handling
- django-axes — brute-force login protection
- Pillow — image compression on upload
- validate-docbr — CNPJ validation
- psycopg2-binary — PostgreSQL driver
- python-decouple — environment configuration
- whitenoise — static file serving
- django-storages + boto3 — S3-compatible file storage

**Frontend**

- HTML5 and JavaScript (vanilla)
- CSS3 (custom, mobile-first, light/dark mode)
- jsPDF — report export

**Deployment**

- Gunicorn (WSGI server)
- Railway (`Procfile` + `runtime.txt`)
- PostgreSQL
- Cloudflare R2 — file storage, with signed links that expire after 1 hour

---

## How to Run

**1. Clone the repository**

```bash
git clone https://github.com/lucsemanoel/MacNF.git
cd MacNF
```

**2. Create and activate a virtual environment**

```bash
python -m venv venv
# Windows
.\venv\Scripts\Activate.ps1
# Linux/Mac
source venv/bin/activate
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Configure environment variables**

Create a `.env` file in the project root:

```
SECRET_KEY=your-secret-key
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
```

| Variable            | Default              | Purpose                                                                   |
| ------------------- | -------------------- | ------------------------------------------------------------------------- |
| `SECRET_KEY`        | insecure value       | Django secret key; always set your own in production                      |
| `DEBUG`             | `False`              | With `False`, every request is redirected to HTTPS                        |
| `ALLOWED_HOSTS`     | production address   | Accepted hosts, separated by comma                                        |
| `DATABASE_URL`      | `db.sqlite3`         | Database, e.g. `postgres://user:password@localhost:5432/notas_fiscais`    |
| `USE_CLOUDFLARE_R2` | `False`              | With `True`, stores files on R2 and requires the `AWS_*` variables        |
| `ENABLE_ADMIN`      | off                  | With `true`, turns on Django admin; also requires `ADMIN_PATH`            |

**5. Apply migrations**

```bash
python manage.py migrate
```

**6. Create the role groups and a superuser**

```bash
python manage.py shell -c "from django.contrib.auth.models import Group; [Group.objects.get_or_create(name=n) for n in ('estoquista', 'setor_fiscal', 'setor_compras')]"
python manage.py createsuperuser
```

The superuser has every role.

**7. Start the server**

```bash
python manage.py runserver
```

Access at `http://127.0.0.1:8000/`

**8. Give roles to other users (optional)**

Users are added to groups in Django admin, which is off by default. `ENABLE_ADMIN` and `ADMIN_PATH` are read from the system environment, not from `.env`:

```bash
# Windows (PowerShell)
$env:ENABLE_ADMIN="true"; $env:ADMIN_PATH="admin/"; python manage.py runserver
# Linux/Mac
ENABLE_ADMIN=true ADMIN_PATH=admin/ python manage.py runserver
```

---

## Tests

```bash
python manage.py test
```

The 4 tests cover search and filters, upload of several files, removal of files when an invoice is deleted, and reading invoices when the attachments table is missing. This last one changes the database structure during the test and does not run on SQLite.

---

## Author

- [Lucas Emanoel da Silva Freitas](https://www.linkedin.com/in/lucas-emanoel-38a440238/)

---

[Leia em Português](README.pt-br.md)
