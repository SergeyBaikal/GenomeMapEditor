# GenomeMapEditor
A graphical genome map editor for visualization and annotation of viral genomes. It allows you to load CDS positions from Prodigal (gbk) and pyrodigal-rv (gbk), as well as annotations from an NCBI Feature Table, or create a map manually with a specified genome length. You can edit CDS coordinates and labels, customize the map appearance, export the result as PNG/SVG, and export annotations as a Feature Table for NCBI genome submission.
<img width="3652" height="867" alt="Logo" src="https://github.com/user-attachments/assets/067ed4ea-c678-457f-9d89-c9b002cdc205" />

## Interface
The main window is split into two areas: the **left panel** with controls and the **right panel** with the genome map.
- **Create Manual Genome** — create a genome manually with a specified length and name (no input file required).
- **Load GBK (Prodigal)** — load a Prodigal GenBank file (`.gbk`) with CDS positions.
- **Load GBK (pyrodigal-rv)** — load a pyrodigal-rv GenBank file (`.gbk`) with `LOCUS`/`FEATURES`/`ORIGIN` and CDS positions.
- **Load NCBI Feature Table** — load an NCBI Feature Table (`.txt`) with CDS positions and `product` annotations.
- **Save Project** — save the current project to a `.gmp` file (JSON).
- **Load Project** — load a previously saved project from a `.gmp` file.
- **Export All to NCBI Format** — export all genomes to an NCBI Feature Table (`.txt`), ready for NCBI submission.
- **Save Map as PNG** — export the current map as a raster PNG image.
- **Save Map as SVG** — export the current map as a vector SVG with real text (not curves).


<img width="512" height="481" alt="start_1" src="https://github.com/user-attachments/assets/baac0c2f-c2fc-4017-9b3d-7568af86fa09" />

## Features panel 
- **Feature table** — columns: `Product`, `Start`, `End`, `Strand`. Values can be edited directly in the cells; the map updates automatically.
- **Add Feature** — adds a new CDS with default coordinates (`100–500`, `+` strand); edit it in the table afterwards.
- **Remove Selected** — removes the currently selected row from the table.
- **Edit Selected Feature** — opens a dialog for the selected CDS to change its color and vertical position (`above` / `center` / `below`). Confirm with **OK** — the map updates immediately.

<img width="1625" height="855" alt="Edit_Selected_Feature_2" src="https://github.com/user-attachments/assets/5833fb88-738e-4fae-8288-3dae79a6ddf5" />
<img width="719" height="291" alt="Edit_2_1png" src="https://github.com/user-attachments/assets/0c5aeff5-83ce-4060-bff9-69198570758c" />


## Examples
<img width="1038" height="178" alt="OQ722313 1_BaLT_1_picorna-like_virus_isolate_RVP4_map" src="https://github.com/user-attachments/assets/613b67a1-7e3c-40ae-b0be-944b8a9aa1a4" />
<img width="1034" height="169" alt="Test_set_map" src="https://github.com/user-attachments/assets/324a3215-2c76-46cc-a58c-2ae54799d659" />
<img width="1031" height="233" alt="Lake Baikal virophage 2 isolate BVP1_map" src="https://github.com/user-attachments/assets/26a4f871-1ebf-42ac-b95a-125dca6e3f77" />

## Getting GBK files
#### Prodigal

```bash
prodigal -i sequences.fasta -f gbk -o Test.gbk -p meta
```

#### pyrodigal-rv

```bash
pyrodigal-rv -i sequences.fasta -f gbk -o output.gbk
```


> **Note:** The viral genomes used in these examples were obtained in my own studies published in the articles below. I use them here to demonstrate the program's features.  
> Potapov, S.A.; Belykh, O.I. Virophages Found in Viromes from Lake Baikal. *Biomolecules* **2023**, *13*, 1773. https://doi.org/10.3390/biom13121773  
> Potapov, S.; Gorshkova, A.; Krasnopeev, A.; Podlesnaya, G.; Tikhonova, I.; Suslova, M.; Kwon, D.; Patrushev, M.; Drucker, V.; Belykh, O. RNA-Seq Virus Fraction in Lake Baikal and Treated Wastewaters. *Int. J. Mol. Sci.* **2023**, *24*, 12049. https://doi.org/10.3390/ijms241512049

> **Author's note:** This simple program has an intuitive interface, and I hope it will be useful to someone.

