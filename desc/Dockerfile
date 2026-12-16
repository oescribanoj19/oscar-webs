FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
# Parche Zegama 2027: 29-30 de mayo, una semana antes de la carrera,
# inscripciones abiertas, 60 € sábado y domingo, botón Quiero mi plaza.
# index.html (7,27 MB) no carga en el editor web de GitHub, así que el
# cambio se aplica sobre el fichero servido durante el build. Si el texto
# de origen cambia, las comprobaciones grep hacen fallar el build.
RUN sed -i \
  -e 's|"mes": "Junio", "dest": "Zegama"|"mes": "Mayo", "dest": "Zegama"|g' \
  -e 's|>Junio<|>Mayo<|g' \
  -e 's|una semana después de la carrera\. Sin sorteo\.|una semana antes de la carrera. Sin sorteo. Inscripciones abiertas: 60 € el fin de semana, sábado y domingo.|g' \
  -e 's|Recorremos el trazado de la maratón una semana después de la carrera:|Recorremos el trazado de la maratón una semana antes de la carrera, con inscripciones abiertas (60 €, sábado y domingo):|g' \
  -e 's|Lista de interés abierta|Inscripciones abiertas · 60 €|g' \
  -e 's|Avísame de esta salida|Quiero mi plaza|g' \
  -e 's|Quiero ir a Zegama|Quiero mi plaza|g' \
  -e 's|Zegama, 12 y 13 de junio|Zegama, 29 y 30 de mayo de 2027 · 60 €|g' \
  -e 's|Hola%2C%20me%20interesa%20la%20salida%20de%20Zegama%20%28junio%202027%29.%20%C2%BFMe%20avis%C3%A1is%20cuando%20abr%C3%A1is%20plazas%3F|Hola%2C%20quiero%20mi%20plaza%20en%20Zegama%20el%2029%20y%2030%20de%20mayo%20de%202027%20%2860%20%E2%82%AC%29|g' \
  -e 's|Hola%2C%20quiero%20apuntarme%20a%20la%20salida%20de%20Zegama%20del%2012%20y%2013%20de%20junio%20de%202027.|Hola%2C%20quiero%20mi%20plaza%20en%20Zegama%20el%2029%20y%2030%20de%20mayo%20de%202027%20%2860%20%E2%82%AC%29.|g' \
  -e 's|<div><dt>Incluye</dt>|<div><dt>Precio</dt><dd>60 €, sábado y domingo. Inscripciones abiertas. Plaza confirmada por escrito tras WhatsApp/pago.</dd></div><div><dt>Incluye</dt>|g' \
  -e 's|<dt>Sábado, 7:30</dt>|<dt>Sábado 29 de mayo, 7:30</dt>|g' \
  -e 's|<dt>Domingo, 9:00</dt>|<dt>Domingo 30 de mayo, 9:00</dt>|g' \
  /usr/share/nginx/html/index.html \
 && grep -q 'Zegama, 29 y 30 de mayo de 2027' /usr/share/nginx/html/index.html \
 && grep -q 'Quiero mi plaza' /usr/share/nginx/html/index.html \
 && grep -q '<dt>Precio</dt>' /usr/share/nginx/html/index.html \
 && ! grep -q 'Lista de interés abierta' /usr/share/nginx/html/index.html \
 && ! grep -q 'una semana después de la carrera' /usr/share/nginx/html/index.html
# Parche 2026-12-16: cookies, desplegables, viajes de autor y FAQ.
# Causa cookies: la regla .ck{display:flex} pisa el atributo hidden, así que
# Aceptar/Rechazar guardaban la elección pero el banner seguía visible y
# tapaba el botón de WhatsApp y los enlaces legales del pie.
# Causa desplegables: mouseenter abría el menú y el clic siguiente lo cerraba.
# Atlas/Madeira: información visible en la propia web antes de salir a
# WhatsApp (sin fechas exactas ni precio inventados: a confirmar).
# FAQ: el texto del viernes/viaje organizado es de salidas de un día o
# fin de semana, no de los viajes de autor.
RUN sed -i \
  -e 's|</head>|<style>[hidden]{display:none!important}.ck[hidden]{display:none!important}</style></head>|' \
  -e "s|if(cur===b.getAttribute('data-dd')) close(); else open(b.getAttribute('data-dd'),b)|open(b.getAttribute('data-dd'),b)|" \
  -e 's|Altitud, frío y grupo pequeño. Nivel avanzado.</p>|Altitud, frío y grupo pequeño. Nivel avanzado.</p><details class="acc"><summary>Información del viaje Atlas</summary><p>Viaje de autor en mayo de 2027. Fechas exactas y precio a confirmar por WhatsApp. Tres cumbres de más de 4.000 m en el Alto Atlas: Toubkal (4.167 m), Ouanoukrim (4.089 m) y M’Goun (4.071 m). Nivel avanzado, altitud, frío y grupo pequeño. La reserva se hace por WhatsApp, sin formulario ni pago en esta web: antes de apuntarte te confirmamos plaza, fechas, precio y qué incluye.</p></details>|' \
  -e 's|Cinco días de senderos entre levadas, laurisilva y crestas volcánicas.</p>|Cinco días de senderos entre levadas, laurisilva y crestas volcánicas.</p><details class="acc"><summary>Información del viaje Madeira</summary><p>Viaje de autor en noviembre de 2027. Fechas exactas y precio a confirmar por WhatsApp. Cinco días de senderos entre levadas, laurisilva y crestas volcánicas: Pico do Arieiro, Pico Ruivo y Fanal. Nivel medio, a ritmo tranquilo y con paradas largas. La reserva se hace por WhatsApp, sin formulario ni pago en esta web: antes de apuntarte te confirmamos plaza, fechas, precio y qué incluye.</p></details>|' \
  -e 's|<h3 class="h3big">Antes de apuntarte</h3>|<h3 class="h3big">Antes de apuntarte</h3><p>Estas respuestas son para las salidas de un día y de fin de semana. Los viajes de autor, como Atlas y Madeira, tienen sus propias fechas, organización y condiciones: pide la información de cada viaje por WhatsApp.</p>|' \
  -e 's|No. Te guiamos en la montaña el sábado y el domingo.|En las salidas de un día y de fin de semana no es un viaje organizado: te guiamos en la montaña el sábado y el domingo.|' \
  -e 's|No. El briefing es el sábado por la mañana;|En las salidas de fin de semana, no hace falta llegar el viernes. El briefing es el sábado por la mañana;|' \
  /usr/share/nginx/html/index.html \
  && grep -q 'ck\[hidden\]' /usr/share/nginx/html/index.html \
  && grep -q 'Información del viaje Atlas' /usr/share/nginx/html/index.html \
  && grep -q 'Información del viaje Madeira' /usr/share/nginx/html/index.html \
  && grep -q 'viajes de autor, como Atlas y Madeira' /usr/share/nginx/html/index.html \
  && ! grep -q "if(cur===b.getAttribute('data-dd')) close" /usr/share/nginx/html/index.html
