# Bingo en sala

Página estática (un solo `index.html`) con Firebase Firestore y acceso anónimo. No necesita compilación.

## Archivos

- `index.html`: la app completa.
- `firestore.rules`: reglas de seguridad para pegar en Firebase.
- `vercel.json`: configuración mínima para Vercel.

## 1. Reglas de Firestore

1. Firebase Console → Firestore Database → pestaña **Reglas**.
2. Reemplaza todo el contenido por el de `firestore.rules`.
3. Toca **Publicar**.

## 2. Subir a GitHub

1. Crea un repositorio vacío en GitHub.
2. Sube los tres archivos a la raíz del repositorio (botón **Add file → Upload files**).

## 3. Desplegar en Vercel

1. vercel.com → **Add New → Project** y elige el repositorio.
2. Framework Preset: **Other**. Deja vacíos Build Command y Output Directory.
3. Toca **Deploy**.

## 4. Autorizar el dominio en Firebase

Sin este paso el acceso anónimo falla en producción.

1. Firebase Console → Authentication → **Configuración** → **Dominios autorizados**.
2. Toca **Añadir dominio** y escribe el de Vercel, por ejemplo `bingo-sala.vercel.app`. Si luego conectas un dominio propio, añádelo también.

## Notas

- La configuración de Firebase en `index.html` es pública por diseño. Lo que protege los datos son las reglas.
- Cada jugador es una identidad anónima de Firebase. Si borra los datos del navegador, pierde su lugar en la sala.
- El límite de 10 jugadores lo aplica la app, no las reglas de Firestore.
