TODO: repository template info

## Overall file structure
* `.github/` – the directory with CI configuration needed to package and publish your dataset. You don't need to change anything there.
* `data/` – the directory that contains the source data for your dataset. **Exactly one** source file must be provided (either triples, graphs, or quads).
  * `graphs.tar.gz` – stored in Git LFS, the source archive in the [graph stream format (see below)](#graph-stream-format).
  * `quads.tar.gz` – stored in Git LFS, the source archive in the [quad stream format (see below)](#quad-stream-format).
  * `triples.tar.gz` – stored in Git LFS, the source archive in the [graph stream format (see below)](#triple-stream-format).
* `ci-params.yaml` – ???
* `LICENSE` – specifies the license for the dataset.
* `metadata.ttl` – describes the dataset in a machine-readable manner. See the [metadata wiki page](metadata) for more details.
* `README.md` – briefly summarizes your dataset. See the [section on README structure below](#readme-structure).

## Source files
* Source files must be uploaded to [Git LFS](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github).
* There must be exactly one source file per dataset (either triples, graphs, or quads).
* The source file must be a `.tar.gz` archive, with a specific directory structure, as outlined below.

### Graph stream format

* ``

TODO: example graph dataset -> link

### Quad stream format

TODO: example quad dataset -> link

### Triple stream format

TODO: example triple dataset -> link

## README structure
TODO