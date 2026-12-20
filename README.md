# Mis enlaces

Página estática para GitHub Pages. Todos pueden **ver** los enlaces; solo tú puedes **añadir, editar o borrar** desde `/admin/`.

## Cómo funciona la seguridad
GitHub Pages no tiene servidor, así que el panel `/admin/` guarda los cambios escribiendo `links.json` en tu repositorio con la API de GitHub. Eso solo es posible con **tu token personal**. Cualquiera puede abrir `/admin/`, pero sin tu token no puede guardar nada.

## Puesta en marcha
1. Crea un repositorio público en GitHub (por ejemplo `mis-enlaces`) y sube todo este contenido.
2. En **Settings → Pages**: Source = *Deploy from a branch*, rama `main`, carpeta `/ (root)`.
3. Crea un token en **Settings → Developer settings → Personal access tokens → Fine-grained tokens**:
   - Repository access: *Only select repositories* → solo este repo
   - Permissions → **Contents: Read and write**
   - Pon una caducidad y guárdalo en un lugar seguro.
4. Abre `https://TU-USUARIO.github.io/mis-enlaces/admin/`, pega el token y pulsa **Conectar**.
5. Añade enlaces y pulsa **Publicar cambios**. En 1–2 minutos se verán en la página pública.

## Archivos
- `index.html` – página pública (buscador, categorías, tema claro/oscuro, estilo rojo)
- `admin/index.html` – panel privado
- `links.json` – los datos (también puedes editarlo a mano en GitHub)
- `estilos.css` – estilos compartidos

## Consejos
- No compartas el token ni lo pegues en equipos que no sean tuyos; usa **Cerrar sesión** al terminar.
- Si sospechas que se filtró, bórralo en GitHub y crea otro.

## Imágenes
Desde el panel puedes subir un **logo** para la banda del título y una **imagen de portada** para cada enlace. Se reducen solas de tamaño y se guardan en la carpeta `images/` del repositorio al pulsar **Publicar cambios**.
