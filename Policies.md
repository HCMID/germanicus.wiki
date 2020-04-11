## Editorial policies

We need to explicitly define:

- what character set is allowed, and what are the semantics of each character
- how are we recording graphics and relating them to the text?


### Character set:  punctuation

**high stop**: transcribed as `~` (Unicode high stop is evil)

![high stop](http://www.homermultitext.org/iipsrv?OBJ=IIP,1.0&FIF=/project/homer/pyramidal/deepzoom/ecod/bern88imgs/v1/bern88_001v.tif&RGN=0.5737,0.1311,0.06230,0.01602&wID=300&CVT=JPEG) 

```
auctor ~
```


### Character set: variant forms of letters and ligatures

**final m**

![m](http://www.homermultitext.org/iipsrv?OBJ=IIP,1.0&FIF=/project/homer/pyramidal/deepzoom/ecod/bern88imgs/v1/bern88_001v.tif&RGN=0.4007,0.2002,0.04729,0.01639&wID=300&CVT=JPEG)

```
cancrum
```

**ae ligature**

![ae](http://www.homermultitext.org/iipsrv?OBJ=IIP,1.0&FIF=/project/homer/pyramidal/deepzoom/ecod/bern88imgs/v1/bern88_001v.tif&RGN=0.3723,0.3937,0.01190,0.01541&wID=60&CVT=JPEG)

```
ae
```

**et ligature**

![et](http://www.homermultitext.org/iipsrv?OBJ=IIP,1.0&FIF=/project/homer/pyramidal/deepzoom/ecod/bern88imgs/v1/bern88_001v.tif&RGN=0.4555,0.4447,0.01582,0.01064&wID=60&CVT=JPEG)

```
et
```

### TEI usage

Paired within `choice`:

`sic` and `corr`

We use `sic`/`corr` to mark places where the original text has been corrected.  In Bern 88, the scribe likes to mark text to remove with an underdot signifying "delete this";  the correction can be written directly over the "erroneous" text.  This habit 

![Folio 1 v](http://www.homermultitext.org/iipsrv?OBJ=IIP,1.0&FIF=/project/homer/pyramidal/deepzoom/ecod/bern88imgs/v1/bern88_001v.tif&RGN=0.3790,0.3741,0.03718,0.02091&wID=300&CVT=JPEG)

```
<choice><sic>adsis</sic><corr>assis</corr></choice>
```


![long deletion](http://www.homermultitext.org/iipsrv?OBJ=IIP,1.0&FIF=/project/homer/pyramidal/deepzoom/ecod/bern88imgs/v1/bern88_001v.tif&RGN=0.2648,0.6327,0.07436,0.01773&wID=5000&CVT=JPEG)

```
<choice><sic>donabat</sic><corr>donauit</corr>
```

`orig` and `reg` 

![Folio 1 verso](http://www.homermultitext.org/iipsrv?OBJ=IIP,1.0&FIF=/project/homer/pyramidal/deepzoom/ecod/bern88imgs/v1/bern88_001v.tif&RGN=0.4023,0.3515,0.05153,0.02617&wID=300&CVT=JPEG)

```
<choice><orig>conor</orig><reg>cogor</reg></choice>
```


`add`

![Folio 1 verso](http://www.homermultitext.org/iipsrv?OBJ=IIP,1.0&FIF=/project/homer/pyramidal/deepzoom/ecod/bern88imgs/v1/bern88_001v.tif&RGN=0.2588,0.6507,0.4349,0.03449&wID=800&CVT=JPEG)


```
<l n="34"><choice><sic>quid</sic><corr>quod</corr></choice> fidae comites~ prima incunabula magni </l>
<l n="35"><add>Fouerunt <persName>iovis</persName> attonitae cum furta parentis~ </add></l>
```
