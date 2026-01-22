```mermaid
flowchart LR
    P["Problem (Gap)"] 
    PS1["Problem Spot 1"]
    B["Problem (Gap)"]
    C[Ideal Situation]
    A --> B
    B --> C

    B --> D[Causes]
    B --> E[Constraints]
    B --> F[Opportunities]

    D --> G[Root Cause Analysis]
    E --> H[Things You Can't Control]
    F --> I[Things You Can Control]

```

```mermaid
flowchart LR
    PR["Problem (Gap)"]
    PS1["Problem Spot 1"]
    PS2["Problem Spot 2"]
    PS3["Problem Spot 3"]

    PR --> PS1
    PR --> PS2
    PR --> PS3

    

    A[Current Situation] --> B["Problem (Gap)"]
    B --> C[Ideal Situation]

    B --> D[Causes]
    B --> E[Constraints]
    B --> F[Opportunities]

    D --> G[Root Cause Analysis]
    E --> H[Things You Can't Control]
    F --> I[Things You Can Control]

    %% Reusable high-contrast styles
    classDef problemOn fill:#aa3131,color:#FFFFFF
    classDef problemOff fill:#340404,color:#FFFFFF

    classDef current fill:#0D47A1,color:#FFFFFF,stroke:#0D47A1,stroke-width:2px
    classDef ideal fill:#1B5E20,color:#FFFFFF,stroke:#1B5E20,stroke-width:2px
    classDef analysis fill:#F57F17,color:#000000,stroke:#F57F17
    classDef constraint fill:#263238,color:#FFFFFF,stroke:#263238
    classDef action fill:#01579B,color:#FFFFFF,stroke:#01579B

    %% Apply styles
    class A current
    class C ideal
    class PR,PS1 problemOn
    class PS2,PS3 problemOff
    class D,G analysis
    class E,H constraint
    class F,I action


```

```mermaid
mindmap
  root((Mindmap))
    Origins
      Long history
      ::icon(fa fa-book)
      Popularisation
        British popular psychology author Tony Buzan
    Research
      On effectiveness<br/>and features
      On Automatic creation
        Uses
            Creative techniques
            Strategic planning
            Argument mapping
    Tools
      Pen and paper
      Mermaid
```