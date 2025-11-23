
# Element-Koordinatensystem (ECS) – Grundlagen  
*(LaTeX-Version, ausführlich und vollständig)*

Das **Element-Koordinatensystem (ECS)** bildet die Grundlage für jede weiterführende FEM-Auswertung.  
Es definiert für jedes Schalen- oder Plattenelement ein **lokales, rechtshändiges Koordinatensystem**, das eine eindeutige Interpretation der Elementeigenschaften erlaubt – unabhängig von der globalen Orientierung, Elementverzerrungen oder beliebigen Modellierdetails.

Die Achsen des ECS werden mit  
\(\mathbf{x}_e\), \(\mathbf{y}_e\) und \(\mathbf{z}_e\)  
bezeichnet.

---

# 1. Grundlagen und Zielsetzung

In Schalenmodellen ergeben sich Spannungen und Verzerrungen stets im **lokalen Elementkoordinatensystem**.  
Dieses System dient als Referenzrahmen für:

- die Spannungsinterpretation in Ober- und Unterfaser,  
- die Transformation in das Schweißnahtkoordinatensystem (SCS),  
- Interpolationen und Extrapolationen an Kanten oder Nahtlagen,  
- die eindeutige Orientierung der lokalen Schubrichtungen,  
- die Visualisierung von Elementachsen und Lastpfaden.

Da sich quadratische (CQUAD4) und dreieckige (CTRIA3) Elemente in ihrer Geometrie und numerischen Integration unterscheiden, wird das ECS für beide Elementtypen unterschiedlich definiert.

---

# 2. CQUAD4 – Definition des Element-Koordinatensystems

Das CQUAD4-Element besteht aus vier Knoten  
\( G_1,\, G_2,\, G_3,\, G_4 \),  
typischerweise nummeriert im Uhrzeigersinn oder gegenuhrzeigersinn nach Nastran-Konvention.

Ziel der Definition ist ein **robustes, geometrisch stabiles ECS**, das auch bei verzerrten oder schiefwinkligen Vierecken eindeutig bleibt.

---

## 2.1 Ursprung des CQUAD4-ECS

Der Ursprung \(P\) liegt im **Schnittpunkt der Diagonalen**, also im geometrischen Schwerpunkt des Elements:

$$
P = \frac{G_1 + G_3}{2} = \frac{G_2 + G_4}{2}
$$

Dieser Punkt ist stabil gegenüber Verzerrungen und bildet die beste Referenz für Spannungsinterpretation und Visualisierung.

---

## 2.2 z-Achse – Elementnormale

Die Normalenrichtung ergibt sich durch das Kreuzprodukt zweier Diagonalkanten:

$$
\mathbf{z}_e =
\frac{
 (G_2 - G_1) \times (G_4 - G_1)
}{
 \left\lVert (G_2 - G_1) \times (G_4 - G_1) \right\rVert
}
$$

Damit ergibt sich eine eindeutige Orientierung der Elementfläche im Raum.  
Die Richtung folgt der Elementorientierung aus der Knotennummerierung.

---

## 2.3 x-Achse – Winkelhalbierende

Eine besonders robuste Definition ergibt sich über die Winkelhalbierende der beiden Vektoren  
\(G_2 - P\) und \(G_3 - P\):

$$
\mathbf{v}_1 = G_2 - P,\qquad
\mathbf{v}_2 = G_3 - P
$$

Die x-Achse entsteht durch Normierung der Summe der normierten Richtungen:

$$
\mathbf{x}_e =
\frac{
 \frac{\mathbf{v}_1}{\lVert \mathbf{v}_1 \rVert}
 +
 \frac{\mathbf{v}_2}{\lVert \mathbf{v}_2 \rVert}
}{
 \left\lVert
 \frac{\mathbf{v}_1}{\lVert \mathbf{v}_1 \rVert}
 +
 \frac{\mathbf{v}_2}{\lVert \mathbf{v}_2 \rVert}
 \right\rVert
}
$$

Diese Definition garantiert:

- eine stabile Achsorientierung bei verzerrten Vierecken,  
- keine Abhängigkeit von globalen Koordinaten,  
- eine klare, reproduzierbare Hauptrichtung.

---

## 2.4 y-Achse – orthogonalisiert aus x und z

Die dritte Achse ergibt sich automatisch aus dem Kreuzprodukt:

$$
\mathbf{y}_e = \mathbf{z}_e \times \mathbf{x}_e
$$

Damit entsteht ein **orthogonales, rechtshändiges Koordinatensystem**.

---

# 3. CTRIA3 – Definition des Element-Koordinatensystems

Das CTRIA3-Element besteht aus  
\( G_1, G_2, G_3 \),  
geordnet nach Nastran-Standard gegen den Uhrzeigersinn.

Da Dreiecke eindeutig definiert sind, fällt die ECS-Definition einfacher aus als beim Viereck.

---

## 3.1 Ursprung

Beim CTRIA3 ist der Ursprung **immer der erste Knoten**:

$$
P = G_1
$$

Dies entspricht exakt der Nastran-internen Definition.

---

## 3.2 x-Achse

Die x-Achse zeigt von \(G_1\) nach \(G_2\):

$$
\mathbf{x}_e = 
\frac{G_2 - G_1}{\lVert G_2 - G_1 \rVert}
$$

---

## 3.3 z-Achse – Elementnormale

Die Normale entsteht aus dem Kreuzprodukt des Dreiecks:

$$
\mathbf{z}_e =
\frac{
 (G_2 - G_1) \times (G_3 - G_1)
}{
 \left\lVert (G_2 - G_1) \times (G_3 - G_1) \right\rVert
}
$$

---

## 3.4 y-Achse

Auch hier ergibt sich die dritte Achse aus dem rechtshändigen Kreuzprodukt:

$$
\mathbf{y}_e = \mathbf{z}_e \times \mathbf{x}_e
$$

---

# 4. Bedeutung des ECS für die FEM-Pipeline

Ein korrekt definiertes ECS ist entscheidend für:

- Transformation der Spannungen in beliebige lokale Systeme (z. B. SCS),  
- Extraktion von Ober-/Unterfaser-Spannungen aus F06-Dateien,  
- Koordinatenkonsistenz bei Schnittkanten und Schweißnähten,  
- Interpolation an Elementkanten (Row 1 / Row 2),  
- stabile Visualisierung von Elementachsen in 3D-Plots,  
- Ableitung des Schubflusses, Normalspannungen und Querkräfte.

Fehler in der ECS-Berechnung führen sofort zu:

- falschen Transformationsmatrizen,  
- inkorrekter Nahtorientierung,  
- falschen Vergleichsspannungen,  
- unklaren Darstellungen im 3D-Modell.

Darum ist dieses Kapitel der Grundpfeiler der gesamten Pipeline.

---

# 5. Übersichtstabelle – CQUAD4 und CTRIA3 im Vergleich

| Elementtyp | Ursprung | x-Achse | y-Achse | z-Achse |
|------------|----------|---------|---------|---------|
| **CQUAD4** | Mittelpunkt der Diagonalen | Winkelhalbierende aus P→G₂ und P→G₃ | \( \mathbf{y}_e = \mathbf{z}_e \times \mathbf{x}_e \) | \( (G_2 − G_1) \times (G_4 − G_1) \) |
| **CTRIA3** | \(G_1\) | Richtung \(G_2 - G_1\) | \( \mathbf{y}_e = \mathbf{z}_e \times \mathbf{x}_e \) | \( (G_2 − G_1) \times (G_3 − G_1) \) |

---

# Ende des Kapitels  
Dieses Dokument bildet das vollständige, theoretische Kapitel zur ECS-Definition für deine FEM-Pipeline.  
Weitere Kapitel (SCS-Definition, Spannungstransformation, Interpolation, Nachweisvorbereitung) können im gleichen Stil erstellt werden.
