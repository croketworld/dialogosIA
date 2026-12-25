<h1 align="center">dialogosIA</h1>

<p align="center"><b><a href="#es">Español</a> · <a href="#en">English</a></b></p>

---

<a id="es"></a>

## Español

dialogosIA es una copia de [Dia](https://github.com/nari-labs/dia), el modelo de Nari Labs que convierte un guion en un diálogo hablado. Puede dar voz a dos personajes y añadir risas, suspiros y otros sonidos.

> **Copia sin cambios.** De momento, CroketWorld no ha modificado el programa. Para la versión más reciente, visita el [proyecto original](https://github.com/nari-labs/dia).

[Requisitos e instalación](#es-requisitos) · [Uso](#es-uso) · [Límites y uso responsable](#es-limites) · [Créditos y licencia](#es-licencia)

<a id="es-requisitos"></a>

### Requisitos e instalación

Según sus autores, necesitas una tarjeta gráfica compatible con CUDA y unos 4,4 GB de memoria gráfica, u 8 GB con la máxima precisión. La primera vez se descarga el modelo desde Hugging Face.

```bash
git clone https://github.com/croketworld/dialogosIA.git
cd dialogosIA
pip install -e .
```

<a id="es-uso"></a>

### Uso

Abrir la página para escribir el guion y escuchar el resultado:

```bash
python app.py
```

Ver las opciones de consola o ejecutar un ejemplo:

```bash
python cli.py --help
python example/simple.py
```

Marca quién habla con `[S1]` y `[S2]`, y escribe los sonidos entre paréntesis:

```text
[S1] Did you hear that? [S2] It was only the wind. (laughs)
```

- Empieza siempre con `[S1]` y alterna las dos voces.
- Usa textos que duren entre 5 y 20 segundos.
- Para mantener la misma voz, fija la semilla o añade un audio de referencia.

La carpeta [`example`](example) contiene más ejemplos.

<a id="es-limites"></a>

### Límites y uso responsable

- CroketWorld todavía no ha probado esta copia.
- No imites la voz de una persona real sin su permiso.
- No lo uses para engañar, crear noticias falsas ni hacer daño.

<a id="es-licencia"></a>

### Créditos y licencia

Dia es obra de [Nari Labs](https://github.com/nari-labs) y sus [colaboradores](https://github.com/nari-labs/dia/graphs/contributors). El modelo está en [Hugging Face](https://huggingface.co/nari-labs/Dia-1.6B-0626).

Licencia Apache 2.0: consulta [LICENSE](LICENSE).

---

<a id="en"></a>

## English

dialogosIA is a copy of [Dia](https://github.com/nari-labs/dia), the Nari Labs model that turns a script into spoken dialogue. It can voice two characters and add laughter, sighs and other sounds.

> **Unchanged copy.** So far, CroketWorld has not modified the program. For the latest version, visit the [original project](https://github.com/nari-labs/dia).

[Requirements and installation](#en-requirements) · [Usage](#en-usage) · [Limitations and responsible use](#en-limits) · [Credits and licence](#en-licence)

<a id="en-requirements"></a>

### Requirements and installation

According to its authors, you need a graphics card that supports CUDA and about 4.4 GB of graphics memory, or 8 GB at full precision. The first time, the model is downloaded from Hugging Face.

```bash
git clone https://github.com/croketworld/dialogosIA.git
cd dialogosIA
pip install -e .
```

<a id="en-usage"></a>

### Usage

Opening the page for writing the script and listening to the result:

```bash
python app.py
```

Viewing the console options or running an example:

```bash
python cli.py --help
python example/simple.py
```

Mark who is speaking with `[S1]` and `[S2]`, and write sounds in brackets:

```text
[S1] Did you hear that? [S2] It was only the wind. (laughs)
```

- Always start with `[S1]` and alternate the two voices.
- Use texts that last between 5 and 20 seconds.
- To keep the same voice, set the seed or add a reference recording.

The [`example`](example) folder has more examples.

<a id="en-limits"></a>

### Limitations and responsible use

- CroketWorld has not tested this copy yet.
- Do not imitate a real person's voice without their permission.
- Do not use it to deceive, create fake news or cause harm.

<a id="en-licence"></a>

### Credits and licence

Dia is the work of [Nari Labs](https://github.com/nari-labs) and its [contributors](https://github.com/nari-labs/dia/graphs/contributors). The model is on [Hugging Face](https://huggingface.co/nari-labs/Dia-1.6B-0626).

Apache 2.0 licence: see [LICENSE](LICENSE).
