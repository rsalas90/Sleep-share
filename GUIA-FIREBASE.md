# Conectar la app a la nube (Firebase)

Se hace una sola vez. Unos 10 minutos.

## 1. Crear el proyecto
1. Entra en https://console.firebase.google.com con tu cuenta de Google.
2. **Crear un proyecto** → nombre `sueno-lucas` → desactiva Google Analytics → **Crear proyecto**.

## 2. Activar el inicio de sesión con Google
1. Menú izquierdo: **Compilación → Authentication → Comenzar**.
2. Pestaña **Método de inicio de sesión** → **Google** → actívalo, elige tu correo de asistencia → **Guardar**.
3. Pestaña **Configuración → Dominios autorizados → Agregar dominio** → escribe `rsalas90.github.io` → **Agregar**.

## 3. Crear la base de datos
1. Menú izquierdo: **Compilación → Firestore Database → Crear base de datos**.
2. Ubicación: **eur3 (europe-west)** → **Siguiente** → **Iniciar en modo de producción** → **Crear**.
3. Pestaña **Reglas**: borra lo que hay, pega el contenido de `reglas-firestore.txt` → **Publicar**.
   (Solo las 4 cuentas de la lista podrán ver o escribir datos.)

## 4. Copiar la configuración
1. Arriba a la izquierda, ⚙️ **Configuración del proyecto**.
2. En **Tus apps**, pulsa el icono **</>** (Web) → apodo `Sueño Lucas` → **Registrar app** (no marques Hosting).
3. Verás un bloque `const firebaseConfig = { apiKey: "...", authDomain: "...", ... };`
4. Copia lo que va **entre las llaves, incluidas las llaves**.

## 5. Pegarlo en la app
En `index.html`, casi al final, busca:

    const FIREBASE_CONFIG = null;

y cámbialo por lo copiado, por ejemplo:

    const FIREBASE_CONFIG = { apiKey: "AIza...", authDomain: "sueno-lucas.firebaseapp.com", projectId: "sueno-lucas", storageBucket: "...", messagingSenderId: "...", appId: "..." };

Sube el `index.html` a GitHub.

Esa configuración no es secreta: puede estar en un repositorio público. Lo que protege los datos son las reglas del paso 3.

## 6. Primera vez
1. Abre la app **en el móvil que ya tiene los datos** y entra con Google: se suben a la nube.
2. Después, en los demás móviles, abre la app y entra con su cuenta: verán lo mismo.
   Si algún móvil no tiene datos todavía, en 💾 → Importar puedes cargar `Lucas_importar_BabyTracker.json` (solo hace falta en uno).
