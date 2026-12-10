# Gastos compartidos (web app)

## 1. Crear el proyecto en Firebase (gratis, plan Spark)
1. Entra en https://console.firebase.google.com → "Añadir proyecto".
2. Compilación → Authentication → Comenzar → pestaña "Método de acceso" → activa **Anónimo**.
3. Compilación → Firestore Database → Crear base de datos (modo producción, región europea).
4. En la pestaña "Reglas" de Firestore pega el contenido de `firestore.rules` y publica.
5. Configuración del proyecto (rueda dentada) → "Tus apps" → icono web `</>` → registra la app y copia el objeto `firebaseConfig`.
6. Pégalo al principio del script de `index.html`.

## 2. Publicar (hosting gratis)
    npm install -g firebase-tools
    firebase login
    firebase init hosting   (elige tu proyecto; carpeta pública: .  ; NO sobrescribir index.html)
    firebase deploy --only hosting
Obtendrás una URL tipo https://tu-proyecto.web.app

## 3. Instalar en los móviles
- iPhone: abre la URL en Safari → Compartir → "Añadir a pantalla de inicio".
- Android: abre la URL en Chrome → menú ⋮ → "Instalar aplicación" / "Añadir a pantalla de inicio".

## 4. Primer uso
- Elena abre la app → "Crear un grupo nuevo" → escribe su nombre → aparece un código.
- Alvaro abre la app → "Unirme con un código" → su nombre + el código.
