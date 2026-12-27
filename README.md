# SQL Quest: programa de entrenamiento de SQL

Simulador de tus primeros meses en el equipo de datos de **Nexo Market**, una tienda en línea ficticia:

- **3 niveles:** Junior, Semi-senior y Senior.
- **15 días de trabajo y 70 retos.**
- **Evaluaciones** al final de cada nivel para pasar al siguiente.
- **Code review de un senior** en cada consulta. Es automático y, si quieres, también con IA de Gemini.

Todo es **un solo archivo**: `index.html`. La base de datos (SQLite) se genera y se ejecuta dentro del navegador, así que no hace falta backend ni base de datos externa. Tu progreso se guarda en el navegador.

---

## Opción 1: GitHub Pages (gratis, recomendado)

1. Crea una cuenta en https://github.com si no tienes una.
2. Crea un repositorio nuevo, por ejemplo `sql-quest`. Puede ser público o privado; GitHub Pages en repositorios privados requiere un plan de pago.
3. Pulsa **Add file → Upload files**, sube `index.html` y confirma con **Commit changes**.
4. Ve a **Settings → Pages**. En **Branch** elige `main` y la carpeta `/ (root)`, y pulsa **Save**.
5. En 1 o 2 minutos tendrás tu plataforma en `https://TU-USUARIO.github.io/sql-quest/`.

Para actualizarla más adelante, sube de nuevo el `index.html`.

## Opción 2: Netlify Drop (gratis, sin Git)

1. Entra en https://app.netlify.com/drop.
2. Arrastra la carpeta que contiene `index.html`.
3. Netlify te da una URL pública al instante. Crea una cuenta para que no se borre.

## Opción 3: En tu computadora

Abre una terminal en la carpeta del archivo y ejecuta:

```powershell
python -m http.server 8000
```

Luego abre http://localhost:8000 en tu navegador.

---

## Conectar el entrenador con IA (Gemini)

1. Saca una API key gratis en https://aistudio.google.com/apikey.
2. Abre tu plataforma, pulsa **Perfil** y pega la key en **API key de Gemini**.
3. Deja el modelo en `gemini-2.5-flash` o escribe otro que tengas disponible, por ejemplo uno más nuevo.
4. Opcional: marca **Pedir review a la IA automáticamente** para recibir un code review con IA cada vez que ejecutes un reto.
5. Pulsa **Guardar ajustes de IA**.

Con la IA activada:
- **Review con IA:** el senior de tu nivel (Lucía, Diego o Valeria) revisa tu consulta. Te da el veredicto, qué está bien, qué mejorar, cómo se hace en la vida real y una pregunta de entrevista.
- **Preguntar:** puedes conversar con el senior sobre el reto: por qué falla, cómo se haría en BigQuery o Snowflake, qué significa un error.
- Si tu consulta está mal, el senior **no te da la solución**: te da pistas.

### Seguridad de tu API key

- La key se guarda solo en el navegador donde la escribes (localStorage). Nunca va dentro del archivo, así que puedes subir `index.html` a un repositorio público sin exponerla.
- Recomendado: en Google AI Studio o en Google Cloud Console, restringe la key por **sitio web (HTTP referrer)** a tu dominio, por ejemplo `https://TU-USUARIO.github.io/*`.
- El consumo de Gemini corre por tu cuenta de Google. El nivel gratuito de los modelos Flash suele bastar para practicar.

> La versión que se abre dentro de Claude no puede llamar a Gemini, porque Claude bloquea las conexiones externas. Allí recibes el code review automático integrado. La IA funciona en cualquiera de las tres opciones de arriba.

---

## Llevar tu progreso a otro navegador

Entra en **Perfil → Copiar código de progreso** y, en el otro navegador, ve a **Perfil → Importar progreso** y pega el código.

## Qué cubre el programa

| Nivel | Días |
|---|---|
| Junior | Conoce la casa · Preguntas del negocio · Texto y fechas · Uniendo tablas · **Evaluación del periodo de prueba** |
| Semi-senior | Calidad de datos · Subconsultas y conjuntos · Modelado y DML · Pipelines ETL · **Evaluación semestral** |
| Senior | Analítica avanzada · Producto y embudo · Ventanas avanzadas y recursión · Rendimiento y entrevistas · **Incidente en producción** |

La base tiene 12 tablas, generadas con datos realistas y con los problemas de calidad típicos de una empresa real: clientes, productos, categorías, empleados, pedidos, detalle_pedido, pagos, devoluciones, envíos, eventos_web, una tabla de staging y una dimensión del warehouse.
