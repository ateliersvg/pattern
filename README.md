<h1 align="center">
  <img src=".github/atelier-pattern.svg" alt="Atelier Pattern">
</h1>

<p align="center">Generate SVG patterns in PHP.</p>

<p align="center">
  <img alt="PHP Version" src="https://img.shields.io/badge/PHP-8.3%2B-f4715c?labelColor=14141c">
  <img alt="Version" src="https://img.shields.io/packagist/v/atelier/pattern?label=Version&labelColor=14141c&color=f4715c">
  <img alt="Tests" src="https://img.shields.io/github/actions/workflow/status/ateliersvg/pattern/CI.yml?branch=main&label=Tests&labelColor=14141c&color=f4715c">
  <img alt="PHPUnit" src="https://img.shields.io/badge/PHPUnit-12%20%7C%2013-f4715c?labelColor=14141c">
  <img alt="PHPStan" src="https://img.shields.io/badge/PHPStan-max-f4715c?labelColor=14141c">
  <img alt="License" src="https://img.shields.io/badge/License-MIT-f4715c?labelColor=14141c">
</p>

```php
use Atelier\Pattern\Pattern;

$dots = Pattern::dots(spacing: 14, radius: 2.2, stagger: 0.5)
    ->withColor('#f4715c');
```

<p align="center">
  <img src="docs/images/dots.svg" width="240" alt="Staggered dots repeating across a surface">
  <img src="docs/images/seigaiha.svg" width="240" alt="Overlapping arcs forming a repeating seigaiha pattern">
</p>

**[Fill and stroke](#fill-and-stroke) · [Styling](#styling) · [Patterns](#patterns) ·
[Examples](#examples) · [Documentation](#documentation)**

## Installation

```bash
composer require atelier/pattern
```

Requires PHP 8.3 or later. Composer installs `atelier/svg`.

## Fill and stroke

Register the tile once in an Atelier SVG document. Reuse the same PHP object
for the rectangle's fill and the circle's stroke.

```php
use Atelier\Pattern\PatternRegistry;

(new PatternRegistry($dots))
    ->attachTo($document);

$rectangle->setAttribute('fill', $dots->fill());
$circle->setAttribute('stroke', $dots->fill());
```

Both shapes reference the same `<pattern>` in `<defs>`. Set `stagger: 0` for aligned rows
or `0.5` for a half-step offset. See the [complete example](docs/getting-started.md#fill-a-shape).

## Styling

Start with vertical stripes. Rotate and recolor them for a second fill, then
lower the opacity for a third. All three tiles keep the same spacing and thickness.

<p align="center">
  <img src=".github/stripe-styles.svg" width="700" alt="Vertical blue stripes, diagonal coral stripes and the same diagonal stripes at 35 percent opacity">
</p>

```php
use Atelier\Pattern\Pattern;
use Atelier\Pattern\PatternRegistry;

$stripes = Pattern::stripes(spacing: 12, thickness: 4)
    ->withColor('#2563eb');

$accent = $stripes
    ->withColor('#e0523e')
    ->withAngle(30);

$muted = $accent->withOpacity(0.35);

$registry = new PatternRegistry($stripes, $accent, $muted);
$registry->attachTo($document);
```

Each variation gets its own ID. Use `$stripes->fill()`, `$accent->fill()` or
`$muted->fill()` on any shape in the document. The gaps stay transparent.

Omit `withColor()` to inherit `currentColor` from the SVG root. The pattern
inherits through `<defs>`, so changing the rectangle's `color` leaves the dots unchanged.

## Patterns

Reuse the same seed to reproduce a random tile, for example `Pattern::confetti(seed: 42)`.

<table>
  <tr>
    <td align="center" width="50%">
      <a href="docs/patterns/dots.md"><img src="docs/images/dots.svg" width="180" alt="Rows of dots offset by half the spacing"><br>Dots</a>
    </td>
    <td align="center" width="50%">
      <a href="docs/patterns/stripes.md"><img src="docs/images/stripes.svg" width="180" alt="Parallel bands"><br>Stripes</a>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="docs/patterns/crosshatch.md"><img src="docs/images/crosshatch.svg" width="180" alt="Two sets of diagonals crossing"><br>Crosshatch</a>
    </td>
    <td align="center" width="50%">
      <a href="docs/patterns/grid.md"><img src="docs/images/grid.svg" width="180" alt="Square cells drawn with rules"><br>Grid</a>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="docs/patterns/triangles.md"><img src="docs/images/triangles.svg" width="180" alt="A tessellation of equilateral triangles"><br>Triangles</a>
    </td>
    <td align="center" width="50%">
      <a href="docs/patterns/honeycomb.md"><img src="docs/images/honeycomb.svg" width="180" alt="A hexagonal mesh"><br>Honeycomb</a>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="docs/patterns/scales.md"><img src="docs/images/scales.svg" width="180" alt="Overlapping arcs laid out like fish scales"><br>Scales</a>
    </td>
    <td align="center" width="50%">
      <a href="docs/patterns/herringbone.md"><img src="docs/images/herringbone.svg" width="180" alt="Bricks laid in a herringbone"><br>Herringbone</a>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="docs/patterns/chevron.md"><img src="docs/images/chevron.svg" width="180" alt="Stacked zigzags"><br>Chevron</a>
    </td>
    <td align="center" width="50%">
      <a href="docs/patterns/houndstooth.md"><img src="docs/images/houndstooth.svg" width="180" alt="Houndstooth check"><br>Houndstooth</a>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="docs/patterns/isometric-cubes.md"><img src="docs/images/isometric-cubes.svg" width="180" alt="Rhombs shaded as a stack of cubes"><br>Isometric cubes</a>
    </td>
    <td align="center" width="50%">
      <a href="docs/patterns/asanoha.md"><img src="docs/images/asanoha.svg" width="180" alt="Asanoha, the hemp leaf"><br>Asanoha</a>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="docs/patterns/seigaiha.md"><img src="docs/images/seigaiha.svg" width="180" alt="Rows of concentric fans"><br>Seigaiha</a>
    </td>
    <td align="center" width="50%">
      <a href="docs/patterns/flower-of-life.md"><img src="docs/images/flower-of-life.svg" width="180" alt="Circles on a triangular lattice"><br>Flower of life</a>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="docs/patterns/checker.md"><img src="docs/images/checker.svg" width="180" alt="Alternating filled and transparent cells"><br>Checker</a>
    </td>
    <td align="center" width="50%">
      <a href="docs/patterns/quatrefoil.md"><img src="docs/images/quatrefoil.svg" width="180" alt="Four lobes to a rosette"><br>Quatrefoil</a>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="docs/patterns/greek-key.md"><img src="docs/images/greek-key.svg" width="180" alt="A running meander"><br>Greek key</a>
    </td>
    <td align="center" width="50%">
      <a href="docs/patterns/truchet.md"><img src="docs/images/truchet.svg" width="180" alt="Quarter circle arcs forming continuous loops"><br>Truchet</a>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="docs/patterns/jittered-dots.md"><img src="docs/images/jittered-dots.svg" width="180" alt="Dots scattered off their lattice"><br>Jittered dots</a>
    </td>
    <td align="center" width="50%">
      <a href="docs/patterns/rough-hatch.md"><img src="docs/images/rough-hatch.svg" width="180" alt="Hatching with uneven spacing and slope"><br>Rough hatch</a>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="docs/patterns/staggered-bricks.md"><img src="docs/images/staggered-bricks.svg" width="180" alt="Coursed brickwork with an uneven bond"><br>Staggered bricks</a>
    </td>
    <td align="center" width="50%">
      <a href="docs/patterns/confetti.md"><img src="docs/images/confetti.svg" width="180" alt="Scattered shapes of varying size and angle"><br>Confetti</a>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="docs/patterns/voronoi.md"><img src="docs/images/voronoi.svg" width="180" alt="The edges of a Voronoi partition"><br>Voronoi</a>
    </td>
    <td align="center" width="50%">
      <a href="docs/patterns/mosaic.md"><img src="docs/images/mosaic.svg" width="180" alt="A Voronoi partition read on a grid of square cells"><br>Mosaic</a>
    </td>
  </tr>
</table>

## Examples

Run the gallery from a checkout with the dependencies installed.

```bash
composer gallery
```

Open `examples/output/index.html` to see each pattern on a 300 × 200 surface.

## Documentation

- [Fill a shape with a pattern](docs/getting-started.md#fill-a-shape)
- [Set the tile color](docs/getting-started.md#give-it-a-colour)
- [Browse patterns and their options](docs/patterns/index.md)

[Full documentation](https://ateliersvg.com/pattern/)

## Contributing

[Report a bug or suggest a feature](https://github.com/ateliersvg/pattern/issues/new)
or [open a pull request](https://github.com/ateliersvg/pattern/pulls).

Run the checks before submitting a change.

```bash
composer qa
```

Please add tests for your changes and update the documentation where needed.

## License

Atelier Pattern is released under the [MIT License](LICENSE).
