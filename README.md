# Ray tracer in C++

A ray tracer written from scratch in C++17 while learning rendering. It follows Peter Shirley's [Ray Tracing in One Weekend](https://raytracing.github.io/books/RayTracingInOneWeekend.html).

## What it does so far

- Casts one ray through each pixel of a 400-pixel-wide, 16:9 image
- Hits spheres through a shared `hittable` interface and keeps the nearest hit
- Shades each hit by its surface normal, with a sky gradient behind
- Writes the result as a plain-text PPM image

## Build and run

Needs CMake 3.16+ and a C++17 compiler.

```bash
cmake -S . -B build
cmake --build build
./build/raytracer > image.ppm
```

Open `image.ppm` in any image viewer that reads PPM.

## Files

- `main.cc`: camera, scene and render loop
- `vec3.h`, `ray.h`, `color.h`: vector math, rays and pixel output
- `hittable.h`, `hittable_list.h`, `sphere.h`: objects a ray can hit
- `interval.h`, `rtweekend.h`: shared helpers and constants
