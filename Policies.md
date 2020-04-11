**TBA**:

We need to explicitly define how we are recording graphics and relating them to the text



## Editorial policies



### Tokenization

The scribe does not always separate words as distinctly as a modern print edition.  You should use white space to separate word tokens.  Punctuation tokens may either immediately follow a word token or be separated from it by a space.  Use a hyphen to show the boundary between enclitic `-ve`, `-que` or `-ne` from the word it is attached to.

**Usage of white space**

Examples:

![white space separating words](http://www.homermultitext.org/iipsrv?OBJ=IIP,1.0&FIF=/project/homer/pyramidal/deepzoom/ecod/bern88imgs/v1/bern88_001v.tif&RGN=0.3790,0.1462,0.1036,0.01908&wID=300&CVT=JPEG)

Transcription:

```
tibi sacra fero
```


![following punctuation](http://www.homermultitext.org/iipsrv?OBJ=IIP,1.0&FIF=/project/homer/pyramidal/deepzoom/ecod/bern88imgs/v1/bern88_001v.tif&RGN=0.3565,0.4892,0.04142,0.01614&wID=300&CVT=JPEG)

Transcription:

```
celsa~
```



![separated punctuatio](http://www.homermultitext.org/iipsrv?OBJ=IIP,1.0&FIF=/project/homer/pyramidal/deepzoom/ecod/bern88imgs/v1/bern88_001v.tif&RGN=0.5186,0.3573,0.06800,0.01761&wID=300&CVT=JPEG)

Transcription:

```
musis ~
```


**enclitics (-que, -ne, -ve)**


Example:

![enclitic -que](http://www.homermultitext.org/iipsrv?OBJ=IIP,1.0&FIF=/project/homer/pyramidal/deepzoom/ecod/bern88imgs/v1/bern88_001v.tif&RGN=0.4853,0.1451,0.07175,0.02079&wID=300&CVT=JPEG)


Transcription:

```
docti-que
```


### Character set:  punctuation

**high stop**: transcribed as `~` (Unicode high stop is evil)

Example:

![high stop](http://www.homermultitext.org/iipsrv?OBJ=IIP,1.0&FIF=/project/homer/pyramidal/deepzoom/ecod/bern88imgs/v1/bern88_001v.tif&RGN=0.5737,0.1311,0.06230,0.01602&wID=300&CVT=JPEG)

Transcription:

```
auctor ~
```

### Character set: alphabetic characters

There is no distinct "j" or "v" character for consonantal values of "i" and "u".

Example:

![consonantal u](http://www.homermultitext.org/iipsrv?OBJ=IIP,1.0&FIF=/project/homer/pyramidal/deepzoom/ecod/bern88imgs/v1/bern88_001v.tif&RGN=0.4225,0.5621,0.05545,0.01871&wID=300&CVT=JPEG)

Transcription:

```
obuersa
```

The scribe uses a "y" in some Greek names.  The form can be highlighted with an overdot.  We take this simply as part of the letter form.

Example:

![y](http://www.homermultitext.org/iipsrv?OBJ=IIP,1.0&FIF=/project/homer/pyramidal/deepzoom/ecod/bern88imgs/v1/bern88_001v.tif&RGN=0.3523,0.7862,0.05724,0.01725&wID=300&CVT=JPEG)

Transcription:

```
cynosura
```


### Character set: variant forms of letters and ligatures


Note the following common variant forms and ligatures. We do *not* treat these as abbreviations.

**final m**

Example:

![final m](http://www.homermultitext.org/iipsrv?OBJ=IIP,1.0&FIF=/project/homer/pyramidal/deepzoom/ecod/bern88imgs/v1/bern88_001v.tif&RGN=0.4007,0.2002,0.04729,0.01639&wID=300&CVT=JPEG)


Transcription:

```
cancrum
```

**ae ligature**


Example:

![ae ligature](http://www.homermultitext.org/iipsrv?OBJ=IIP,1.0&FIF=/project/homer/pyramidal/deepzoom/ecod/bern88imgs/v1/bern88_001v.tif&RGN=0.3723,0.3937,0.01190,0.01541&wID=60&CVT=JPEG)


Transcription:

```
ae
```


**et ligature**


Example:

![et ligature](http://www.homermultitext.org/iipsrv?OBJ=IIP,1.0&FIF=/project/homer/pyramidal/deepzoom/ecod/bern88imgs/v1/bern88_001v.tif&RGN=0.4555,0.4447,0.01582,0.01064&wID=60&CVT=JPEG)


Transcription:

```
et
```

**que ligature**

Example:

![-que ligature](http://www.homermultitext.org/iipsrv?OBJ=IIP,1.0&FIF=/project/homer/pyramidal/deepzoom/ecod/bern88imgs/v1/bern88_001v.tif&RGN=0.2741,0.3099,0.06898,0.01920&wID=300&CVT=JPEG)


Transcription:

```
Sidera-que
```

### TEI usage

Paired within `choice`:

#### Second hand deletes and replaces:  TEI `sic` and `corr`

We use `sic`/`corr` to mark places where the original text has been corrected.  In Bern 88, the scribe likes to mark a single character to remove with an underdot signifying "delete this";  the correction can be written directly over the "erroneous" text.

![Folio 1 v](http://www.homermultitext.org/iipsrv?OBJ=IIP,1.0&FIF=/project/homer/pyramidal/deepzoom/ecod/bern88imgs/v1/bern88_001v.tif&RGN=0.3790,0.3741,0.03718,0.02091&wID=300&CVT=JPEG)

```
<choice><sic>adsis</sic><corr>assis</corr></choice>
```

When he deletes a longer sequence of characters, he marks the text to delete with an underscore, often "fenced" on one (as here) or both ends.

![long deletion](http://www.homermultitext.org/iipsrv?OBJ=IIP,1.0&FIF=/project/homer/pyramidal/deepzoom/ecod/bern88imgs/v1/bern88_001v.tif&RGN=0.2648,0.6327,0.07436,0.01773&wID=300&CVT=JPEG)

```
<choice><sic>donabat</sic><corr>donauit</corr>
```

#### Second hand offers an alternate reading: TEI `orig` and `reg`

A second hand has compared the text to other versions of the *Aratea* and noted alternate readings.  These are often written immediately above the text to replace, and signalled with a symbol that looks like a "+" or "t".  We record the original text with `orig` and the alternate reading with `reg`.
We do not add a "+" character to our transcription because it is not part of the text: the TEI `reg` element encodes its meaning.

![Folio 1 verso](http://www.homermultitext.org/iipsrv?OBJ=IIP,1.0&FIF=/project/homer/pyramidal/deepzoom/ecod/bern88imgs/v1/bern88_001v.tif&RGN=0.4023,0.3515,0.05153,0.02617&wID=300&CVT=JPEG)

```
<choice><orig>conor</orig><reg>cogor</reg></choice>
```

#### Second hand adds (rather than replacing) additional text:  TEI  `add`

![Folio 1 verso](http://www.homermultitext.org/iipsrv?OBJ=IIP,1.0&FIF=/project/homer/pyramidal/deepzoom/ecod/bern88imgs/v1/bern88_001v.tif&RGN=0.2588,0.6507,0.4349,0.03449&wID=800&CVT=JPEG)


```
<l n="34"><choice><sic>quid</sic><corr>quod</corr></choice> fidae comites~ prima incunabula magni </l>
<l n="35"><add>Fouerunt <persName>iovis</persName> attonitae cum furta parentis~ </add></l>
```
