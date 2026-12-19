# LO CONTRARIO

Generador de links que parecen de un diario, una imagen o un paper, pero que dicen literalmente «LO CONTRARIO».

## Descripción

Sitio paródico de una sola página. Desde la home se generan links con forma de nota periodística, de imagen o de paper académico; al abrir cualquiera de ellos la página muestra únicamente «LO CONTRARIO», en mayúsculas y centrado. Sin JavaScript la página también dice solo «LO CONTRARIO».

## Funcionalidades

- Tres tipos de link: nota (`#2026/sociedad/titular_0_id.html`), imagen (`#nombre-id.png`) y paper (`#abs/YYMM.NNNNN`, con número aleatorio).
- Con los campos vacíos se generan datos aleatorios con números.
- Diez mensajes aleatorios por tipo, siempre con «lo contrario», listos para compartir.
- Botones para copiar el link y el mensaje, con confirmación verde arriba.
- Sin fuentes externas ni dependencias.

## Requisitos previos

- Navegador con JavaScript para usar el generador. Sin JavaScript el sitio solo muestra «LO CONTRARIO».

## Instalación

```bash
git clone git@github.com:4lb0/news.git
cd news
```

No hay dependencias, build ni variables de entorno: el sitio es un único archivo `index.html`.

## Uso

```bash
python3 -m http.server 8000
```

Abrir `http://localhost:8000` en el navegador. En la home se elige el tipo de link, se genera y se copia. Los links tienen este aspecto:

```text
https://news.dev.ar/#2026/sociedad/nota-1069145_0_17a16ba6tq.html
https://news.dev.ar/#gato-en-la-ventana-132489af9.png
https://news.dev.ar/#abs/2612.93199
```

Al abrir cualquiera de ellos, la salida esperada es `LO CONTRARIO`.

## Licencia

Contenido bajo [Creative Commons](https://creativecommons.org/), declarado en el footer de `index.html`.

<!-- TODO: completar variante concreta de Creative Commons (CC BY 4.0, CC0, etc.) -->
