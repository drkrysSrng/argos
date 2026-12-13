# Módulo 04 — Búsqueda de Perfiles y Correos Electrónicos
## 🟡 Nivel: Intermedio

[← Módulo 03](03-reconocimiento-web.md) | [Siguiente: Módulo 05 →](05-imagenes-metadatos-geolocalizacion.md)

---

## Pivoting por Nombre de Usuario (Nick)

Cuando un sospechoso usa un alias o nombre de usuario, el **pivoting por nick** permite localizar todos los perfiles asociados en diferentes plataformas. Los usuarios tienden a reutilizar el mismo alias en múltiples servicios.

```
Alias "xX_darkwolf_Xx" en un foro → mismo nick en Twitter, GitHub, Steam → 
foto de perfil → búsqueda inversa de imagen → identidad real
```

### Sherlock: El buscador de nicks

Una de las herramientas más potentes y populares para buscar un nick en más de 300 plataformas.

```bash
# Instalación
git clone https://github.com/sherlock-project/sherlock.git
cd sherlock
pip install -r requirements.txt --break-system-packages

# Uso básico
python3 sherlock.py username

# Buscar múltiples nicks
python3 sherlock.py user1 user2 user3

# Solo mostrar resultados encontrados (sin los "no encontrado")
python3 sherlock.py username --print-found

# Guardar resultados en archivo
python3 sherlock.py username --output resultado.txt

# Usar a través de Tor
python3 sherlock.py username --tor

# Solo en sitios específicos
python3 sherlock.py username --site Twitter --site Instagram
```

### WhatsMyName: Búsqueda alternativa

Usa la base de datos de WebBreacher para buscar nicks:
- 🔗 [whatsmyname.app](https://whatsmyname.app) — Versión web
- 🔗 [github.com/webbreacher/whatsmyname](https://github.com/webbreacher/whatsmyname)

```bash
# Instalación
git clone https://github.com/bash-bunny/WhatsMyName.git
cd WhatsMyName
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Uso
python whatsmyname.py username
```

### Nexfil

```bash
# Instalación
git clone https://github.com/thewhiteh4t/nexfil.git
cd nexfil
pip install -r requirements.txt --break-system-packages

# Uso
python3 nexfil.py -u "username"
```

### EagleEye: Búsqueda por imagen de perfil

Busca cuentas en redes sociales usando la foto de perfil:
- 🔗 [github.com/ThoughtfulDev/EagleEye](https://github.com/ThoughtfulDev/EagleEye)

---

## Investigación de Correos Electrónicos

El correo electrónico es a menudo el dato más valioso en una investigación: vincula identidades, registros, servicios y actividad online.

### epieos: El pivote universal del email

Una de las herramientas más potentes para investigar emails:

- 🔗 [epieos.com](https://epieos.com/)

**¿Qué puedes encontrar con un email?**
- Cuentas de Google asociadas (nombre real, foto de perfil)
- Número de teléfono vinculado
- Perfiles en servicios de terceros (Gravatar, etc.)
- Calendarios públicos de Google
- Reseñas de Google Maps

```bash
# También como herramienta de línea de comandos
pip install holehe --break-system-packages
holehe email@ejemplo.com
```

### hunter.io: Encontrar emails de una organización

- 🔗 [hunter.io](https://hunter.io)
- Busca todos los emails públicamente conocidos de un dominio
- Ideal para investigar empresas u organizaciones
- Muestra el patrón de formato de emails (nombre.apellido@empresa.com)

```bash
# Uso via API (requiere registro gratuito)
curl "https://api.hunter.io/v2/domain-search?domain=empresa.com&api_key=TU_API_KEY"
```

### osint.industries

- 🔗 [osint.industries](https://osint.industries)
- Busca perfiles asociados a un email o número de teléfono
- Interfaz visual con los servicios encontrados

### UserSearch: Plataforma de investigación opcional

- 🔗 [UserSearch](https://usersearch.com/)
- Investigación de nombres de usuario, correos y teléfonos con fuentes de datos premium integradas en una sola plataforma.
- Algunas búsquedas de nombres de usuario no requieren cuenta; el acceso completo requiere una cuenta y los datos premium son de pago.
- Trata las coincidencias como pistas y contrástalas con las fuentes originales.

### Infoga: Búsqueda de emails expuestos

```bash
# Instalación
git clone https://github.com/m4ll0k/infoga.git
cd infoga
pip install -r requirements.txt --break-system-packages

# Buscar emails de un dominio
python3 infoga.py --domain empresa.com --source all

# Información de un email específico
python3 infoga.py --info email@empresa.com
```

### gitrecon: Emails en GitHub

Los desarrolladores a veces exponen su email en sus commits de GitHub:

```bash
# Instalación
git clone https://github.com/GONZOsint/gitrecon.git
cd gitrecon
pip install -r requirements.txt --break-system-packages

# Uso
python3 gitrecon.py -u username
```

Alternativamente, directamente desde la API de GitHub:
```bash
# Obtener commits de un usuario (puede revelar email)
curl https://api.github.com/users/USERNAME/events/public | \
  python3 -m json.tool | grep email
```

---

## Verificación de Emails y Falsos Positivos

> ⚠️ **Importante:** Las herramientas de búsqueda de emails devuelven **falsos positivos**. Siempre verifica la información con múltiples fuentes antes de sacar conclusiones.

### Verificar si un email existe sin enviar nada

```bash
# Con herramienta de validación de MX
sudo apt install mailutils

# Comprobación manual (verificación SMTP)
telnet mail.ejemplo.com 25
> EHLO test.com
> MAIL FROM:<test@test.com>
> RCPT TO:<objetivo@ejemplo.com>
# Si responde "250 OK" el email existe
# Si responde "550" no existe
```

### Have I Been Pwned: Emails en filtraciones de datos

Comprueba si un email aparece en bases de datos filtradas:
- 🔗 [haveibeenpwned.com](https://haveibeenpwned.com)
- 🔗 [dehashed.com](https://dehashed.com) (requiere suscripción)

```bash
# Via API (requiere API key gratuita)
curl -s "https://haveibeenpwned.com/api/v3/breachedaccount/email@ejemplo.com" \
  -H "hibp-api-key: TU_API_KEY" | python3 -m json.tool
```

---

## Profil3r: Perfil Completo a partir de un Nombre

Combina búsqueda de nicks, emails y generación de posibles contraseñas:

```bash
# Instalación
git clone https://github.com/Greyjedix/Profil3r.git
cd Profil3r
pip install -r requirements.txt --break-system-packages

# Uso
python3 profil3r.py
```

---

## Técnica: Pivoting desde un Email

El email es un excelente punto de partida para un pivoting completo:

```
email@gmail.com
    │
    ├── epieos.com ──────── Nombre real, foto Google, teléfono
    │
    ├── hunter.io ───────── Otros emails del mismo dominio
    │
    ├── haveibeenpwned ──── Filtraciones de datos (posibles contraseñas)
    │
    ├── Sherlock/OSINT ──── Nicks usados en webs (si el email = usuario)
    │
    └── Google search ───── "email@gmail.com" → menciones, registros públicos
```

---

## 📌 Resumen del Módulo

- **Sherlock** busca un nick en más de 300 plataformas automáticamente
- **epieos.com** es la herramienta más potente para investigar correos electrónicos
- **hunter.io** encuentra todos los emails públicos de una organización o empresa
- Los emails en **GitHub commits** pueden revelar identidades reales de desarrolladores
- **HaveIBeenPwned** comprueba si un email aparece en filtraciones de datos
- Siempre verifica los resultados: las herramientas devuelven **falsos positivos**

---

## 🏋️ Ejercicio Práctico

1. Crea un nick ficticio de investigación y busca si está disponible en redes sociales usando Sherlock
2. Con un email público (puedes usar el tuyo propio para practicar), búscalo en epieos.com
3. Elige una empresa conocida y usa hunter.io para encontrar el patrón de sus emails corporativos
4. Busca ese dominio de empresa en haveibeenpwned para ver si hay filtraciones asociadas

---

[← Módulo 03](03-reconocimiento-web.md) | [Siguiente: Módulo 05 — Imágenes, Metadatos y Geolocalización →](05-imagenes-metadatos-geolocalizacion.md)
