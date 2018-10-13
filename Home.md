<p align = "center">
  <img src = "https://i.imgur.com/GQoZzTm.png">
</p>

Lingua Franca is an annotation-driven internalisation library for Java. In addiition to vast quality of life improvements and semi-automated generation of locale files, it supports properties, JSON and YAMl files. The companion Maven plugin provides compile-time linting and generation of embedded locale files via the `lint` and `generate` goals respectively.

Browsing through the Javadoc to learn how to best use Lingua Franca is not intuitive, hence a [quick start](https://github.com/Pante/Lingua-Franca/wiki/quick-start) and [example project](https://github.com/Pante/Lingua-Franca/tree/stable/lingua-example/src/main) are provided. Nevertheless if you prefer, the Javadoc can be found [here](https://repo.karuslabs.com/repository/lingua-franca-project/1.0.0/lingua-franca/apidocs/overview-summary.html).

***
### Feature Comparison

|                          | Plain Java | Lingua Franca |
|--------------------------|:----------:|:-------------:|
| Annotations              |      ❌     |       ✔       |
| Formatted Messages       |      ❌     |       ✔       |
| Optional Messages        |      ❌     |       ✔       |
| Embedded Resources       |      ✔     |       ✔       |
| Runtime Resources        |      ❌     |       ✔       |
| Locale File Generation   |      ❌     |       ✔       |
| Locale File (properties) |      ✔     |       ✔       |
| Locale File (JSON)       |      ❌     |       ✔       |
| Locale File (YAML)       |      ❌     |       ✔       |