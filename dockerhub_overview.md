<p align="center">
  <img src="https://raw.githubusercontent.com/krychu84/StarterQC-media/main/img/logo_card.png" width="460" alt="StarterQC – quality control of mesophilic starter cultures">
</p>

# StarterQC – quality control of mesophilic dairy starter cultures

<p align="center">
  <a href="https://krychu84.github.io/StarterQC-media/demo/"><img src="https://img.shields.io/badge/%E2%96%B6%20TRY%20ME-open%20an%20example%20report-34c759?style=for-the-badge" alt="Try me – open an example report in your browser"></a>
</p>
<p align="center">A real StarterQC 3.6.0 report of the simulated 5-species demo culture – opens in your browser, nothing to install.</p>

> *"The presence of a gene does not guarantee success – but its absence can guarantee failure."*

**StarterQC** turns an Oxford Nanopore sequencing run of dairy starter cultures (one native barcode per culture) into a
**single interactive HTML report** – and a print-ready PDF – that tells you, culture by culture:

- **Which species and strains are in the culture**, and whether they are still the same as in your reference batch
- **Whether the culture can do its job**: acidification, proteolysis, citrate/aroma, bacteriocins, exopolysaccharides – down to every gene, with read support
- **How well it is protected against phages**: defence systems, CRISPR-Cas spacers, prophages and free dairy phages
- **Whether it is safe**: pathogens and spoilers in the reads, acquired antimicrobial resistance, virulence genes, biogenic-amine pathways
- **Whether the sequencing was good enough** to trust all of the above

This image contains **all software** – nothing has to be installed except Docker, and a run works fully offline.

<p align="center">
  <a href="https://krychu84.github.io/StarterQC-media/demo/"><img src="https://raw.githubusercontent.com/krychu84/StarterQC-media/main/img/report_overview.jpg" width="900" alt="StarterQC report – summary page"></a>
</p>

## What is in the report

| | |
|---|---|
| <img src="https://raw.githubusercontent.com/krychu84/StarterQC-media/main/img/panel_summary.jpg" width="430"><br>**Summary** – verdict tiles, culture radar and traffic lights for every culture | <img src="https://raw.githubusercontent.com/krychu84/StarterQC-media/main/img/panel_species.jpg" width="430"><br>**Species** – composition from every read (Metabuli) |
| <img src="https://raw.githubusercontent.com/krychu84/StarterQC-media/main/img/panel_genomes.jpg" width="430"><br>**Genomes** – metagenome-assembled genomes (Myloasm + mmlong2), quality and taxonomy | <img src="https://raw.githubusercontent.com/krychu84/StarterQC-media/main/img/panel_genome_map.jpg" width="430"><br>**Genome map** – interactive circular map of every genome |
| <img src="https://raw.githubusercontent.com/krychu84/StarterQC-media/main/img/panel_features.jpg" width="430"><br>**Features** – technological functions → sub-classes → genes, with explanations | <img src="https://raw.githubusercontent.com/krychu84/StarterQC-media/main/img/panel_strains.jpg" width="430"><br>**Strains** – closest strain in your collection and a strain-mixture indicator |
| <img src="https://raw.githubusercontent.com/krychu84/StarterQC-media/main/img/panel_plasmids.jpg" width="430"><br>**Plasmids** – maps, mobility and the genes they carry | <img src="https://raw.githubusercontent.com/krychu84/StarterQC-media/main/img/panel_phages.jpg" width="430"><br>**Phages** – prophages, free phages and dairy phage groups |
| <img src="https://raw.githubusercontent.com/krychu84/StarterQC-media/main/img/panel_defence.jpg" width="430"><br>**Defence** – phage-defence systems per culture (PADLOC) | <img src="https://raw.githubusercontent.com/krychu84/StarterQC-media/main/img/panel_safety.jpg" width="430"><br>**Safety** – contaminants, AMR, virulence, biogenic amines |
| <img src="https://raw.githubusercontent.com/krychu84/StarterQC-media/main/img/panel_batch.jpg" width="430"><br>**Batch comparison** – what changed against a reference culture | <img src="https://raw.githubusercontent.com/krychu84/StarterQC-media/main/img/panel_runqc.jpg" width="430"><br>**Run QC** – read length, quality and depth per culture |
| <img src="https://raw.githubusercontent.com/krychu84/StarterQC-media/main/img/panel_methods.jpg" width="430"><br>**Materials & methods** – manuscript-ready text with every tool and database version | <img src="https://raw.githubusercontent.com/krychu84/StarterQC-media/main/img/pdf_report.jpg" width="430"><br>**Full report (PDF)** – every panel and culture, ready to print or archive |

## How it works

| Step | What happens | Tools |
|---|---|---|
| 1. Reads | length/quality filtering, run QC | chopper |
| 2. Species | every read classified | Metabuli |
| 3. Selected features | reads mapped to a curated dairy gene panel | minimap2 |
| 4. Genomes | metagenome assembly, binning, quality, taxonomy | Myloasm (metaFlye fallback), mmlong2, SemiBin2, CheckM2, GTDB-Tk |
| 5. Annotation | genes beyond the reference panel, with read counts | Bakta, minimap2 |
| 6. Plasmids & phages | detection, mobility, dairy phage groups | geNomad, MOB-suite, CheckV |
| 7. Defence | phage-defence and CRISPR-Cas systems | PADLOC, CRISPRCasFinder |
| 8. Safety | AMR, virulence, contaminant screen | AMRFinderPlus, VFDB, minimap2 |
| 9. Strains | closest strain, mixtures, batch comparison | skani, bcftools, Mash |
| 10. Report | interactive HTML + PDF + methods text | StarterQC |

<p align="center">
  <img src="https://raw.githubusercontent.com/krychu84/StarterQC-media/main/img/terminal.png" width="700" alt="StarterQC in the terminal">
</p>

## Quick start

```bash
docker volume create starterqc-db
docker pull krych84/starterqc:latest

# StarterQC reference databases (distributed on request – see below)
docker run --rm -v starterqc-db:/db krych84/starterqc-db:latest
# public databases (~14 GB; add --with-gtdb for GTDB taxonomy, 110 GB)
docker run --rm -v starterqc-db:/db krych84/starterqc setup

# analyse a run folder that contains barcode01, barcode02, ...
docker run --rm -it -v starterqc-db:/db -v /path/to/run:/data -e STARTERQC_RUN_NAME=MyRun krych84/starterqc run
```

Results: `/path/to/run/MyRun_StarterQC/` – open the `.html` report in any web browser.

**Full step-by-step guide for non-experts (Windows, Mac, Linux):**
`docker run --rm krych84/starterqc guide`

| Command | |
|---|---|
| `run [options]` | analyse the run mounted at `/data` (`--barcodes`, `--reference`, `--nisin-added`, `--skip-mags`, `--assembler`, `-t`, `--max-ram`, …) |
| `genomes [options]` | genome mode: finished assemblies (one FASTA per strain) mounted at `/data` |
| `setup [--with-gtdb]` | download the public databases into the `/db` volume |
| `check` | show which modules are ready |
| `report-only` | rebuild the report of an earlier analysis |
| `helper` / `helper windows` | print a helper script with shorter commands |
| `guide` | print the user guide |

## Try it first: demo data

A ready-made **5-species in-silico starter culture** (600 Mb of public Nanopore reads, BioProject PRJNA1301590):
*Lactococcus lactis* 35 %, *L. cremoris* 35 %, *Leuconostoc mesenteroides* 10 %, *Leuc. falkenbergense* 10 %, *Pseudolactococcus laudensis* 10 %.

```bash
docker run --rm -v "$PWD":/data krych84/starterqc-demo          # copies ./StarterQC_demo5
docker run --rm -it -v starterqc-db:/db -v "$PWD/StarterQC_demo5":/data -e STARTERQC_RUN_NAME=Demo5 krych84/starterqc run
```

Expected result ([see the finished report](https://krychu84.github.io/StarterQC-media/demo/)): all five species recovered as complete single-contig genomes in about 40 minutes (16 threads).

## Requirements

- x86-64 computer with Docker (Docker Desktop on Windows/macOS, Docker Engine on Linux)
- 32 GB RAM minimum, 64 GB recommended; 60 GB disk + ~20 GB per run
- Apple-silicon Macs run the image in emulation (slow)
- Input: PCR-free native-barcoding Nanopore data (SQK-NBD114.24/96, R10.4.1) from high-molecular-weight DNA, ≥ 1.5 Gb per culture

## Reference databases

The StarterQC reference databases (StarterScan cheeseDB, dairy phage, contaminant and strain collections) are
distributed separately on request. Contact: Lukasz Krych, Department of Food Science, University of Copenhagen.

## Tags

`latest` – newest release · `X.Y.Z` – a specific StarterQC version (recommended for validated / accredited workflows)

**What's new in 3.6.0:** Myloasm assembler (more complete, single-contig genomes and faster assembly than metaFlye; automatic
metaFlye fallback; `--assembler metaflye` to choose), read counts for genes found by Bakta annotation, demo data image.

## Guidance and citation

StarterQC is a guiding tool: a detected gene shows genetic potential, not expression; a gene absent at sufficient depth
indicates that the feature is most likely lacking. Scope: **mesophilic** dairy starter cultures.

Krych Ł. *StarterQC: quality control of mesophilic dairy starter cultures from Oxford Nanopore metagenomes.*
University of Copenhagen; 2026.

## Funding

StarterQC was developed within the **Cassandra** project, financed by the **Danish Dairy Research Foundation** and
**Arla Foods amba**, at the **Department of Food Science, University of Copenhagen**.

<p align="center">
  <img src="https://raw.githubusercontent.com/krychu84/StarterQC-media/main/logos/funders.png" width="640" alt="Danish Dairy Research Foundation · Arla Foods amba · University of Copenhagen">
</p>
