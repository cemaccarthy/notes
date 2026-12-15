# Lilaq: A Comprehensive Guide to the Typsetting Package Designed for Typst

> In this guide you will learn how to use Lilaq for creating basic diagrams and plots.

---

## I. Quick-Start Giude

### ==<blue>Getting Started==

We will start by importing Lilaq under the canonical abbreviation `lq`.

```lilaq
#import "@preview/lilaq:0.6.0" as lq
```

This way, the Typst compiler automatically downloads and installs the package. *You can also download Lilaq manually from the repository and import a local version*. Since Lilaq has a rather flat namespace with many definitions, it is highly recommended not to import everything `*`` into the global scope.

### ====