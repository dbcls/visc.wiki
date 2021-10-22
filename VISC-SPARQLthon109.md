現状の VISC RDF モデルでは、各バリアントの型ごとに座標の扱いを FALDO で正確に記述しているが、
ゲノム範囲を指定した検索や同一性判定などにおいて SPARQL クエリのパターンが異なり、
UNION を多用した冗長なものになるという問題があった。

このため、gvo にショートカットとなる predicate を追加することで範囲検索用のインデックスを追加する。

* `gvo:lft` (gte; Greater than or equal)
  * left-most position of the variant
* `gvo:rgt` (lte; Less than or equal)
  * right-most position of the variant

## Examples

### SNV

```
<variant>
  a: gvo:SNV ;
  gvo:lft 500 ;
  gvo:rgt 500 ;
  gvo:chr hco:1 ;
  gvo:ref "A" ;
  gvo:alt "T" ;
  faldo:location [...snip...]
```

※同じポジションを `lft`, `rgt` に割り当てる

### MNV

```
<variant>
  a: gvo:MNV ;
  gvo:lft 501 ;
  gvo:rgt 504 ;
  gvo:chr hco:1 ;
  gvo:ref "ATGC" ;
  gvo:alt "TTTT" ;
  faldo:location [...snip...]
```

### Deletion

```
<variant>
  a: gvo:Deletion ;
  gvo:lft 501 ;
  gvo:rgt 504 ;
  gvo:chr hco:1 ;
  gvo:ref "ATGC" ;
  gvo:alt "" ;
  faldo:location [...snip...] .
```

### Insertion

```
<variant>
  a: gvo:Insertion ;
  gvo:lft 500 ;
  gvo:rgt 501 ;
  gvo:chr hco:1 ;
  gvo:ref "" ;
  gvo:alt "ATGC" ;
  faldo:location [...snip...] .
```

※500と501の間に挿入があるとき、501〜600の範囲検索では含まれないが、500〜600の範囲検索では含まれる
（という境界条件でよければ、`Insertion` と `Indel` だけ `lft`, `rgt` を入れ替えるといったトリッキーなことをする必要はないことを確認した）


### Indel

```
<variant>
  a: gvo:Indel ;
  gvo:lft 501 ;
  gvo:rgt 504 ;
  gvo:chr hco:1 ;
  gvo:ref "ATGC" ;
  gvo:alt "GG" ;
  faldo:location [...snip...] .
```
