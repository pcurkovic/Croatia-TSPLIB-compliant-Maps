# 🇭🇷 Croatia-TSPLIB-compliant-Maps

This repository provides **Traveling Salesman Problem (TSP)** benchmark instances constructed from **real geographical coordinates of Croatian cities**.  
Each dataset is formatted to comply with the **TSPLIB standard** and is available in both **EUC_2D (projected Cartesian)** and **GEO (latitude/longitude)** coordinate systems.

These datasets enable reproducible research on **evolutionary algorithms**, **route optimization**, and **crossover-operator benchmarking** using authentic Croatian city distributions instead of synthetic random maps.

---

## 📂 Included Instances

| File name | Type | Cities | Coordinate system | Description |
|------------|------|--------|-------------------|--------------|
| `Croatia50_EUC2D.tsp` | TSP | 50 | EUC_2D | 50 real Croatian cities, coordinates projected to 2D Euclidean space. |
| `Croatia50_GEO.tsp` | TSP | 50 | GEO | Same 50-city dataset in geographical coordinates (lat/lon). |
| `Croatia100_EUC2D.tsp` | TSP | 100 | EUC_2D | 100 real Croatian cities including all major urban centers. |
| `Croatia100_GEO.tsp` | TSP | 100 | GEO | Geographical version of the 100-city dataset (WGS84 coordinates). |

Each file follows the canonical **TSPLIB** format:
NAME: Croatia100_EUC2D
TYPE: TSP
COMMENT: 100-city Croatia (EUC_2D)
DIMENSION: 100
EDGE_WEIGHT_TYPE: EUC_2D
NODE_COORD_SECTION
1  1256.867242 5094.183927
2  1293.264889 4838.273429
…
EOF

---

## 🗺️ Geographic Coverage

The datasets include representative cities across all major Croatian regions:

- **Slavonia:** Osijek, Vukovar, Vinkovci, Požega  
- **Central Croatia:** Zagreb, Varaždin, Karlovac, Sisak  
- **Istria & Kvarner:** Pula, Rijeka, Krk  
- **Dalmatia:** Zadar, Split, Šibenik, Dubrovnik  

Coordinates were collected from public geographic databases and converted into TSPLIB-compliant structure for use in optimization research.

---

## 🧮 Example (MATLAB)

```matlab
% Load a TSPLIB instance (EUC_2D)
[XY, D] = read_tsplib_tsp('Croatia100_EUC2D.tsp');

% Plot cities
figure;
plot(XY(:,1), XY(:,2), 'ko', 'MarkerFaceColor','r');
title('Croatia 100-city TSP (EUC_2D)');
xlabel('X'); ylabel('Y');

% Example: compute random tour length
tour = randperm(size(XY,1));
L = sum(D(sub2ind(size(D), tour, tour([2:end 1]))));
fprintf('Tour length = %.2f\n', L);

Type
Description
EUC_2D
Euclidean distances computed in a planar 2D projection.
GEO
Geographical (latitude, longitude) coordinates with great-circle distances per TSPLIB convention.


If you use these datasets in research or teaching, please cite:

Ćurković, P. (2025). Croatia-TSPLIB-compliant-Maps: Real Croatian city datasets for TSP benchmarking.
GitHub repository: https://github.com/pcurkovic/Croatia-TSPLIB-compliant-Maps