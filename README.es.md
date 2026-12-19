# 🔢 ARA 2514 · Guía de Lógica · Sudoku

![ARA 2514](docs/banner.svg)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

Nueve números, una cuadrícula, lógica pura

## Qué hace
El sudoku es un rompecabezas de lógica en el que completas una cuadrícula de 9 por 9 de modo que cada fila, columna y caja de 3 por 3 contenga los dígitos del 1 al 9 exactamente una vez. A pesar de los números, no requiere ninguna operación aritmética, solo razonamiento cuidadoso.

Datos con buscador, cuestionario con puntos guardados, favoritos, notas y un desafío interactivo (Verificador de sudoku). Interfaz completa en inglés, portugués y español, con preferencia de idioma guardada. Todo vive solo en tu navegador (localStorage).

## Cómo usarlo
Abre `index.html` en cualquier navegador. Sin build, sin cuenta, sin servidor. Repositorio: https://github.com/allyxzs/ara2514

## Pruebas
`node tests/run.mjs`

## Límites honestos
Un conjunto pequeño y curado de datos para aprender y jugar, no una referencia completa. Puntos, favoritos y notas viven solo en este navegador y desaparecen si se borran los datos del sitio. CI y GitHub Pages no se afirman como activos. Si `.github/workflows/` está presente en este repositorio, comprueba su estado en la pestaña Actions; si está ausente, esa ruta de publicación fue rechazada por la integración de GitHub y sigue pendiente. Este README no afirma una página en vivo.

MIT · ARA 25xx · Centro de la familia: https://github.com/allyxzs/ara2599
