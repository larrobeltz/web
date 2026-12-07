# 🏀 Larrobeltz Saskibaloi Taldea — Web Oficial

Bienvenido/a al repositorio oficial de la página web de **Larrobeltz Saskibaloi Taldea**, el club de baloncesto de Alonsotegi (Bizkaia). Este proyecto es una web estática, moderna, *responsive* y bilingüe (Castellano / Euskera) diseñada para dar a conocer la historia, los valores, los equipos, los horarios y toda la información del club.

---

## 💡 CÓMO ACTUALIZAR LA WEB CADA TEMPORADA

Toda la información dinámica de cada temporada se encuentra en el fichero JSON *temporada.json*. El resto de texto estático se encuentra en el fichero index.html. La actualización del fichero "temporada.json" se puede hacer de dos formas:
- Forma automática mediante editor.html (https://larrobeltz.github.io/web/editor.html) (RECOMENDADO).
- Forma manual editando directamente el fichero JSON.

## FORMA FÁCIL Y AUTOMÁTICA: EL EDITOR VISUAL (editor.html)

Abre editor.html en el navegador (la misma web, en la raíz del repositorio), edita los datos en formularios
y pulsa "Guardar en GitHub". El editor guarda directamente data/temporada.json en el repositorio
larrobeltz/web (rama main) y la web se actualiza sola en 1-2 minutos. No hay que descargar ni subir nada.

Para poder editar contenido el editor pide un "token" de GitHub.

Si nunca se ha generado un token habrá que seguir los siguientes pasos.
  1. Con la cuenta del club, abre https://github.com/settings/personal-access-tokens/new
  2. Token name: Editor web Larrobeltz. Expiration: la que prefieras (hay que renovarlo al caducar).
  3. Repository access: "Only select repositories" > larrobeltz/web.
  4. Permissions > "Add permissions" > marcar "Contents" y, en la lista, cambiar su acceso de
     "Read-only" a "Read and write".
  5. Generate token, copiarlo (empieza por github_pat_) y pegarlo en el editor ("Conectar con GitHub").
El token es una llave de escritura del repositorio: no se comparte. Si caduca o se pierde, se crea otro.

Logos y documentos: en las pestañas Patrocinadores y Documentos hay botones "Subir logo..." y
"Subir un archivo..." que guardan la imagen en img/patrocinadores/ y el documento en docs/ del repositorio.

Cada guardado queda en el historial de GitHub (pestaña Commits), desde donde se puede deshacer.
Si el editor avisa de que el fichero ha cambiado en GitHub, no se ha guardado nada para no pisar
cambios: usa "Descargar copia", recarga la página y repite los cambios.
"Descargar copia" baja un temporada.json a tu ordenador, sin publicar nada. "Abrir fichero..." permite
cargar uno.

## FORMA MANUAL: EDITAR JSON
Si lo prefieres, también se puede editar a mano directamente el fichero JSON temporada.json ubicado en https://github.com/larrobeltz/web/data/

## 🌟 Características principales de la página

* **Design & UX:** Estilo oscuro (*Dark Mode*) deportivo, limpio e impactante.
* **100% Responsive:** Adaptado para móviles, tablets y ordenadores.
* **Bilingüe (ES / EU):** Selector de idioma estático superior para cambiar al instante entre castellano y euskera.
* **Estructura Completa:**
  * **Inicio / Hero:** Presentación del club y llamados a la acción.
  * **Valores:** Identidad, compromiso social y deportivo.
  * **Historia:** Reseña histórica desde la fundación del club en 2009.
  * **Equipos y Cuerpo Técnico:** Información sobre las categorías (Eskola, Premini, Infantil A, Infantil B, Junior).
  * **Horarios:** Cuadrante completo de entrenamientos.
  * **Cuotas:** Información sobre las matrículas para la temporada.
  * **Contacto y Mapa:** Formulario de contacto y ubicación interactiva del Frontón Municipal de Alonsotegi.
  * **Tienda:** Acceso a la tienda del club para poder comprar ropa, merchandising, etc.
---

## 🛠️ Tecnologías utilizadas

* **HTML5** semántico.
* **Tailwind CSS** (vía CDN) para un diseño moderno y ágil.
* **JavaScript Vanilla** para la gestión bilingüe y la interactividad.
* **GitHub Pages** para el alojamiento web estático.

---
