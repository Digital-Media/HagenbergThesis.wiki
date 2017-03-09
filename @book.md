# @book

Describes a standalone book (monograph) which was created by one or more authors and published by a publishing company.

## BibLaTeX Example

```TeX
@book{BurgerBurge2015,
  author={Burger, Wilhelm and Burge, Mark James},
  title={Digitale Bildverarbeitung},
  subtitle={Eine algorithmische Einführung mit Java},
  publisher={Springer-Verlag},
  location={Heidelberg},
  edition={3},
  year={2015},
  hyphenation={german}
}
```

## Usage Notes

The edition of a book (using by the `edition` keyword) is only specified when there is *more* than one edition. Therefore do *not* use it to mark a first edition if there is no second one.

It is not necessary to include the ISBN in your entry.