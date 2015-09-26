# Overview
This library provides the mechanisms to convert between types provided by [java-scala-utils](https://github.com/pnerg/java-scala-util) to their Scala equivalence and vice-versa.  
One can either perform explicit conversions by using a specific converter method or do implicit conversions using the decorator pattern provided by Scalas implicit method declaration.

## Explicit Conversions

This is the mechanism for performing the conversion by invoking a specific method taking the type you want to and converting it to its Scala or Java equivalence.   
There's converters for Java -> Scala, _javascalautils.converters.j2s.Converters_  
as well as from Scala -> Java, _javascalautils.converters.s2j.Converters_.   
There's also an aggregate converter containing both of these _javascalautils.converters.JavaScalaUtilConverters_.  
### Imports
Either import the converters you need:
```
import javascalautils.converters.j2s.Converters._
import javascalautils.converters.s2j.Converters._
```
or use the aggregate object composed of both above converters
```
import javascalautils.converters.JavaScalaUtilConverters._
```

### Code Examples
``` scala
import javascalautils.converters.JavaScalaUtilConverters._
import javascalautils.{Some => JSome}

val optionSome = asScalaOption(new JSome("Some is never None"))
val joptionSome = asJavaOption(Some("Some is never None"))
```

## Implicit Conversions
This utilizes the implicit mechanism in Scala to decorate any given class with new methods.  
More precisely this library provides _asScala_ methods on all supported Java types and _asJava_ methods on all supported Scala types.  
### Imports
This magic is enabled by having the right imports in scope.  
Just as with the explicit converters the implicit ones are divided into  
Java -> Scala, _javascalautils.converters.j2s.Implicits_  
as well as from Scala -> Java, _javascalautils.converters.s2j.Implicits_.  
Or one can choose to use the aggregate implicit _javascalautils.converters.JavaScalaUtilImplicits_.  
It's again a matter of having the right imports in scope.
```
import javascalautils.converters.j2s.Implicits._
import javascalautils.converters.s2j.Implicits._
```
or use the aggregate object composed of both above implicits.
```
import javascalautils.converters.JavaScalaUtilImplicits._
```

### Code Examples
``` scala
import javascalautils.converters.JavaScalaUtilImplicits._
import javascalautils.{Some => JSome}

val some = new JSome("Some is never None").asScala
val jsome = Some("Some is never None").asJava
```