# Autoevaluación del proyecto
## 1. ¿El Join duplicó vuelos por códigos IATA repetidos?
Se detectó el código Big en tres registros del catálogo.
Se excluyeron esos registros porque ningún vuelo tenía Big como
origen. El left join conservó los 1,391,578 vuelos originales.
Hubo 14,416 vuelos sin coincidencia, conservados como no
identificados para el análisis por estado.
## 2. ¿Se comprobó el lineSep del catálogo de aeropuertos?
Se utilizó el separador de campos tabulador y el separador de
líneas \r, tal como advierte el enunciado. Se comprobó el esquema
y se obtuvieron 526 registros, frente a los 525 del PDF.
Tras excluir los tres registros Big quedaron 523.
## 3. ¿Las categorías cubren los retrasos negativos?
Sí. Los retrasos menores o iguales a cero son A tiempo.
De 1 a 15 minutos son Leve; de 16 a 60, Moderado; y los
superiores a 60, Severo. No se observaron categorías nulas.
## Verificación de resultados
- A tiempo: 799851; Leve: 288571.
- Moderado: 209171; Severo: 93985.
- Ruta más frecuente: SFO-LAX (3232 vuelos).
- Retraso medio: noche 16.55 min; tarde 14.92 min;
mañana 7.27 min; madrugada 4.46 min.
