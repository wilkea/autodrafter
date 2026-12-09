# AutoDrafter — prezentare 7 minute

Conversie din `F:\tg desk\AutoDrafter_Prezentare_7min.pdf` (8 slide-uri).
Graficele sunt redate ca tabele cu aceleași valori.

---

## Slide 1 — AutoDrafter: algoritmi de căutare pentru draftul Dota 2

SCM (selecție după câștigul marginal, tehnica Greedy), alfa-beta și MCTS pe
aceeași funcție de evaluare

Universitatea Tehnică a Moldovei · proiect de an · 2026

Student: Turea Victor, Talmaznu Sergiu, Bejenari Roman. gr. TI-251FR, TI-252FR ·
Coordonator: Perevoznic Vlad, asis.univ.

---

## Slide 2 — Problema, întrebarea de cercetare și obiectivele

**Întrebarea de cercetare:** cum se compară SCM, alfa-beta și MCTS în calitatea
deciziei și costul de calcul, când rezolvă draftul cu aceeași funcție de
evaluare?

| Formalizare | Evaluator | Algoritmi + aplicație | Măsurare |
|---|---|---|---|
| draftul ca joc secvențial cu sumă nulă; dimensiunea spațiului | model din meciuri OpenDota, validat pe meciuri nevăzute | SCM, alfa-beta, MCTS pe aceeași interfață; UI web | abaterea de la optimul exact și costul, separat de evaluator |

**Intrare:** starea draftului (ban-uri, pick-uri, tura) → **Ieșire:** eroul
recomandat + alternative, probabilitate, cost

---

## Slide 3 — Comparație teoretică (așteptări, înainte de măsurare)

| | SCM (Greedy) | Alfa-beta (K, d) | MCTS (m iterații) | Solver exact |
|---|---|---|---|---|
| Anticipare | niciuna | sistematică, până la d | prin eșantionare, până la final | completă |
| Cost pe decizie | O(n) | O(K^(d/2))…O(K^d) | O(m · 24) | O(4^n') — doar instanța redusă |
| Optim? | nu | doar în limitele K, d | asimptotic (m → ∞) | da |
| Anytime? | — | da (adâncire iterativă) | da | nu |
| Determinist? | da | da (adâncime fixă) | nu (sămânță) | da |
| Evaluează | componențe parțiale | componențe parțiale la d | componențe finale | componențe finale |

Toți trei implementează `Searcher.search(state)` și consumă același
`DraftModel` → comparația e controlată.

---

## Slide 4 — Calitatea evaluatorului pe 32.244 de meciuri nevăzute

**Log-loss** (mai mic = mai bine):

| model | constant 0,5 | avantaj Radiant |
|---|---|---|
| 0,6728 | 0,6931 | 0,6909 |

**AUC pe componente:**

| β | counter | sinergie | complet |
|---|---|---|---|
| 0,593 | 0,558 | 0,523 | 0,607 |

**0,607** AUC, IC 95% [0,602; 0,613] · pantă de calibrare 1,02 [0,96; 1,07] ·
acuratețe 58% vs 50–53% bazele

*Cum se citește:* semnal limitat, dar real și bine calibrat. 58% acuratețe NU
înseamnă +58% șanse de victorie. Validare pe o singură zi (2,3 h de test).
Versiunea veche, cu surse amestecate, avea AUC 0,483 – sub o monedă; defectul a
fost găsit de benchmark și corectat.

Sursa: `benchmark/results/20260920-212246.md` (hold-out cronologic; baza
„avantaj Radiant” = 0,533, rata reală din test).

---

## Slide 5 — E1: cât de des aleg algoritmii mutarea optimă

Mutări optime (%) · model real · 300 de stări:

| configurație | mutări optime |
|---|---|
| SCM (Greedy) | 67,0 |
| αβ K=5, d=2 | 70,7 |
| αβ K=5, d=4 | 81,7 |
| αβ K=5, d=complet | 93,0 |
| αβ K=12, d=complet | 98,0 |
| αβ K=12, complet, TT corectată | 100,0 |
| MCTS 200 it. | 59,9 |
| MCTS 800 it. | 67,7 |
| MCTS 3200 it. | 69,7 |

- **67,0%** SCM (tehnica Greedy)
- **98,0%** alfa-beta complet (aplicația)
- **100,0%** alfa-beta complet, TT corectată
- **69,7%** MCTS 3200 iterații (c = 1,4)

Mutare aleatoare: regret mediu 2,65 pp · SCM 0,44 pp · αβ complet 0,010 pp

IC 95% (bootstrap pe pool-uri) în raport, tabelul 7.3; placeholder: aceleași
tendințe (anexa B). Fișier: `e1-20261023-213342.json`.

---

## Slide 6 — Un defect găsit de experiment: tabela de transpoziții

```python
for hero in self._candidates(state, k):
    v = self._ab(state.apply(hero),
                 depth - 1, alpha, beta)
    ...
    if beta <= alpha:
        break  # retezare: best = LIMITĂ
self.tt[key] = (depth, best)
# memorată ca valoare EXACTĂ
```

`autodrafter/search/alphabeta.py`, `_ab` (simplificat)

| αβ K=12, adâncime completă | înainte → după |
|---|---|
| model real | 98,0% → 100,0% |
| placeholder | 94,7% → 100,0% |

Erorile apar doar la primele ban-uri (cel mai adânc arbore, multe
transpoziții). Pierdere medie mică (0,01 pp), dar algoritmul nu calculează
valoarea minimax promisă. Niciunul din cele 106 teste nu compara alfa-beta cu
un minimax de referință. Corecție: indicator EXACT / LOWER / UPPER (anexa A).

---

## Slide 7 — Concluzii

| | |
|---|---|
| **Evaluator** | bate ambele baze pe 32.244 de meciuri nevăzute (AUC 0,607, calibrat) — semnal real, dar modest, validat pe o zi. |
| **Căutare** | alfa-beta complet: 98,0% mutări optime (100,0% cu TT corectată); SCM 67,0%, slab la ban-uri; MCTS 69,4% cu c = 1,4, 80,6% cu c = 0,05. |
| **Răspuns** | pe instanța măsurabilă, alfa-beta are cel mai bun raport calitate-cost; anticiparea contează la ban-uri. |
| **Contribuție** | cadru controlat căutare/evaluare + protocol față de optimul exact, care a găsit un defect nedetectat de teste. |

**Continuare:** corectarea TT + test minimax · reglarea c în MCTS · validare pe
mai multe zile/patch-uri · roluri 1–5 · comparație cu drafturi profesioniste
reale

---

## Slide 8 — Mulțumesc pentru atenție

Detalii, formule și rezultate complete: raportul și prezentarea completă
