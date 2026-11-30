# TapFilterIndex.com — Open-Data Public-Record Ledger (`CC-BY-4.0`)

Primary US EPA **UCMR 5 PFAS & Lithium** and **EPA SDWIS v2** municipal tap-water contaminant detections joined by `PWSID <-> ZIP` with verified **NSF/ANSI 53, 58, 401, P473 & WQA** water filter certifications and **5-Year True Replacement Cartridge TCO**.

- **Canonical Web Ledger:** https://tapfilterindex.com
- **Official CERN Zenodo DOI (`CC-BY-4.0`):** [10.5281/zenodo.24673446](https://doi.org/10.5281/zenodo.24673446)
- **Interactive NSF Cert # & 5-Yr TCO Verifier:** https://tapfilterindex.com/tco-calculator
- **Methodology:** https://tapfilterindex.com/methodology
- **Streamable HTTP MCP Server:** https://tapfilterindex.com/api/mcp (`com.tapfilterindex/mcp`)
- **LLM Retrieval Indexes:** https://tapfilterindex.com/llms.txt · https://tapfilterindex.com/llms-full.txt

## Dataset Files (`data/`)
1. `data/wave1_zip_water_ledgers.csv` — 85 curated high-signal US ZIP water ledgers joined with EPA PWSID, population served, source water type, PFAS (`ppt`), Arsenic (`ppb`), Lead (`ppb`), TDS (`ppm`), and mandatory NSF/ANSI standards.
2. `data/wave1_nsf_certified_filters.csv` — Verified NSF/ANSI & WQA water filtration systems with rated capacity, cartridge SKU, hardware MSRP, annual cartridge cost, and 5-year TCO (zero internal affiliate URLs or commission rates).
3. `data/datapackage.json` — Frictionless Data standard metadata.

## Primary Sources
- US EPA UCMR 5 Occurrence Data: https://www.epa.gov/system/files/other-files/2023-08/ucmr5-occurrence-data.zip
- US EPA Envirofacts SDWIS v2 API: https://data.epa.gov/efservice/
- Official NSF.org DWTU Certification Registry: https://info.nsf.org/Certified/DWTU/Listings.asp
- WQA Gold Seal Product Directory: https://find.wqa.org/find-products

## License
Licensed under **Creative Commons Attribution 4.0 International (`CC-BY-4.0`)**.
