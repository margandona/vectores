# SQL Injection Vulnerability Tester

Un script en Python para realizar pruebas automatizadas de SQL Injection en múltiples URLs. Este proyecto está diseñado únicamente para fines educativos y pruebas de seguridad autorizadas.

## ⚠️ Advertencia Legal

**IMPORTANTE**: Este script es solo para uso educativo y pruebas de penetración autorizadas. El uso no autorizado de este script contra sistemas que no te pertenecen puede ser ilegal. El autor no se hace responsable del mal uso de esta herramienta.

## 🚀 Características

- ✅ Carga múltiples URLs objetivo desde archivo
- ✅ Prueba 24+ payloads comunes de SQL Injection
- ✅ Detecta 40+ patrones de error de bases de datos
- ✅ Soporte para múltiples parámetros de prueba
- ✅ Manejo robusto de errores de red
- ✅ Retrasos configurables entre solicitudes
- ✅ Reporte detallado de vulnerabilidades
- ✅ Código modular y bien documentado
- ✅ Headers de User-Agent realistas

## 🛠️ Instalación

### Requisitos
- Python 3.6 o superior
- pip (gestor de paquetes de Python)

### Pasos de instalación

1. **Clona el repositorio:**
   ```bash
   git clone https://github.com/margandona/vectores.git
   cd vectores
   ```

2. **Instala las dependencias:**
   ```bash
   pip install -r requirements.txt
   ```

   O instala manualmente:
   ```bash
   pip install requests
   ```

## 📋 Uso

### Configuración básica

1. **Edita el archivo `targets.txt`** con las URLs que quieres probar:
   ```
   http://testphp.vulnweb.com/artists.php?artist=1
   http://localhost/vulnerable_app/index.php?id=1
   https://ejemplo.com/search.php?query=test
   ```

2. **Ejecuta el script:**
   ```bash
   python sql_injection_tester.py
   ```

### Uso avanzado

El script puede ser personalizado modificando los siguientes parámetros en la clase `SQLInjectionTester`:

```python
# Crear instancia con configuración personalizada
tester = SQLInjectionTester(
    timeout=15,    # Tiempo de espera en segundos
    delay=2.0      # Retraso entre solicitudes en segundos
)
```

## 📁 Estructura del Proyecto

```
vectores/
├── sql_injection_tester.py    # Script principal
├── targets.txt                # URLs objetivo
├── requirements.txt           # Dependencias
└── README.md                 # Este archivo
```

## 🔍 Cómo Funciona

### 1. Carga de Objetivos
El script lee URLs desde `targets.txt`, validando el formato y filtrando comentarios.

### 2. Payloads de Prueba
Utiliza una colección de 24+ payloads comunes de SQL Injection:
- `' OR '1'='1`
- `'; DROP TABLE users; --`
- `' UNION SELECT NULL--`
- `' OR SLEEP(5) --`
- Y muchos más...

### 3. Detección de Vulnerabilidades
Busca patrones de error típicos de diferentes bases de datos:
- MySQL
- PostgreSQL
- Oracle
- SQL Server
- SQLite
- Microsoft Access

### 4. Parámetros de Prueba
Por defecto, prueba estos parámetros comunes:
- `id`
- `user`
- `page`
- `cat`
- `item`
- `category`
- `product`

## 📊 Interpretación de Resultados

### Salida del Programa

```
[INFO] Cargadas 3 URLs objetivo.

[1/3] Procesando objetivo: http://ejemplo.com/page.php?id=1
[INFO] Probando URL: http://ejemplo.com/page.php?id=1
[INFO] Parámetro objetivo: id
[ 1/24] Probando payload: ' OR '1'='1
    [VULNERABLE] Errores detectados: syntax error, mysql
[ 2/24] Probando payload: ' OR '1'='1' --
    [TIMEOUT] La solicitud excedió el tiempo límite (10s)
```

### Reporte Final

```
================================================================================
REPORTE DE VULNERABILIDADES SQL INJECTION
================================================================================
[RESULTADO] Se encontraron 2 vulnerabilidades potenciales:

1. URL Base: http://ejemplo.com/page.php?id=1
   URL Vulnerable: http://ejemplo.com/page.php?id=' OR '1'='1
   Payload: ' OR '1'='1
   Errores detectados: syntax error, mysql
```

## ⚙️ Configuración Avanzada

### Personalizar Payloads

Puedes agregar tus propios payloads modificando la lista `sqli_payloads` en la clase:

```python
self.sqli_payloads = [
    "tu_payload_personalizado",
    # ... otros payloads
]
```

### Personalizar Patrones de Error

Agrega nuevos patrones de detección modificando `error_patterns`:

```python
self.error_patterns = [
    r"tu_patron_personalizado",
    # ... otros patrones
]
```

## 🐛 Resolución de Problemas

### Error: "Archivo targets.txt no encontrado"
- Asegúrate de que el archivo `targets.txt` existe en el mismo directorio que el script
- Verifica que tengas permisos de lectura en el archivo

### Error: "No module named 'requests'"
```bash
pip install requests
```

### Timeouts frecuentes
- Aumenta el valor de `timeout` en la configuración
- Verifica tu conexión a internet
- Algunas URLs pueden tener protección DDoS

### Falsos positivos
- Los resultados son indicativos y requieren verificación manual
- Algunos sitios pueden mostrar errores genéricos que no indican vulnerabilidad real

## 🔧 Desarrollo

### Estructura del Código

El código está organizado en una clase principal `SQLInjectionTester` con métodos especializados:

- `load_targets()`: Carga URLs desde archivo
- `test_url()`: Prueba una URL específica
- `_detect_sql_errors()`: Detecta patrones de error
- `generate_report()`: Genera reporte final
- `run_test_suite()`: Ejecuta suite completa

### Contribuir

1. Fork el repositorio
2. Crea una rama para tu feature: `git checkout -b nueva-caracteristica`
3. Commit tus cambios: `git commit -am 'Agrega nueva característica'`
4. Push a la rama: `git push origin nueva-caracteristica`
5. Crea un Pull Request

## 📝 Changelog

### v1.0.0 (Agosto 2025)
- Versión inicial
- 24+ payloads de SQL Injection
- 40+ patrones de detección de errores
- Soporte para múltiples parámetros
- Manejo robusto de errores
- Reporte detallado

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles.

## 👨‍💻 Autor

**margandona**
- GitHub: [@margandona](https://github.com/margandona)

## 🤝 Agradecimientos

- Inspirado en herramientas de seguridad como SQLMap
- Patrones de error recopilados de la comunidad de seguridad
- Payloads basados en OWASP Top 10

## 📚 Referencias

- [OWASP SQL Injection](https://owasp.org/www-community/attacks/SQL_Injection)
- [SQLMap Documentation](http://sqlmap.org/)
- [Python Requests Library](https://requests.readthedocs.io/)

---

**Recuerda**: Usa esta herramienta de manera responsable y solo en sistemas que tengas autorización para probar. ¡Happy Hacking! 🔐
