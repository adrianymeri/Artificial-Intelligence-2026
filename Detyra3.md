<div align="center">

# Detyra 3 – Inteligjenca Artificiale (AI)

### Teoria e Lojërave – Algoritmi MiniMax me Alpha-Beta Pruning

**Data e dorëzimit:** `24/12/2026`

</div>

---

## Përmbajtja

1. [Përshkrimi i Detyrës](#përshkrimi-i-detyrës)
2. [Kërkesat e Detyrës](#kërkesat-e-detyrës)
   - [Pozicioni Fillestar (Endgame)](#1-pozicioni-fillestar-endgame)
   - [Implementimi i Algoritmeve](#2-implementimi-i-algoritmeve)
   - [Evaluation Function](#3-evaluation-function)
   - [Analiza e Performancës](#4-analiza-e-performancës)
3. [Rezultatet e Kërkuara](#rezultatet-e-kërkuara)
4. [Krahasimi i Performancës](#krahasimi-i-performancës)
5. [Tabela e Krahasimit](#tabela-e-krahasimit)
6. [Përfundimi](#përfundimi)

---

## Përshkrimi i Detyrës

Qëllimi i kësaj detyre është implementimi i algoritmit **MiniMax**, së bashku me optimizimin **Alpha-Beta Pruning**, për lojën e shahut.

Implementimi duhet të mundësojë:

- analizimin e pozicioneve të shahut,
- përcaktimin e lëvizjeve optimale për të dy lojtarët,
- krahasimin e performancës së algoritmeve në thellësi të ndryshme kërkimi.

---

## Kërkesat e Detyrës

### 1. Pozicioni Fillestar (Endgame)

Konfigurimi fillestar i lojës duhet të jetë pozicioni i mëposhtëm, i përfaqësuar në formatin **FEN** (*Forsyth–Edwards Notation*):

```text
8/5pk1/6p1/3q4/3P4/5Q2/5PK1/8 w - - 0 1
```

<details>
<summary><b>Shfaq pozicionin në tabelë</b></summary>

```text
    a   b   c   d   e   f   g   h
  +---+---+---+---+---+---+---+---+
8 |   |   |   |   |   |   |   |   | 8
  +---+---+---+---+---+---+---+---+
7 |   |   |   |   |   | p | k |   | 7
  +---+---+---+---+---+---+---+---+
6 |   |   |   |   |   |   | p |   | 6
  +---+---+---+---+---+---+---+---+
5 |   |   |   | q |   |   |   |   | 5
  +---+---+---+---+---+---+---+---+
4 |   |   |   | P |   |   |   |   | 4
  +---+---+---+---+---+---+---+---+
3 |   |   |   |   |   | Q |   |   | 3
  +---+---+---+---+---+---+---+---+
2 |   |   |   |   |   | P | K |   | 2
  +---+---+---+---+---+---+---+---+
1 |   |   |   |   |   |   |   |   | 1
  +---+---+---+---+---+---+---+---+
    a   b   c   d   e   f   g   h
```

| Ngjyra | Figurat |
|:------:|:--------|
| **E bardha** (shkronja të mëdha) | Mbreti `g2` · Mbretëresha `f3` · Ushtarët `d4`, `f2` |
| **E zeza** (shkronja të vogla) | Mbreti `g7` · Mbretëresha `d5` · Ushtarët `f7`, `g6` |

</details>

Ky pozicion duhet të përdoret për të analizuar **të dy skenarët**:

| Skenari | Përshkrimi |
|:-------:|:-----------|
| **White to Move** | Radha e bardhë për të lëvizur. |
| **Black to Move** | Radha e zezë për të lëvizur. |

---

### 2. Implementimi i Algoritmeve

Duhet të implementohen këto algoritme:

> **MiniMax Algorithm**
> Algoritmi bazë për përcaktimin e lëvizjes optimale duke analizuar lëvizjet e mundshme të lojtarëve.

> **Alpha-Beta Pruning**
> Optimizimi i algoritmit MiniMax, i cili redukton numrin e nyjeve që duhet të eksplorohen gjatë kërkimit.

---

### 3. Evaluation Function

Duhet të realizohet një funksion për vlerësimin e pozicioneve të shahut (**Evaluation Function**).

Ky funksion duhet të analizojë pozicionin aktual dhe t'i caktojë një **vlerë numerike**, duke marrë parasysh elemente si:

| # | Elementi |
|:-:|:---------|
| 1 | Vlera materiale e figurave |
| 2 | Pozicioni i figurave në tabelë |
| 3 | Siguria e mbretit |
| 4 | Avantazhi pozicional i secilit lojtar |

---

### 4. Analiza e Performancës

Të dy algoritmet duhet të testohen në **thellësi të ndryshme kërkimi** (*Search Depth*).

Për secilin test duhet të regjistrohen:

- [ ] Numri i nyjeve të eksploruara (**Nodes Explored**)
- [ ] Koha e ekzekutimit (**Execution Time**)
- [ ] Lëvizja optimale (**Best Move**)
- [ ] Variacioni kryesor (**Principal Variation**)

---

## Rezultatet e Kërkuara

Implementimi duhet të prodhojë rezultatet e mëposhtme **për të dy lojtarët**:

| Rezultati | Përshkrimi |
|:----------|:-----------|
| **Best Move** | Lëvizja optimale për lojtarin përkatës. |
| **Nodes Explored** | Numri i nyjeve të analizuara gjatë kërkimit. |
| **Execution Time** | Koha e nevojshme për ekzekutimin e algoritmit. |
| **Principal Variation (PV)** | Vargu i lëvizjeve që përfaqëson linjën më të mirë të lojës. |
| **Evaluation Score** | Vlera numerike e pozicionit të analizuar. |

---

## Krahasimi i Performancës

Duhet të realizohet një krahasim ndërmjet algoritmit bazë **MiniMax** dhe versionit të optimizuar me **Alpha-Beta Pruning**.

Krahasimi duhet të përfshijë thellësi të ndryshme kërkimi dhe të paraqesë:

1. Numrin e nyjeve të eksploruara nga secili algoritëm.
2. Kohën e ekzekutimit për secilin algoritëm.
3. Përmirësimin e performancës pas aplikimit të Alpha-Beta Pruning.
4. Ndikimin e thellësisë së kërkimit në performancën e algoritmeve.

> Rezultatet mund të paraqiten në formë **tabelare** dhe **grafike**.

---

## Tabela e Krahasimit

| Search Depth | Algorithm | Nodes Explored | Execution Time (ms) | Best Move |
|:------------:|:----------|---------------:|--------------------:|:---------:|
| **1** | MiniMax    | – | – | – |
| **1** | Alpha-Beta | – | – | – |
| **2** | MiniMax    | – | – | – |
| **2** | Alpha-Beta | – | – | – |
| **3** | MiniMax    | – | – | – |
| **3** | Alpha-Beta | – | – | – |
| **4** | MiniMax    | – | – | – |
| **4** | Alpha-Beta | – | – | – |

> **Shënim:** Tabela duhet të plotësohet me rezultatet **reale** të ekzekutimit.

---

## Përfundimi

Në fund të detyrës pritet të demonstrohet funksionaliteti i algoritmit **MiniMax** dhe përfitimet që sjell optimizimi **Alpha-Beta Pruning**.

Përmes rezultateve eksperimentale duhet të vërtetohet se Alpha-Beta Pruning mund të:

- reduktojë numrin e nyjeve të eksploruara,
- ruajë rezultatin optimal të kërkimit,
- përmirësojë efikasitetin e algoritmit.

---

<div align="center">

### Qëllimi përfundimtar

**Identifikimi i lëvizjes optimale për të dy lojtarët dhe analiza e efikasitetit të MiniMax kundrejt Alpha-Beta Pruning në lojën e shahut.**

</div>
