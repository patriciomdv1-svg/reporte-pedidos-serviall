# 🚀 Instrucciones para Subir a GitHub

Sigue estos pasos para crear el repositorio `reporte-pedidos-serviall` en tu cuenta de GitHub.

## Opción 1: Usando la Interfaz Web de GitHub (Más Fácil) ⭐

### Paso 1: Crear el Repositorio
1. Ve a https://github.com/patriciomdv1-svg
2. Haz clic en el botón verde **"New"** (o ve directamente a https://github.com/new)
3. Completa el formulario:
   - **Repository name**: `reporte-pedidos-serviall`
   - **Description**: `Sistema de visualización interactivo para seguimiento de pedidos con análisis DIFOT`
   - **Public**: ✅ (ya seleccionado)
   - **Add a README file**: ❌ NO marcar (ya tenemos uno)
   - **Add .gitignore**: ❌ NO seleccionar (ya tenemos uno)
4. Haz clic en **"Create repository"**

### Paso 2: Subir los Archivos
GitHub te mostrará una página con instrucciones. Sigue la sección **"…or create a new repository on the command line"**.

Abre tu terminal (Git Bash en Windows, Terminal en Mac/Linux) y ejecuta:

```bash
# 1. Navega a donde guardaste los archivos
cd ~/Downloads  # o donde hayas guardado los archivos

# 2. Crea una carpeta para el proyecto
mkdir reporte-pedidos-serviall
cd reporte-pedidos-serviall

# 3. Mueve los archivos descargados aquí:
#    - reporte_pedidos_serviall.html
#    - README.md
#    - .gitignore

# 4. Inicializa Git
git init

# 5. Agrega todos los archivos
git add .

# 6. Haz el primer commit
git commit -m "Initial commit: Sistema DIFOT y reporte de pedidos"

# 7. Conecta con GitHub (reemplaza 'patriciomdv1-svg' si es diferente)
git branch -M main
git remote add origin https://github.com/patriciomdv1-svg/reporte-pedidos-serviall.git

# 8. Sube los archivos
git push -u origin main
```

### Paso 3: Verificar
1. Ve a https://github.com/patriciomdv1-svg/reporte-pedidos-serviall
2. Deberías ver:
   - ✅ README.md mostrado automáticamente
   - ✅ reporte_pedidos_serviall.html
   - ✅ .gitignore

---

## Opción 2: Subir Archivos Directamente en GitHub (Sin Git)

Si no tienes Git instalado:

### Paso 1: Crear el Repositorio
1. Ve a https://github.com/new
2. Nombre: `reporte-pedidos-serviall`
3. Public, sin README, sin .gitignore
4. Clic en "Create repository"

### Paso 2: Subir Archivos
1. En la página del nuevo repositorio, haz clic en **"uploading an existing file"**
2. Arrastra los 3 archivos:
   - `reporte_pedidos_serviall.html`
   - `README.md`
   - `.gitignore`
3. En "Commit changes":
   - Mensaje: `Initial commit: Sistema DIFOT y reporte de pedidos`
4. Haz clic en **"Commit changes"**

---

## Opción 3: Usando GitHub Desktop (Interfaz Gráfica)

### Paso 1: Descargar GitHub Desktop
1. Ve a https://desktop.github.com/
2. Descarga e instala

### Paso 2: Crear Repositorio
1. Abre GitHub Desktop
2. File → New Repository
3. Nombre: `reporte-pedidos-serviall`
4. Local path: Selecciona donde quieres el proyecto
5. Clic en "Create Repository"

### Paso 3: Agregar Archivos
1. Copia los 3 archivos a la carpeta del proyecto
2. GitHub Desktop detectará los archivos automáticamente
3. En "Summary": escribe `Initial commit: Sistema DIFOT`
4. Clic en "Commit to main"
5. Clic en "Publish repository"
6. Marca **"Public"**
7. Clic en "Publish repository"

---

## 🔐 Si Te Pide Autenticación

GitHub puede pedirte que te autentiques:

### Opción A: Personal Access Token (Recomendado)
1. Ve a https://github.com/settings/tokens
2. Clic en "Generate new token (classic)"
3. Nombre: `reporte-pedidos-serviall-upload`
4. Selecciona: `repo` (todos los permisos de repositorio)
5. Clic en "Generate token"
6. **COPIA EL TOKEN** (solo se muestra una vez)
7. Cuando Git pida contraseña, usa el token en lugar de tu contraseña

### Opción B: SSH (Avanzado)
Si prefieres SSH, sigue: https://docs.github.com/en/authentication/connecting-to-github-with-ssh

---

## ✅ Verificación Final

Una vez subido, verifica:
1. El README.md se muestra correctamente en la página principal
2. El archivo HTML es descargable
3. El repositorio está marcado como Public

## 🌐 Habilitar GitHub Pages (Opcional)

Para que el HTML sea accesible directamente desde un link web:

1. Ve a tu repositorio: https://github.com/patriciomdv1-svg/reporte-pedidos-serviall
2. Settings → Pages (en el menú izquierdo)
3. En "Source": selecciona **"main"** branch
4. Clic en "Save"
5. Espera 1-2 minutos
6. Tu sitio estará disponible en:
   ```
   https://patriciomdv1-svg.github.io/reporte-pedidos-serviall/reporte_pedidos_serviall.html
   ```

---

## 🆘 ¿Problemas?

### Error: "remote origin already exists"
```bash
git remote remove origin
git remote add origin https://github.com/patriciomdv1-svg/reporte-pedidos-serviall.git
```

### Error: "Permission denied"
- Verifica que estás usando el token correcto
- O usa GitHub Desktop que maneja la autenticación automáticamente

### No tengo Git instalado
- Descarga desde: https://git-scm.com/downloads
- O usa la Opción 2 (subir archivos directamente)

---

**¿Dudas?** Consulta la documentación oficial: https://docs.github.com/en/get-started
