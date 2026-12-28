# 📅 ARA 5865 · Planificador · Calendario Astronómico

[![CI](https://github.com/allyxzs/ara5865/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5865/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5865/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5865/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5865/)

## Acerca de
Agente local-first y trilingüe de cielo nocturno para **Calendario Astronómico** en el rol de **Planificador**. **Función:** Calendario anual de eventos del cielo. Planifica fechas, objetivos, tareas y recordatorios para el cielo nocturno.

- 📅 Calendario anual de eventos del cielo
- 📅 Calendario Astronómico: define la fecha objetivo y trabaja hacia atrás
- 📅 Prepara linterna roja, ropa abrigada y tu lista
- 📅 Registra lo que viste y revisa la sesión después

## Captura
![ARA 5865 screenshot](docs/screenshot.png)

## Demostración
![ARA 5865 demo](docs/demo.gif)

## Cómo usar
Abre la página en vivo, elige English, Português o Español (la elección se guarda) y usa las herramientas de la página. Tus entradas se guardan automáticamente en este navegador.

## Privacidad, seguridad y límites
Todo funciona localmente: los datos quedan en tu navegador (localStorage), sin cuentas y sin rastreo. Seguridad del cielo: nunca mires directo al Sol; observación solar solo con filtro solar certificado. Herramienta educativa, sin sustituir pronósticos oficiales ni orientación de observatorios.

## Desarrollo
Crystal is the primary language: the tested core lives in `src/ara5865.cr` with specs in `spec/ara5865_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
