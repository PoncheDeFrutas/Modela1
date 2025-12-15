# Configuración completa del entorno R en Ubuntu + VS Code (con renv y RMarkdown)

Este documento describe **la instalación, configuración y buenas prácticas** para preparar un entorno profesional de R en Ubuntu, totalmente integrado con VS Code, con soporte para `renv`, gráficos interactivos y render de documentos `.Rmd`.

Incluye el ajuste correcto del YAML, el setup recomendado dentro de cada `.Rmd` y el flujo completo para proyectos reproducibles.

---

## 1. Instalación de R desde CRAN en Ubuntu

Para garantizar versiones actualizadas y estables, se instaló R desde el repositorio oficial de CRAN.

```bash
sudo apt update -qq
sudo apt install --no-install-recommends software-properties-common dirmngr

# Añadir clave de firma
wget -qO- https://cloud.r-project.org/bin/linux/ubuntu/marutter_pubkey.asc \
  | sudo tee -a /etc/apt/trusted.gpg.d/cran_ubuntu_key.asc

# Añadir el repositorio para noble/jammy
sudo add-apt-repository "deb https://cloud.r-project.org/bin/linux/ubuntu $(lsb_release -cs)-cran40/"

# Instalar R
sudo apt install --no-install-recommends r-base
```

---

## 2. Dependencias del sistema necesarias para compilar paquetes de R

Estas bibliotecas aseguran que paquetes como `xml2`, `httpgd`, `curl`, `plotly`, `stringi`, entre otros, puedan compilarse sin errores.

```bash
sudo apt install \
  libicu-dev \
  libxml2-dev \
  pandoc \
  libcairo2-dev \
  libfontconfig1-dev \
  libfreetype6-dev \
  libcurl4-openssl-dev \
  libssl-dev \
  pkg-config \
  build-essential
```

---

## 3. Extensiones de VS Code recomendadas

### Extensiones principales:

* **R (REditorSupport)** — ejecución de código, plots, terminal integrada.
* **R LSP Client** — autocompletado avanzado mediante `languageserver`.
* **R Debugger** — depuración paso a paso.
* **Quarto** (opcional pero recomendado) — soporte moderno para `.qmd` y `.Rmd`.

### Configuración sugerida en `settings.json`:

```json
{
  "r.bracketedPaste": true,
  "r.alwaysUseActiveTerminal": true,
  "r.plot.useHttpgd": true
}
```

---

## 4. Gestión de entornos con renv

`renv` permite aislar las librerías por proyecto, garantizando reproducibilidad.

### 4.1 Instalación global

```r
install.packages("renv")
```

### 4.2 Inicializar un proyecto

Desde la carpeta del proyecto:

```r
renv::init()      # crea renv/, renv.lock
env::activate()   # activa el entorno del proyecto
```

### 4.3 Comandos esenciales

```r
renv::install("paquete")     # instala dentro del proyecto
renv::snapshot()             # guarda estado actual
renv::restore()              # reconstruye el entorno desde renv.lock
```

---

## 5. Paquetes instalados para integrar VS Code + R

### 5.1 Lenguaje y autocompletado

```r
renv::install("languageserver")
renv::install("jsonlite")
renv::install("rlang")
```

### 5.2 Visualización

```r
renv::install("ggplot2")
renv::install("dplyr")
renv::install("plotly")
```

### 5.3 Servidor gráfico httpgd (opcional)

```r
renv::install(
  "httpgd",
  repos = c(
    "https://community.r-multiverse.org",
    "https://cloud.r-project.org"
  )
)
```

### 5.4 Soporte para R Markdown

```r
renv::install("rmarkdown")
renv::install("yaml")
renv::install("knitr")
```

---

## 6. Uso de R Markdown en un proyecto con renv

Para evitar errores en VS Code al renderizar `.Rmd`, cada documento debe iniciar con **un YAML válido sin espacios antes del `---`**.

### Ejemplo correcto:

```yaml
---
title: "Título del Documento"
output: html_document
---
```

### Chunk de setup recomendado

````r
```{r setup, include=FALSE}
library(renv)
renv::load()   # asegura que VS Code use el entorno del proyecto
````

````

Esto evita problemas comunes:

- "Previewing documents requires the {rmarkdown} package"
- VS Code usando la librería global en lugar de la de `renv`
- Paquetes faltantes dentro del proyecto

---

## 7. Flujo recomendado de trabajo en un proyecto

1. Crear la carpeta del proyecto.
2. Ejecutar `renv::init()`.
3. Instalar paquetes necesarios:
   ```r
   renv::install(c(
     "languageserver", "jsonlite", "rlang",
     "ggplot2", "dplyr", "rmarkdown", "yaml", "plotly"
   ))
````

4. Guardar el estado con `renv::snapshot()`.
5. Crear un archivo `.Rmd` con el YAML correcto y el setup.
6. Renderizar desde VS Code o mediante:

   ```r
   rmarkdown::render("archivo.Rmd")
   ```
7. Visualizar la salida HTML/PDF.

    Para PDF, asegurarse de tener LaTeX instalado y usar:

    ```r
    rmarkdown::render("archivo.Rmd", output_format = "pdf_document")
    ```
---

## 8. Recordatorios importantes

* Los paquetes **solo deben instalarse con renv dentro del proyecto**.

* `renv::load()` en el setup del `.Rmd` garantiza que VS Code use el entorno correcto.

* Si VS Code muestra errores de paquetes faltantes, ejecutar:

  ```r
  renv::restore()
  ```

* Para verificar qué librerías está usando VS Code:

  ```r
  .libPaths()
  ```

---

Con esta configuración tienes un entorno de trabajo estable, reproducible y completamente integrado con VS Code, ideal para análisis de datos, visualización y generación de documentos técnicos con R Markdown.
