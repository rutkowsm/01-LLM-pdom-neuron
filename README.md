# Schemat neuronu – ocena oferty pracy

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 12, "rankSpacing": 24, "curve": "linear", "padding": 5}, "themeVariables": {"fontSize": "13px"}}}%%
flowchart TB
    subgraph W["Wynagrodzenie brutto"]
        direction LR
        X1["X₁: &lt; 8 000 zł<br/>w = −5"]
        X2["X₂: &lt; 12 000 zł<br/>w = −2"]
        X3["X₃: ≥ 18 000 zł<br/>w = +1"]
        X4["X₄: &gt; 25 000 zł<br/>w = +3"]
        X5["X₅: &gt; 50 000 zł<br/>w = +5"]
    end
    subgraph D["Czas dojazdu w jedną stronę"]
        direction LR
        X6["X₆: &gt; 90 min<br/>w = −5"]
        X7["X₇: &gt; 60 min<br/>w = −2"]
        X8["X₈: ≤ 30 min<br/>w = +1"]
        X9["X₉: ≤ 15 min<br/>w = +2"]
        X10["X₁₀: Praca zdalna<br/>w = +3"]
    end
    subgraph F["Satysfakcja z pracy (Fun)"]
        direction LR
        X11["X₁₁: &lt; 2/10<br/>w = −5"]
        X12["X₁₂: &lt; 4/10<br/>w = −2"]
        X13["X₁₃: ≥ 6/10<br/>w = +1"]
        X14["X₁₄: ≥ 8/10<br/>w = +3"]
        X15["X₁₅: = 10/10<br/>w = +5"]
    end
    N(("Ciało neuronu<br/>S = Σ xᵢwᵢ<br/>i = 1…15<br/>xᵢ ∈ {0, 1}"))
    A{"Próg aktywacji<br/>S ≥ 5?"}
    Y1["y = 1<br/>Przyjmij ofertę"]
    Y0["y = 0<br/>Odrzuć ofertę"]
    X1 --> N
    X2 --> N
    X3 --> N
    X4 --> N
    X5 --> N
    X6 --> N
    X7 --> N
    X8 --> N
    X9 --> N
    X10 --> N
    X11 --> N
    X12 --> N
    X13 --> N
    X14 --> N
    X15 --> N
    N --> A
    A -->|Tak| Y1
    A -->|Nie| Y0
    classDef inhibitory fill:#fee2e2,stroke:#dc2626,color:#7f1d1d;
    classDef excitatory fill:#dcfce7,stroke:#16a34a,color:#14532d;
    classDef neuron fill:#e0ecfa,stroke:#17365d,color:#17365d,stroke-width:2px;
    class X1,X2,X6,X7,X11,X12,Y0 inhibitory;
    class X3,X4,X5,X8,X9,X10,X13,X14,X15,Y1 excitatory;
    class N,A neuron;
    style W fill:#f0fdf4,stroke:#16a34a,color:#14532d
    style D fill:#eff6ff,stroke:#2563eb,color:#1e3a8a
    style F fill:#faf5ff,stroke:#9333ea,color:#581c87
    linkStyle 0,1,5,6,10,11,17 stroke:#dc2626,stroke-width:2px;
    linkStyle 2,3,4,7,8,9,12,13,14,16 stroke:#16a34a,stroke-width:2px;
```

## Legenda i zasada działania

- Każde wejście `xᵢ` przyjmuje wartość 1, gdy warunek jest spełniony, lub 0 w przeciwnym przypadku;
- Zielone połączenia oznaczają synapsy pobudzające (wagi dodatnie);
- Czerwone połączenia oznaczają synapsy hamujące (wagi ujemne);
- Sygnały są kumulatywne: kilka dendrytów z tej samej grupy może być aktywnych jednocześnie;
- Dla pracy całkowicie zdalnej czas dojazdu wynosi 0 minut;
- Ciało neuronu sumuje wszystkie ważone sygnały, a funkcja progowa generuje wyjście binarne.

**Funkcja aktywacji:**

$$
S = \sum_{i=1}^{15} x_i w_i
$$

$$
y = \begin{cases}
1 & S \geq 5 \\
0 & S < 5
\end{cases}
$$

**Uwaga:** zachowano wagi z pierwotnego diagramu. Waga −5 nie gwarantuje bezwzględnego odrzucenia oferty przy wynagrodzeniu poniżej 8 000 zł, ponieważ inne dodatnie sygnały mogą ją skompensować.
