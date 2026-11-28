# Ruta Local — Publicación y respaldo del catálogo

Sitio estático de prueba para que visitantes y aliados consulten el catálogo
de experiencias de turismo de barrio, recorridos culturales y talleres.

## URLs

- URL principal: [PEGAR URL DE GITHUB PAGES]
- Versión final presentada: [Versión 2]

## Infraestructura

- **GitHub:** repositorio, control de versiones y permisos.
- **GitHub Pages:** alojamiento principal del sitio.
- **GitHub Actions:** despliegue automático y rollback por versión.
- **ZIP local:** respaldo de archivos fuera de GitHub.
- **Netlify:** alojamiento de respaldo independiente.

## Permisos

| Rol | Acceso | Puede hacer |
|---|---|---|
| Visitante | Lectura pública | Consultar la URL del catálogo |
| Encargado de actualizar | Escritura / Write | Editar archivos y hacer commits |
| Coordinación / dueño | Administración / Admin | Configurar Pages, administrar accesos y conservar el respaldo |

## Actualizar el catálogo

1. La persona autorizada edita `index.html` o `styles.css`.
2. Hace commit en la rama `main`.
3. Espera la publicación automática en GitHub Pages.
4. Abre la URL principal y verifica la versión y los estilos.

## Rollback en GitHub Pages

1. Entrar a **Actions**.
2. Seleccionar **Publicar sitio Ruta Local**.
3. Pulsar **Run workflow**.
4. Pegar en `version` el SHA del commit correcto.
5. Ejecutar el workflow y esperar que termine.
6. Abrir la URL principal y verificar la versión recuperada.

También se puede hacer rollback permanente con:

```bash
git revert SHA --no-edit
git push
```

## Respaldo y continuidad

El ZIP `respaldo-ruta-local-v.zip` contiene una versión funcional del sitio
y se conserva fuera de GitHub.

Si GitHub Pages falla, una persona autorizada puede entrar a Netlify,
subir la carpeta actualizada y seguir publicando el catálogo.


## Limitación y mejora

No hay failover automático ni redirección de dominio.
La sincronización entre GitHub y Netlify es manual.

Mejora priorizada: mantener una segunda copia del respaldo controlada por
otro integrante y documentar un procedimiento para publicar en un tercer
alojamiento si fuera necesario.
