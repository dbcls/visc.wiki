現状の VISC RDF モデルでは、各バリアントの型ごとに座標の扱いを FALDO で正確に記述しているが、
ゲノム範囲を指定した検索や同一性判定などにおいて SPARQL クエリのパターンが異なり、
UNION を多用した冗長なものになるという問題があった。

このため、gvo にショートカットとなる predicate を追加することで範囲検索用のインデックスを追加する。

* gvo:gte (Greater than or equal)
  * left-most position of the variant
* gvo:lte (Less than or equal)
  * right-most position of the variant

## Examples

### SNV

```
<variant>
  a: gvo:SNV ;
  gvo:gte 500 ;
  gvo:lte 500 ;
  gvo:chr hco:1 ;
  gvo:ref "A" ;
  gvo:alt "T" ;
  faldo:location [...snip...]
```

同じポジションを gte, lte に割り当てる

### MNV

```
<variant>
  a: gvo:MNV ;
  gvo:gte 501 ;
  gvo:lte 504 ;
  gvo:chr hco:1 ;
  gvo:ref "ATGC" ;
  gvo:alt "TTTT" ;
  faldo:location [...snip...]
```

### Deletion

```
<variant>
  a: gvo:Deletion ;
  gvo:gte 501 ;
  gvo:lte 504 ;
  gvo:chr hco:1 ;
  gvo:ref "ATGC" ;
  gvo:alt "" ;
  faldo:location [...snip...] .
```

### Insertion

他の例では gte <= lte だが、Insertionは逆転させる。

```
<variant>
  a: gvo:Insertion ;
  gvo:gte 501 ;
  gvo:lte 500 ;
  gvo:chr hco:1 ;
  gvo:ref "" ;
  gvo:alt "ATGC" ;
  faldo:location [...snip...] .
```

### Indel

```
<variant>
  a: gvo:Indel ;
  gvo:gte 501 ;
  gvo:lte 504 ;
  gvo:chr hco:1 ;
  gvo:ref "ATGC" ;
  gvo:alt "GG" ;
  faldo:location [...snip...] .
```
