# Solartec - Renewable Energy Website Template (Magda.pro)

Este repositorio contiene una versión del template "Solartec - Renewable Energy Website Template" personalizada para el proyecto local.

Origen del template:
- Template: Solartec - Renewable Energy Website Template
- Autor: HTML Codex
- Enlace del template: https://htmlcodex.com/renewable-energy-website-template

Descripción rápida:
- Sitio estático en HTML/CSS/JS. Archivos principales en la raíz (`index.html`, `about.html`, `service.html`, ...), hojas de estilo en `css/` y scripts en `js/`.

Cómo ver el proyecto localmente
1. Abrir `index.html` en un navegador (doble clic) o usar un servidor estático como `Live Server` en VS Code.

Preparar y subir a GitHub (comandos)
> Reemplaza la URL del remoto si es necesario. Estos comandos asumen que estás en la carpeta del proyecto:

```powershell
cd "C:\Users\lizza\OneDrive\Desktop\PROYECTO_MAGDALE"
# Inicializar repo si no existe
git init
git add -A
git branch -M main
git commit -m "Initial commit"
# Añadir remote y empujar (requiere autenticación)
git remote add origin https://github.com/Liwony08/Magda.pro.git
git push -u origin main
```

Notas sobre autenticación
- GitHub ya no permite autenticación por contraseña. Usa un token personal (PAT) o configura GitHub CLI (`gh auth login`) para autenticar el push.
- Si el push falla con un error de autenticación, crea un PAT en https://github.com/settings/tokens y usa ese token como contraseña cuando Git lo solicite, o usa `gh`.

Licencia del template
- Revisa `LICENSE.txt` incluido en el proyecto para los detalles de la licencia del template original.

Contacto
- Si quieres que yo (o alguien) haga el push por ti, necesitarás compartir un token o configurar el acceso; por seguridad es preferible que lo hagas desde tu máquina. Puedo guiarte paso a paso.
