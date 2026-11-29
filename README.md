# Project-3

A Swing app that integrates two consecutive first-order reactions along a pipe reactor and plots both concentrations against normalised pipe length, one curve per swept parameter value. Java 8, September 2020.

## What it does

Fields: `C0` (0.2), `m0` (1), `T0` (1360), `p1` (0.3), `Δ` (0.05), `Parameter: C / m / T`, `Graph x start` (0) and `Graph x end` (1). **Calculate** sweeps the chosen parameter from its field value to `p1` in `Δ` steps, solves the reactor once per value, and draws every curve on two panels, C1(l) and C2(l), for the intermediate and the final product. Six colours cycle; the x fields clip the domain.

Defaults sweep concentration 0.2 to 0.3 by 0.05: three curves.

## How it works

`main/PipeReactor.java`:

```java
double k1 = a1 * Math.exp(-e1 / (r * t));
double k2 = a2 * Math.exp(-e2 / (r * t));
double A  = density * Math.PI * diameter * diameter / 4;
double dc1 = ((-k1 * c1) * A) / m;
double dc2 = ((k1 * c1 - k2 * c2) * A) / m;
```

`a1 = 2e11`, `e1 = 251000` J/mol, `a2 = 8e12`, `e2 = 297000` J/mol, `r = 8.31`, `diameter = 0.1` m, `density = 1.4` kg/m³, `molarMass = 0.02805` kg/mol, `length = 80` m, `dl = 0.5` m. The inlet mass fraction becomes mol/m³ via `c * density / molarMass`, 161 points are stepped along the pipe with explicit Euler (`dc * dl` per step), and both profiles return to mass fraction for plotting. x is `l / length`, so the abscissa always runs 0 to 1.

`u = m / (density * A)` is computed on line 28 and never read; the division is inlined into `dc1` and `dc2`.

`graphics/GraphDisplay.java` was rewritten: six graph colours plus a highlight set, point lists drawn as circles, `autoModeX`/`autoModeY` bounds, and `extrapolationEnabled` false by default so each curve is clipped to its own `lower()`/`upper()`. Axis labels are formatted by `GraphUtils.roundDouble`, capped at 7 characters. `GraphUtils` keeps Project-2's anti-aliased Bresenham and now nests `Line` and `Point`.

## Run

IntelliJ IDEA with the GUI Designer: the layout is in `main/MainWindow.form`, injected into `MainWindow` at build time and packaged by the `Project-3:jar` artifact. `pom.xml` sets only source/target 8.

`main/MainWindow.java` line 3 imports `com.sun.org.apache.bcel.internal.generic.ANEWARRAY`, an unused internal JDK class from an IDE auto-import. On JDK 8 that compiles; on JDK 9 and later `javac` stops: `package com.sun.org.apache.bcel.internal.generic is not visible (declared in module java.xml)`. Delete the line and `javac 21` builds all 12 sources (checked); starting the window still needs the IDE-generated form code.

## Limits

`main/Evaporator.java` is Project-1's evaporator with only the package line changed, referenced by nothing: dead code from the earlier assignment. No tests; `m0` is a mass flow, and both concentrations are converted with one fixed molar mass and density.

Third of a course series: Project-1 is a static evaporator, Project-2 adds hold-up and a time step, this one is a different subject. Course assignment, 2020.
