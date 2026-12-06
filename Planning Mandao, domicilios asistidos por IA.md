# Planning: Mandao, domicilios asistidos por IA

Mandao: proyecto para la hackathon del Bootcamp AWS de Código Facilito, más un prototipo local de Jarvis que comparte la misma base de IA.

Nombre: **Mandao**, una sola marca para la web y la app móvil. Repositorios o carpetas: `mandao-api`, `mandao-web` y `mandao-mobile`.

## Problema y solución (borrador para la presentación)

**El problema.** Doña Tatiana tiene un restaurante de barrio y recibe los pedidos por WhatsApp y por teléfono. A la hora del almuerzo se le cruzan los mensajes, anota mal direcciones y pierde pedidos. Las grandes apps de domicilios le cobran comisiones altas y no le dan control sobre sus repartidores. Del otro lado, don Jorge, de 28 años, es desarrollador y vive ocupado: no tiene tiempo de navegar menús en una app y prefiere pedir hablando mientras trabaja.

**La solución.** Mandao permite pedir hablando o escribiendo, como en una conversación: "quiero algo vegetariano por menos de 30 mil". El asistente de IA consulta el menú real, arma el pedido y lo envía al panel del restaurante. El repartidor lo recibe en su celular y el cliente ve su recorrido en el mapa en tiempo real.

**Por qué es técnicamente sólido.** IA con Amazon Bedrock y voz con Polly, API en Laravel con PostgreSQL, web y app móvil sobre la misma API, todo en Docker y desplegado en AWS.

**Pendiente.** Afinar la historia, los datos de apoyo y el guion del video.

## Alcance (MVP)

- Flujo único: el cliente pide, el restaurante acepta, el repartidor entrega, todo visible en un mapa.
- Asistente de IA para pedir por chat o por voz, por ejemplo "quiero algo vegetariano por menos de 30 mil".
- Fuera del alcance: pagos reales, calificaciones, cupones, múltiples ciudades.

## Paneles

- **Cliente:** catálogo de restaurantes, carrito, bot de pedidos por chat o voz, seguimiento en el mapa.
- **Restaurante:** ver pedidos entrantes, aceptar o rechazar, marcar como listo.
- **Repartidor:** ver pedidos asignados, marcar recogido y entregado, su ubicación en el mapa.

## Stack

- **Backend:** Laravel con PostgreSQL en Docker; API REST diseñada desde el inicio para que la usen la web y la app móvil.
- **Frontend:** SPA con React y Vite en `mandao-web`, que consume la API REST; mapa con OpenStreetMap + Leaflet.
- **Autenticación:** Sanctum; la web usa sesión por cookie (SPA) y la app móvil usa tokens. CORS limitado al origen de la web (`FRONTEND_URL`).
- **IA:** Amazon Bedrock con el SDK de AWS para PHP, con una base de conocimiento por restaurante (su menú en PDF) y un agente con el tono de cada negocio, por ejemplo "el asistente de Doña Tatiana".
- **Voz:** entrada con la Web Speech API del navegador (gratis); respuesta con Amazon Polly.
- **Despliegue:** AWS, vigilando el presupuesto de USD 5.

## Cambios de decisión

- **6 de diciembre: de Inertia a SPA.** La web deja de ser React con Inertia dentro de Laravel y pasa a ser una SPA con Vite y React en `mandao-web`. Motivo: la app móvil necesita la API REST de todas formas, así la web y la app consumen lo mismo y cada agente trabaja en su propia carpeta en paralelo. Costo: configurar CORS y la autenticación de Sanctum para la SPA, y cuidar que el `.env` no se suba al repositorio y que el `.env.example` no tenga contraseñas reales.

## Entorno con Docker desde el día 1

- Todo corre en contenedores desde el inicio, en un solo `docker-compose`: app Laravel, PostgreSQL y los servicios que se sumen.
- Docker Desktop con WSL2 y Laravel Sail como base; el mismo entorno se sube luego a AWS.

## App móvil con React Native (en paralelo)

- App con React Native (Expo) que consume la misma API de Laravel, autenticada con Sanctum.
- Prioridad: el panel del repartidor en el celular, que envía su ubicación GPS real al mapa.
- Usa los mismos endpoints REST que la web; no hay pantallas renderizadas por Laravel.
- Se desarrolla en paralelo con orquestación de agentes: un agente para el backend y la API, otro para la web y otro para la app móvil, con el planning como guía común.

## Cronograma hasta la hackathon (18 de diciembre)

1. **5 al 7 de diciembre:** ponerse al día con las dos clases atrasadas; crear el repositorio, Docker, Laravel y la SPA de React.
2. **8 al 10 de diciembre:** modelo de datos (restaurantes, productos, clientes, pedidos, repartidores) y endpoints.
3. **11 al 13 de diciembre:** los tres paneles y el mapa con Leaflet.
4. **14 al 15 de diciembre:** bot de pedidos con Bedrock que consulta el menú real y arma el carrito; voz con Web Speech API y Polly.
5. **16 al 17 de diciembre:** despliegue en AWS, pruebas y guion de demo de 3 minutos.
6. **18 de diciembre:** hackathon.

## Después de la hackathon

- **Jarvis local:** script en Python con Ollama, faster-whisper y Piper; escuchar, transcribir, responder con voz y ejecutar acciones.
- **Mejoras a la app:** DynamoDB para el tracking del repartidor en tiempo real y reutilizar el módulo de voz del Jarvis.
- **Más adelante:** ajuste fino de un modelo abierto con LoRA, alquilando una GPU por horas.

## Ideas técnicas a futuro

- **Rust en el Jarvis local:** las piezas que necesitan velocidad, como el procesamiento de audio, la detección de la palabra de activación o servir un modelo local.
- **Go para tiempo real:** un servicio de WebSockets que reciba la ubicación de varios repartidores a la vez, mientras Laravel maneja la lógica del negocio.
- **Simulación para la demo:** un script que mueve repartidores ficticios por rutas reales del mapa y envía sus posiciones cada pocos segundos; no hace falta una VPN ni dispositivos reales.

## Extra si alcanza el tiempo

- **Pedidos por llamada telefónica:** Amazon Connect conectado al mismo agente de Bedrock, para que el cliente llame y pida hablando.
