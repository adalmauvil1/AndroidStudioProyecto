Documento de Contenidos: Iruña Rock App
1. Datos Generales y Pantalla de Inicio (InicioFragment)
Nombre del Festival: Iruña Rock Festival
Eslogan: ¡Iruñea sutan! El mayor festival de rock, punk y mestizaje de Navarra.
Fechas: 28 y 29 de mayo de 2027 (o 29 y 30 de mayo de 2026, según la edición que prefieras poner)
Lugar: La Ciudadela — Pamplona / Iruña (Navarra)
Descripción del evento (para tu TextView): 
"El festival de referencia en Navarra vuelve a rugir en el corazón de Pamplona. Dos jornadas intensas de punk, rock urbano, rap combativo y fiesta al aire libre en el recinto histórico de La Ciudadela. ¡Reúne a tu cuadrilla y prepárate para vivir el mejor directo!" 
Botón Principal: CONSEGUIR ABONOS (Te lleva a la pestaña de Entradas).

2. Cartel de Artistas (ArtistasFragment)
Aquí tienes 8 bandas reales del cartel de Iruña Rock (superando el mínimo de 6 que pide el enunciado), con descripciones listas para tus CardView: 
Non Servium
Género: Punk / Oi!
Descripción: "Referentes indiscutibles del punk estatal que regresan a Iruñea con un directo arrollador y sus himnos más coreados." 
Segismundo Toxicómano
Género: Punk Rock
Descripción: "Potencia pura desde Gasteiz. Una descarga de adrenalina, velocidad y actitud sobre el escenario."
Soziedad Alkoholika
Género: Thrash / Hardcore Punk
Descripción: "Una de las bandas más míticas y contundentes de la escena, garantía de pogo y sonido demoledor." 
Sons of Aguirre & Scila
Género: Rap Metal
Descripción: "Rap combativo, metal sin concesiones y sátira afilada en uno de los directos más explosivos del cartel."
Josetxu Piperrak
Género: Punk Rock / Clásico
Descripción: "Leyenda viva del punk navarro listo para hacer saltar y dejarse la voz a todo el recinto." 
Jarfaiter
Género: Rap / Música Urbana
Descripción: "Crónica callejera sin filtros y actitud punk en formato rap para poner patas arriba La Ciudadela."
Zea Mays
Género: Rock Alternativo
Descripción: "La banda bilbaína aporta fuerza melódica, emoción y la inconfundible voz de Aiora Renteria." 
La Mala Pékora
Género: Mariachi Rock / Mestizaje
Descripción: "Descontrol, fiesta y ritmos mariachi-rock desde Navarra capaces de poner a bailar a todo el público." [

3. Programación y Horarios (ProgramacionFragment)
Horarios organizados por días para que puedas ponerlos en un RecyclerView o divididos en dos bloques:
Viernes (Jornada 1 — Apertura 17:00 h)
17:30 h — La Mala Pékora (Escenario Ciudadela)
19:00 h — Jarfaiter (Escenario Ciudadela)
20:45 h — Zea Mays (Escenario Ciudadela)
22:30 h — Soziedad Alkoholika (Escenario Ciudadela)
00:30 h — Sons of Aguirre & Scila (Escenario Ciudadela)
Sábado (Jornada 2 — Apertura 17:00 h)
17:30 h — Nafarroa 1512 (Escenario Ciudadela)
19:00 h — Josetxu Piperrak (Escenario Ciudadela)
20:45 h — Segismundo Toxicómano (Escenario Ciudadela)
22:30 h — Non Servium (Escenario Ciudadela)
00:30 h — Kaos Urbano (Escenario Ciudadela) 

4. Solicitud de Entradas (EntradasFragment)
Título: Reserva tu Abono — Iruña Rock
Texto informativo: "Introduce tu nombre para generar tu pulsera / pase nominativo de acceso a La Ciudadela."
Campo EditText: Hint "Nombre y apellidos del asistente"
Botón de acción: SOLICITAR ENTRADA
Mensajes Toast:
Campo vacío: "¡Ey! Escribe tu nombre antes de pedir tu entrada."
Correcto: "¡Abono generado! Nos vemos en La Ciudadela."



5. Pantalla de Confirmación (ConfirmacionActivity)
Título: ¡ABONO CONFIRMADO!
Mensaje dinámico (con el nombre del usuario):
"¡Aupa, [Nombre]! Tu pase para el Iruña Rock en La Ciudadela (Pamplona) ya está listo."
Datos extra en la tarjeta del ticket:
Recinto: La Ciudadela, Iruña / Pamplona
Tipo de acceso: Abono General 2 Días
Código de entrada: #IRUNAROCK-2027 [1]


Botón: VOLVER AL CARTEL (finish())



