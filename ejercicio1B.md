# Ejercicio 1B — Blog Jekyll en Amazon S3

Publicación del mismo blog del ejercicio 1A como sitio web estático en un bucket de Amazon S3, sin CDN, sin HTTPS y sin compilación en la nube: el sitio se compila en local y se sube ya generado.

## 1. Compilar el sitio para S3

En S3 el sitio se sirve desde la raíz del bucket, así que hay que compilar con `baseurl` vacío y con `url` apuntando al punto de enlace del bucket. Sin tocar el `_config.yml` de GitHub Pages, se compila con una configuración adicional:

```bash
cat > _config_s3.yml <<'YAML'
baseurl: ""
url: "http://iaw-actividad21-1b-ruiz-alejo.s3-website-us-east-1.amazonaws.com"
YAML
bundle exec jekyll build --config _config.yml,_config_s3.yml
```

El resultado queda en `_site/`, con `index.html` y `404.html` en la raíz.

## 2. Crear el bucket

1. En la consola de AWS, servicio **S3**, crear bucket con nombre `iaw-actividad21-1b-ruiz-alejo` (patrón `iaw-actividad21-1B-apellido-nombre`, en minúsculas porque los nombres de bucket no admiten mayúsculas) en la región del laboratorio.
2. **Desactivar** el bloqueo de acceso público (Block Public Access) para este bucket, confirmando el aviso.
3. En **Propiedades → Alojamiento de sitios web estáticos**, activar el alojamiento con documento índice `index.html` y documento de error `404.html`. Ahí aparece el **punto de enlace** del sitio web.

## 3. Política pública de lectura

En **Permisos → Política de bucket**, permitir la lectura pública de los objetos:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::iaw-actividad21-1b-ruiz-alejo/*"
    }
  ]
}
```

## 4. Subir el sitio

Subir por la consola el **contenido** de `_site/` (no la carpeta) a la raíz del bucket. Opcionalmente, sincronizar con AWS CLI:

```bash
aws s3 sync _site/ s3://iaw-actividad21-1b-ruiz-alejo --delete
```

## 5. Comprobación

Abrir el punto de enlace del sitio web del bucket y comprobar que cargan la portada, los 3 artículos, «sobre mí» y contacto, y que una ruta inexistente muestra el `404.html`.

- URL del sitio web del bucket S3: http://iaw-actividad21-1b-ruiz-alejo.s3-website-us-east-1.amazonaws.com
