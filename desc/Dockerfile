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
