# Resumen de configuración: R + Ubuntu + VS Code

Este documento resume **todo lo que se instaló y configuró** para tener un entorno de R funcionando en Ubuntu, integrado con VS Code y con soporte para R Markdown / plotly.

---

## 1. Instalación de R desde CRAN en Ubuntu

Comandos usados para instalar R desde el repositorio oficial de CRAN (para Ubuntu `noble` o `jammy`):

```bash
# Actualizar índices
sudo apt update -qq

# Paquetes auxiliares
sudo apt install --no-install-recommends software-properties-common dirmngr

# Añadir la clave de firma de CRAN (Michael Rutter)
# Para verificar: gpg --show-keys /etc/apt/trusted.gpg.d/cran_ubuntu_key.asc
# Fingerprint: E298A3A825C0D65DFD57CBB651716619E084DAB9
wget -qO- https://cloud.r-project.org/bin/linux/ubuntu/marutter_pubkey.asc \
  | sudo tee -a /etc/apt/trusted.gpg.d/cran_ubuntu_key.asc

# Añadir el repo de CRAN (lsb_release ajusta a noble / jammy / etc.)
sudo add-apt-repository "deb https://cloud.r-project.org/bin/linux/ubuntu $(lsb_release -cs)-cran40/"

# Instalar R base
sudo apt install --no-install-recommends r-base
```

---

## 2. Paquetes del sistema (Ubuntu) necesarios para compilar librerías de R

Para que ciertos paquetes de R (xml2, stringi, httpgd, plotly, curl, etc.) puedan compilarse correctamente, se instalaron estos paquetes de sistema:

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

> Estos cubren la mayoría de dependencias nativas típicas de paquetes R modernos (gráficos, texto, redes, etc.).

---

## 3. Extensiones de VS Code usadas

En VS Code se instalaron (o se recomendaron) las siguientes extensiones relacionadas con R:

* **R** (Ikuyadeu / REditorSupport)

  * Integración con R, ejecución de código, Session Watcher, panel de plots.
* **R LSP Client** (a veces incluida en la propia extensión de R)

  * Autocompletado avanzado, navegación, info de funciones.
* **R Debugger**

  * Permite breakpoints, step-into, step-over, inspección de variables.
* **Quarto** (opcional pero recomendable)

  * Soporte moderno para `.Rmd` / `.qmd`, render de documentos, notebooks, etc.

Configuración recomendada en `settings.json` (VS Code):

```json
{
  "r.bracketedPaste": true,
  "r.alwaysUseActiveTerminal": true,
  "r.plot.useHttpgd": true
}
```

---

## 4. Gestión de entornos con `renv` (equivalente a venv en Python)

### 4.1. Instalación global de `renv`

En una sesión de R cualquiera:

```r
install.packages("renv")
```

### 4.2. Inicializar un proyecto con `renv`

Dentro de la carpeta del proyecto (por ejemplo `~/proyects/modela`):

```bash
cd ~/proyects/modela
R
```

En R:

```r
renv::init()      # crea renv/, renv.lock y configura la librería de proyecto
renv::activate()  # activa el entorno del proyecto
```

### 4.3. Comandos clave de `renv`

* Instalar paquetes dentro del proyecto:

  ```r
  renv::install("nombre_paquete")
  ```

* Guardar el estado actual en `renv.lock`:

  ```r
  renv::snapshot()
  ```

* Restaurar la librería del proyecto a partir del lockfile (por ejemplo, en otra máquina):

  ```r
  renv::restore()
  ```

---

## 5. Paquetes de R instalados para integrar bien con VS Code

### 5.1. Núcleo del sistema de entornos

* `renv` – gestión de entornos por proyecto.

### 5.2. Integración con VS Code

* `languageserver`
  Autocompletado, navegación, diagnósticos (usado por R LSP Client).

  ```r
  renv::install("languageserver")
  ```

* `jsonlite` y `rlang`
  Requeridos por **VSCode R Session Watcher**.

  ```r
  renv::install("jsonlite")
  renv::install("rlang")
  ```

* (Opcional) `lintr`
  Para linting / análisis estático de código R.

  ```r
  renv::install("lintr")
  ```

### 5.3. Gráficos y visualización

* `ggplot2`
  Gráficos estáticos elegantes.

  ```r
  renv::install("ggplot2")
  ```

* `dplyr`
  Manipulación de datos (pipes, verbos tipo `filter`, `select`, etc.).

  ```r
  renv::install("dplyr")
  ```

* (Opcional) `plotly`
  Gráficos interactivos (usa `htmlwidgets`).

  ```r
  renv::install("plotly")
  ```

* (Opcional / avanzado) `httpgd`
  Servidor gráfico para mostrar plots (incluyendo algunos htmlwidgets) en el panel de VS Code.

  ```r
  renv::install(
    "httpgd",
    repos = c(
      "https://community.r-multiverse.org",
      "https://cloud.r-project.org"
    )
  )
  ```

  > Para `httpgd` fueron necesarios paquetes del sistema como `libcairo2-dev`, `libfontconfig1-dev`, `libfreetype6-dev`.

### 5.4. R Markdown / Quarto

* `rmarkdown`
  Motor para `.Rmd`, usado por `rmarkdown::render()` y por el knit/preview desde VS Code.

  ```r
  renv::install("rmarkdown")
  ```

* `yaml`
  Necesario para leer la cabecera YAML de los `.Rmd`.

  ```r
  renv::install("yaml")
  ```

* `knitr`
  Se instala como dependencia de `rmarkdown` y se usa para los chunks de código.

  ```r
  # normalmente no hace falta instalarlo aparte
  renv::install("knitr")
  ```

---

## 6. Ejemplo de flujo de trabajo en un proyecto

1. **Crear carpeta de proyecto**

   ```bash
   mkdir -p ~/proyects/modela
   cd ~/proyects/modela
   ```

2. **Inicializar `renv`**

   ```r
   renv::init()
   ```

3. **Instalar paquetes necesarios para el proyecto**

   ```r
   renv::install(c(
     "languageserver",
     "jsonlite",
     "rlang",
     "ggplot2",
     "dplyr",
     "rmarkdown",
     "yaml",
     "plotly"   # opcional
   ))
   ```

4. **Guardar el estado en `renv.lock`**

   ```r
   renv::snapshot()
   ```

5. **Crear un archivo `helloworld.Rmd` o `prueba.Rmd`** con chunks de prueba (texto + código + gráficos).

6. **Renderizar el `.Rmd`**

   * Desde R:

     ```r
     rmarkdown::render("helloworld.Rmd")
     ```

   * O desde VS Code con el comando *Knit/Render*.

7. **Abrir el HTML generado** (`helloworld.html`) en el navegador o en el preview de VS Code para ver:

   * Salida de texto
   * Gráficos de `ggplot2`
   * Gráficos interactivos de `plotly`
   * Tablas generadas con `dplyr`

---

## 7. Recordatorio general

* Todo lo que se instale con `renv::install()` queda **aislado por proyecto**.
* `renv::restore()` reconstruye el entorno usando `renv.lock`.
* VS Code, al hacer knit/preview, utiliza el entorno del proyecto (por eso era clave tener `rmarkdown`, `yaml`, etc. dentro del `renv`).

Con todo esto ya tienes un **stack completo**:

* Ubuntu + R (última versión desde CRAN)
* Librerías de sistema para compilar paquetes de R sin problemas
* VS Code con extensiones de R + LSP + Debugger + (opcional) Quarto
* Entornos reproducibles con `renv`
* Soporte para R Markdown, ggplot2, plotly y análisis de datos reproducibles.
