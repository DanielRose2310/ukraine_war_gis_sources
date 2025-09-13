# Comparing GIS Sources in the Ukraine War: DeepStateMAP vs. LostArmour

This repository contains the research materials and code for a presentation delivered at the **Annual Conference of the Israel Cartography and GIS Society**.  
The project compares two GIS platforms that map the Ukraine war — **DeepStateMAP (DS)** and **LostArmour (LA)** — highlighting their methodologies, information sources, and biases.

---

## 📖 Research Context
- **LostArmour** shows a **clear and significant pro-Russian bias**.  
- While the **baseline difference between DS and LA is stable**, the **gap between them grows over the course of 2025**.  
- In **regions of prolonged, intense fighting**, differences remain relatively small.  
- In **areas of more recent and sporadic clashes**, discrepancies are much larger.  

This structured analysis demonstrates how geopolitical biases are expressed spatially and temporally through online conflict-mapping platforms.

---

## 📂 Repository Contents
- `project.ipynb` – Jupyter Notebook with the full analysis:
  - Parsing and cleaning GIS inputs  
  - Aligning and comparing DS vs. LA territorial boundaries  
  - Generating visualizations and bias metrics  
- `ds_geojson.7z` – Collection of **DeepStateMAP** territorial snapshots (SITREPs) in GeoJSON format.  
- `la_geojson.7z` – Collection of **LostArmour** territorial snapshots (SITREPs) in GeoJSON format.  

---

## 🎯 Key Findings
- LostArmour is consistently **pro-Russian**.  
- The **gap between DS and LA increases through 2025**.  
- **Frontlines with long-term, heavy fighting** show stable alignment between sources.  
- **Newly active or sporadic battle zones** show the widest divergence.  
- **Source reliance is shifting**:  
  - LA increasingly depends on **OSINT sources**, especially **Telegram groups**.  
  - DS increasingly emphasizes **official Ukrainian government sources**.  

---

## 📜 Citation
If you use this work, please cite:

> Rosenberg, Daniel (2025). *Comparing GIS Sources in the Ukraine War: DeepStateMAP vs. LostArmour*. Annual Conference of the Israel Cartography and GIS Society.

---

## 🔗 Links
- DeepStateMAP: [https://deepstatemap.live](https://deepstatemap.live)  
- LostArmour: [https://lostarmour.info](https://lostarmour.info)  

---

## 📝 License
This project is released under the MIT License. See [LICENSE](LICENSE) for details.
