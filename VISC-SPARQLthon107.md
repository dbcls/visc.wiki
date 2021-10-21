## Slack #var-meeting より

### 2021-07-01

Toshiaki Katayama  03:47

11月8-12日にバルセロナorバーチャルで開催予定の[ELIIXIR BioHackathon](https://biohackathon-europe.org/projects.html)ですが、
```
50 - Application of genome graph for standard representation of structural variations in RDF
```
採択されましたー。

### 2021-08-05

Toshiaki Katayama  18:27

```
Hi Toshiaki,

I believe that at this point VG, SpOdgi and Sapfhir should each return
"equivalent" RDF.

SpOdgi and Sapfhir will also produce linear FALDO triples next to the
graph model in VG.

I will happily accept bug fixes and updates to SpOdgi, but what little
time I have I rather spend on Sapfhir/handlegraph4j.

Regards,
Jerven
```

VISC hackathon2ではSpOdgiを試しましたが[Sapfhir](https://github.com/JervenBolleman/sapfhir)も試したほうがいいのかな

いずれにしても生成されるRDFはどれも一緒ということなので、あとはSVを同グラフにエンコードしてアノテーションにマッピングするか @Takatomo Fujisawa

```
Hi Toshiaki,

I also forgot about
https://github.com/AndreaGuarracino/rs-spodgi

Regards,
Jerven
```

もういっこあった
`spodgi implemented in Rust.`
@Daisuke Satoh Rust出番ですね…

### [rs-spodgi](https://github.com/AndreaGuarracino/rs-spodgi)

これが使えると、

前回の予想作業：
https://docs.google.com/presentation/d/1Bd-RcRr7ug3UfSWJzj4ArfTT4CEgL7B2I4VzMqr8Iss/edit#slide=id.ge2167ae50b_10_5

* TODO
  * VCF → GFA https://github.com/GFA-spec/GFA-spec/blob/master/GFA1.md
    * 手書き？
  * GFA → ODGI https://odgi.readthedocs.io/en/latest/rst/quick_start.html
    * odgi build -g test/DRB1-3123.gfa -o DRB1-3123.og
  * ODGI → RDF https://github.com/pangenome/spodgi
    * ./odgi_to_rdf.py --syntax=ttl test/t.odgi test/t.ttl
  * or RDFを手書き
    * GVOでアノテーション

に対して、SVのGFAさえ作ればRDFにすぐシリアライズはできそうですね。

当面のゴール：
```
gnomAD SV VCF -- 手書き？--> GFA -- rs-spodgi --> RDF
```

* まずはVCFから変換するGFA1を理解する
  * https://github.com/GFA-spec/GFA-spec/blob/master/GFA1.md
* GFA2はGFA1のスーパーセット
  * https://github.com/GFA-spec/GFA-spec/blob/master/GFA2.md
* GFA-spec (GFA: Graphical Fragment Assembly (GFA) Format Specification)
  * http://gfa-spec.github.io/GFA-spec/

```
% cat test/t_small.gfa
H       VN:Z:1.0
S       1       CAAATAAG        DP:i:1  RC:i:8
L       1       +       3       +       0M
L       1       +       2       +       0M
S       2       A       DP:i:0  RC:i:0
S       3       G       DP:i:1  RC:i:1
L       2       -       3       -       0M
L       3       -       1       +       0M
P       x       1+,3+   *
P       y       2-,3-,1+        *
```

```
% ./target/release/rs-spodgi -g test/t_small.gfa > t_small.ttl
```

```
% cat t_small.ttl
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix node: <http://example.org/vg/node/> .
@prefix path: <http://example.org/vg/path/> .
@prefix vg: <http://biohackathon.org/resource/vg#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix faldo: <http://biohackathon.org/resource/faldo#> .

node:1 rdf:type vg:Node ;
       rdf:value "CAAATAAG" .
node:1 vg:linksForwardToForward node:3 .
node:1 vg:linksForwardToForward node:2 .
node:2 rdf:type vg:Node ;
       rdf:value "A" .
node:3 rdf:type vg:Node ;
       rdf:value "G" .
node:2 vg:linksReverseToReverse node:3 .
node:3 vg:linksReverseToForward node:1 .
path:x rdf:type vg:Path .
<x-region-1> rdf:type vg:Step ,
                      faldo:Region ;
             vg:rank "1"^^xsd:integer ;
             vg:path path:x ;
             vg:node node:1 ;
             faldo:begin <xf0> ;
             faldo:end <xf8> .
<xf0> rdf:type faldo:ExactPosition ,
               faldo:ForwardStrandPosition ;
      faldo:position "0"^^xsd:integer ;
      faldo:reference <x> .
<xf8> rdf:type faldo:ExactPosition ,
               faldo:ForwardStrandPosition ;
      faldo:position "0"^^xsd:integer ;
      faldo:reference <x> .
<x-region-2> rdf:type vg:Step ,
                      faldo:Region ;
             vg:rank "2"^^xsd:integer ;
             vg:path path:x ;
             vg:node node:3 ;
             faldo:begin <xf8> ;
             faldo:end <xf9> .
<xf8> rdf:type faldo:ExactPosition ,
               faldo:ForwardStrandPosition ;
      faldo:position "8"^^xsd:integer ;
      faldo:reference <x> .
<xf9> rdf:type faldo:ExactPosition ,
               faldo:ForwardStrandPosition ;
      faldo:position "8"^^xsd:integer ;
      faldo:reference <x> .
path:y rdf:type vg:Path .
<y-region-1> rdf:type vg:Step ,
                      faldo:Region ;
             vg:rank "1"^^xsd:integer ;
             vg:path path:y ;
             vg:reverseOfNode node:2 ;
             faldo:begin <yr0> ;
             faldo:end <yr1> .
<yr0> rdf:type faldo:ExactPosition ,
               faldo:ReverseStrandPosition ;
      faldo:position "0"^^xsd:integer ;
      faldo:reference <y> .
<yr1> rdf:type faldo:ExactPosition ,
               faldo:ReverseStrandPosition ;
      faldo:position "0"^^xsd:integer ;
      faldo:reference <y> .
<y-region-2> rdf:type vg:Step ,
                      faldo:Region ;
             vg:rank "2"^^xsd:integer ;
             vg:path path:y ;
             vg:reverseOfNode node:3 ;
             faldo:begin <yr1> ;
             faldo:end <yr2> .
<yr1> rdf:type faldo:ExactPosition ,
               faldo:ReverseStrandPosition ;
      faldo:position "1"^^xsd:integer ;
      faldo:reference <y> .
<yr2> rdf:type faldo:ExactPosition ,
               faldo:ReverseStrandPosition ;
      faldo:position "1"^^xsd:integer ;
      faldo:reference <y> .
<y-region-3> rdf:type vg:Step ,
                      faldo:Region ;
             vg:rank "3"^^xsd:integer ;
             vg:path path:y ;
             vg:node node:1 ;
             faldo:begin <yf2> ;
             faldo:end <yf10> .
<yf2> rdf:type faldo:ExactPosition ,
               faldo:ForwardStrandPosition ;
      faldo:position "2"^^xsd:integer ;
      faldo:reference <y> .
<yf10> rdf:type faldo:ExactPosition ,
                faldo:ForwardStrandPosition ;
       faldo:position "2"^^xsd:integer ;
       faldo:reference <y> .
```

課題：
* SVのGFAを作っていく
* SVを含むRDFからSV部分の型や領域をアノテーションするトリプルをどう足していくか決める
* どのようなRDFになるかが理解できたらGFAを介さずにSV VCF→RDFのコンバータを作るだけで良いかも

Takatomo Fujisawa  19:08
* 具体的には、https://github.com/dbcls/visc/tree/main/variant-rdf-spec/SV/gnomad をGFA(→RDF)にする