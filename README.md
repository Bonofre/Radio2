# 📻 Su Radio 93.5 FM · Visviri

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap_5-7952B3?logo=bootstrap&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)

Sitio web de **Su Radio 93.5 FM**, radio comunitaria de **Visviri**, en el altiplano de la Región de Arica y Parinacota, *"donde nace Chile"*. Permite escuchar la señal en vivo desde cualquier lugar del mundo.

---

## 🎯 Objetivo

Una radio de un pueblo fronterizo llega solo hasta donde alcanza su antena. Este sitio le da **presencia en internet**: los visvireños que viven lejos pueden seguir escuchándola, y cualquiera puede conocer la zona.

## ✨ Funcionalidades

- **Reproductor en vivo** flotante, con play/pausa y control de volumen, que sigue visible mientras navegas.
- **Clima de Visviri en tiempo real**.
- Sección sobre la historia de Visviri y de la radio.
- **Videos de la zona** en un carrusel.
- Contacto y enlaces a todas las redes sociales.
- Diseño adaptable a celular con Bootstrap 5.

## 🏗️ Cómo funciona el clima

```mermaid
flowchart LR
    B[🌐 Navegador<br/>weather.js] -->|GET /weather| API[weather-api<br/>Flask]
    API -->|lat/lon de Visviri + API key| OW[OpenWeather]
    OW --> API --> B
```

La API key de OpenWeather **nunca llega al navegador**: queda en el servidor, en una variable de entorno, y una pequeña API en Flask hace de intermediaria.

## 🚀 Levantarlo

```bash
# Sitio
python3 -m http.server 8000

# API del clima
cd weather-api
pip install -r requirements.txt
export OPENWEATHER_API_KEY=tu_clave
python app.py
```

---
Desarrollado por **Brayan Onofre Calle** · [Portafolio](https://bonofreproyectos.cl)
