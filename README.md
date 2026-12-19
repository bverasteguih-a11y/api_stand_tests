# Urban Grocers — User API Tests (pytest + requests)

Automated API tests for the `firstName` field when creating a user in the **Urban Grocers** app (`POST /api/v1/users`), written in Python with **pytest** and **requests**. TripleTen QA Engineer bootcamp project.

## What is tested

- Allowed length: 2 and 15 characters → user is created.
- Out of range: 1 and 16 characters → request is rejected.
- Spaces, special characters and other invalid values → request is rejected.
- Some tests are expected to fail: they mark cases where the API accepts values that the requirements checklist forbids (for example, spaces in `firstName`).

The same project continues in [qa-project-Urban-Grocers-app-es](https://github.com/bverasteguih-a11y/qa-project-Urban-Grocers-app-es) (kit `name` validation).

## How to run

```bash
pip install -r requirements.txt
# set the server URL in configuration.py
pytest -v
```

**Stack:** Python 3 · pytest · requests · REST API · JSON

---

## Versión en español

### Pruebas para el parámetro firstName al crear un/a usuario/a en Urban Grocers
- Necesitas tener instalados los paquetes pytest y request para ejecutar las pruebas.
- Ejecuta todas las pruebas con el comando pytest.
