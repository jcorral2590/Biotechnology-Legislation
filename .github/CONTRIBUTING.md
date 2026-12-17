# Guía de contribución / Contributing Guide — Biotechnology-Legislation

[Español](#español) | [English](#english)

---

## Español

Gracias por tu interés en contribuir a esta base de datos comparativa. Para preservar el rigor académico y la trazabilidad de cada documento, **todas las modificaciones deben realizarse desde una cuenta registrada en GitHub** y quedan sujetas a revisión y aprobación del propietario del repositorio (`jcorral2590`) antes de publicarse en la rama principal (`main`).

### 1. Alcance y reglas por carpeta

* **`Legislations/` (abierta a propuestas):** Cualquier usuario registrado puede proponer la incorporación de nuevas legislaciones o la actualización/reforma de documentos existentes (preferiblemente en PDF).
* **`Notes_Biotech_Cases/` (abierta a propuestas):** Cualquier usuario registrado puede proponer la adición, actualización o corrección de fichas correspondientes a los lotes de casos por país.
* **Archivos en la raíz (solo lectura):** Los documentos metodológicos de referencia (archivos PDF de *prompts* y la tabla comparativa en Word) no aceptan edición externa directa. Si deseas señalar una observación sobre ellos, utiliza la pestaña **Issues**.

### 2. Requisito obligatorio de fuentes primarias

Solo se aceptarán propuestas respaldadas por **fuentes primarias verificables**, como:

* Repositorios legislativos oficiales, gacetas o diarios oficiales del Estado.
* Sitios web gubernamentales, ministeriales o parlamentarios.
* Literatura académica revisada por pares.

No se admiten fuentes secundarias o informales (como Wikipedia, blogs, notas de prensa o resúmenes comerciales) como sustento para agregar o modificar documentos.

### 3. Cómo proponer una adición o modificación

1. **Inicia sesión en GitHub** (no se admiten contribuciones anónimas).
2. **Crea una copia propia (*Fork*):** en la esquina superior derecha del repositorio, haz clic en **Fork → Create fork**. *(Si ya fuiste añadido como colaborador en el repositorio, omite este paso.)*
3. Dentro de **tu copia** (o del repositorio original si eres colaborador), navega hasta la carpeta correspondiente (`Legislations/<País>` o `Notes_Biotech_Cases`).
4. Haz clic en **Add file → Upload files** y sube el documento.
   * Si se trata de la **actualización o corrección** de un archivo ya existente, conserva exactamente el mismo nombre para mantener el historial vinculado.
   * Usa **nombres de archivo cortos y claros** (por ejemplo: `EAU_Cabinet_Resolution_15_2023.pdf`) para evitar errores de descarga en Windows.
5. Guarda el cambio con **Commit changes** (esto lo registra en tu copia sin alterar todavía el repositorio principal).
6. **Envía la propuesta (*Pull Request*):** en la parte superior de tu copia, haz clic en **Contribute → Open pull request** *(o ve a la pestaña **Pull requests** de este repositorio → **New pull request → compare across forks**)*.
7. **Completa todos los campos de la plantilla obligatoria** indicando qué se modificó, por qué y el enlace directo a la fuente primaria oficial, y pulsa **Create pull request**. Tu usuario, la fecha y los archivos afectados quedarán registrados de forma permanente en el historial del repositorio.

### 4. Criterios de revisión y aprobación

Ninguna propuesta modifica directamente los archivos públicos hasta ser revisada por `jcorral2590`. Se verificará que:

* El aporte provenga de una fuente primaria oficial y verificable.
* La descripción explique con claridad qué se agregó o cambió.
* El envío no elimine ni altere archivos ajenos a la propuesta.

Una vez aprobada e integrada en `main`, la contribución aparecerá con su autoría en el historial del archivo (**History**) y en el registro de **Pull requests**.

### 5. Sugerencias sin subir archivos

Si solo deseas reportar un enlace roto, una reforma reciente o un error en una ficha sin cargar un documento, abre una solicitud en la pestaña **Issues** indicando la carpeta, el país y el enlace oficial de referencia.

---

## English

Thank you for your interest in contributing to this comparative database. To preserve academic rigor and full traceability for every document, **all edits must be submitted from a registered GitHub account** and are subject to review and approval by the repository owner (`jcorral2590`) before being merged into the main branch (`main`).

### 1. Scope and folder rules

* **`Legislations/` (open to proposals):** Any registered user may propose adding new legislation or updating/amending existing documents (preferably in PDF format).
* **`Notes_Biotech_Cases/` (open to proposals):** Any registered user may propose adding, updating, or correcting case batch notes by country.
* **Root-level files (read-only):** Methodological reference documents (prompt PDFs and the comparative Word table) do not accept direct external edits. To flag an issue or comment on these files, please use the **Issues** tab.

### 2. Primary-source requirement

Only proposals supported by **verifiable primary sources** will be accepted, including:

* Official legislative repositories, statutory databases, and government gazettes.
* Official governmental, ministerial, or parliamentary websites.
* Peer-reviewed academic literature.

Secondary or informal sources (such as Wikipedia, blogs, news articles, or commercial summaries) are not accepted as justification to add or modify records.

### 3. How to propose an addition or update

1. **Sign in to GitHub** (anonymous contributions are not permitted).
2. **Create your own copy (*Fork*):** in the upper-right corner of the repository, click **Fork → Create fork**. *(If you have already been added as a collaborator, skip this step.)*
3. Inside **your fork** (or the main repository if you are a collaborator), navigate to the relevant folder (`Legislations/<Country>` or `Notes_Biotech_Cases`).
4. Click **Add file → Upload files** and upload your document.
   * When **updating or correcting** an existing file, keep the exact same filename so its version history remains linked.
   * Use **short, clear filenames** (e.g., `UAE_Cabinet_Resolution_15_2023.pdf`) to prevent download and extraction errors on Windows.
5. Save with **Commit changes** (this saves only to your fork without altering the main repository yet).
6. **Submit a proposal (*Pull Request*):** at the top of your fork, click **Contribute → Open pull request** *(or go to the **Pull requests** tab of this repository → **New pull request → compare across forks**)*.
7. **Complete every field in the required template**, specifying what changed, why, and the direct link to the official primary source, then click **Create pull request**. Your username, timestamp, and affected files will be permanently recorded in the repository history.

### 4. Review and approval criteria

No proposal alters the published files until reviewed by `jcorral2590`. Each submission will be checked to confirm that:

* It is backed by an official, verifiable primary source.
* The description clearly documents what was added or changed.
* It does not delete or alter unrelated repository files.

Once approved and merged into `main`, the contribution remains attributed in both the file history (**History**) and the **Pull requests** log.

### 5. Suggestions without uploading files

If you only want to report a broken link, a recent legal reform, or an error in a case note without uploading a file, open a ticket in the **Issues** tab specifying the folder, country, and official reference URL.
