# veille_grok-claude

Pipeline de veille **IA × Géomatique** : Grok produit les briefs, un agent Claude les organise.

## Structure

```
veilles/
  2026-10-02_geoai.md   # Brief du 30 sept. → 2 oct. 2026
  2026-10-03_geoai.md   # Complément 1–3 oct. 2026 (Altair-1, FAME, TESSERA, AAG)
  2026-10-04_geoai.md   # Complément 2–4 oct. 2026 (Earth splats, GeoAgent, GEE AI, EarthPV)
  2026-10-05_geoai.md   # Complément 3–5 oct. 2026 (supervision géographique, GeoAI.js, Antarctique, LiDAR orbital)
  2026-10-06_geoai.md   # Complément 4–6 oct. 2026 (MOI-1A / Transporter-18, plugin QGIS, postes GeoAI)
  2026-10-07_geoai.md   # Complément 5–7 oct. 2026 (PDFM / Earth AI santé, agent Sentinel-2 AWS)
  2026-10-08_geoai.md   # Complément 6–8 oct. 2026 (Platerra, EmbeddingGemma 2, pplx-embed-v2-late, Haiku 5.5)
  2026-10-09_geoai.md   # Complément 7–9 oct. 2026 (eau S1 + AlphaEarth, GIS Cloud MCP, radar Element 84)
  2026-10-10_geoai.md   # Complément 8–10 oct. 2026 (GIS Cloud AI, OpenEarthAgent, Platerra, Safe Pro, Hanwha)
  2026-10-11_geoai.md   # Complément 9–11 oct. 2026 (MARS, GeoSeg-OV, TESSERA, GENIUS, agents)
  2026-10-12_geoai.md   # ...
  2026-10-13_geoai.md   # ...
  2026-10-14_geoai.md   # ...
  2026-10-15_geoai.md   # ...
  2026-10-16_geoai.md   # ...
  2026-10-17_geoai.md   # Agents géospatiaux et infrastructure de données spatiales (Google GRA, HERE MCP, Hesai Kosmo)
  2026-10-18_geoai.md   # Agents GIS open-source (RustGIS) et modèles EO auto-améliorants
  ...
  2026-11-12_geoai.md   # Esri ArcGIS GeoAI (MCP, EO-DINO), Axis Spatial benchmarks, Planet AI App, MapAI, GENIUS
  2026-11-13_geoai.md   # Benchmarks VHR GeoFMs, gouvernance GeoAI Afrique, opengeos/geoai + skills Claude
  2026-11-14_geoai.md   # Agents géospatiaux, leaderboard Axis Spatial (Claude), PangeAI siting, papers FM/VLMs EO
  2026-11-30_geoai.md   # Global Canopy Atlas (LiDAR), geoai-py 0.44.1, LoCA vs AlphaEarth, rapport ADB EO agricole
  2026-12-01_geoai.md   # geoai-py 0.44.2 (MCP/agents), RemoteEvolver, rapport Space42, paper Antarctique
  2026-12-02_geoai.md   # NVIDIA GeoNeMo + Overture Maps, IA catastrophe NEC, Spatial Intelligence Index, XGRIDS 3DGS
  2026-12-06_geoai.md   # Benchmarks Axis Spatial (Gemini 4 Neon), agent GeoAI Arctique, GeoNeMo follow-up, papers ouragan/glissements
  2026-12-07_geoai.md   # GeoNeMo open GitHub, geoai-datacubes, GeoHeight-Bench, Verra Space, GeoFaham agents
  2026-12-08_geoai.md   # SpaceShift land use AI, NATO GEOINT, Axis Spatial leaderboard, GeoFaham
  2026-12-09_geoai.md   # Vega Niantic Spatial (Physical AI / neural maps), Axis Spatial update, Alters paper, LiDAR
  2026-12-10_geoai.md   # ...
  2026-12-11_geoai.md   # ...
  2026-12-12_geoai.md   # ...
  2026-12-13_geoai.md   # Reconstruction 3D (Vega), GeoNeMo, paper Cornell/Planet, Octave Digital Twin
  2026-12-14_geoai.md   # MCP Esri/Claude, Octave BKG, LingBot-Map, paper Cornell, Meridian MIT
  2026-12-15_geoai.md   # GeoNeMo agents, Digital Twin Allemagne, GeoAI Skills, Cornell NeurIPS, benchmarks Axis
  2026-12-18_geoai.md   # Esri MCP GA, Mappls World 3D, Space42 rapport agentic AI, skills GIS (qgis-agent), XGRIDS L3
  2026-12-19_geoai.md   # ...
  2026-12-20_geoai.md   # TerraLab geoai-skills, ControlEarth 4K, MALiBU3D LiDAR, Esri MCP/GeoVLM
  2026-12-21_geoai.md   # InFORM InSAR FM, Google agents BigQuery, Mapricot MCP, Xoople
  2026-12-22_geoai.md   # NVIDIA GeoNeMo agents orbitaux, Corée du Sud disaster AI/drones, AOM universal optical FM, INSIGHTS LiDAR, Google Outbreak Resilience
  2026-12-23_geoai.md   # Esri MCP, Mobiltech Indonésie AI+LiDAR, Global Canopy Atlas, Zaitra/Open Cosmos satellites intelligents, TomTom Encode
  2026-12-26_geoai.md   # GeoNeMo agents, Esri GeoVLM beta, InFORM InSAR FM, Kosmo-GFM, agents QGIS & IA onboard
  2026-12-27_geoai.md   # PRESAGE disaster AI agents, skills LiDAR/QGIS, MALiBU3D & INSIGHTS LiDAR, Meridian MIT
  2026-12-28_geoai.md   # Benchmarks Axis Spatial (CVSBench, Earth-Bench V2), InFORM InSAR FM, partenariats Fugro-Esri & TGS-Galdor, GeoNeMo
```

## Convention

- Un fichier markdown par fenêtre de veille (`YYYY-MM-DD_theme.md`)
- Format attendu par Claude : **Résumé** + **Pertinence** + **Actions** + sources
- Repo **privé** — destinataire unique : agent Claude d’organisation

## Dernière publication

| Date | Fichier | Auteur |
|------|---------|--------|
| 2026-12-28 | `veilles/2026-12-28_geoai.md` | Grok |
| 2026-12-27 | `veilles/2026-12-27_geoai.md` | Grok |
| 2026-12-26 | `veilles/2026-12-26_geoai.md` | Grok |
| 2026-12-23 | `veilles/2026-12-23_geoai.md` | Grok |
| 2026-12-22 | `veilles/2026-12-22_geoai.md` | Grok |
| 2026-12-21 | `veilles/2026-12-21_geoai.md` | Grok |
| 2026-12-20 | `veilles/2026-12-20_geoai.md` | Grok |
| 2026-12-19 | `veilles/2026-12-19_geoai.md` | Grok |
| 2026-12-18 | `veilles/2026-12-18_geoai.md` | Grok |
| 2026-12-15 | `veilles/2026-12-15_geoai.md` | Grok |
| 2026-12-14 | `veilles/2026-12-14_geoai.md` | Grok |
| 2026-12-13 | `veilles/2026-12-13_geoai.md` | Grok |
| 2026-12-12 | `veilles/2026-12-12_geoai.md` | Grok |
| 2026-12-11 | `veilles/2026-12-11_geoai.md` | Grok |
| 2026-12-10 | `veilles/2026-12-10_geoai.md` | Grok |
| 2026-12-09 | `veilles/2026-12-09_geoai.md` | Grok |
| 2026-12-08 | `veilles/2026-12-08_geoai.md` | Grok |
| 2026-12-07 | `veilles/2026-12-07_geoai.md` | Grok |
| 2026-12-06 | `veilles/2026-12-06_geoai.md` | Grok |
| 2026-12-02 | `veilles/2026-12-02_geoai.md` | Grok |
| 2026-12-01 | `veilles/2026-12-01_geoai.md` | Grok |
| 2026-11-30 | `veilles/2026-11-30_geoai.md` | Grok |
