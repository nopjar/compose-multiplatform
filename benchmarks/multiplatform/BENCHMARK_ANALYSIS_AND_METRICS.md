# Compose Multiplatform: Benchmark Analysis, Target Comparison & Metrics Guide

## 1. Executive Summary

This guide provides an empirical and architectural breakdown of Compose Multiplatform performance across **Wasm-SDL** (WebAssembly on Node.js + SDL2), **Desktop (JVM)**, and **Native macOS (Kotlin/Native)**. It details empirical results across 12 standard benchmark workloads, explains the root causes of performance differentials (such as GPU acceleration vs. CPU rasterization and HotSpot JIT vs. Wasm execution), and provides a critical framework for interpreting performance metrics.

---

## 2. Benchmark Comparison: Desktop (JVM) vs. Wasm-SDL

The table below summarizes benchmark runs executed with 1,000 measured frames and 100 warmup frames (Compose Multiplatform `1.11.1` on Kotlin `2.3.20`).

### Empirical Results Table

| Benchmark Workload | Desktop CPU | Desktop GPU | Desktop Total | Desktop FPS | Wasm CPU | Wasm GPU | Wasm Total | Wasm FPS | Dominant Factor / Winner |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **HeavyShader** | 332.03 ms | 0.00 ms | 332.03 ms | 3.0 | 28.92 ms | 1.01 ms | **29.93 ms** | **33.4** | **Wasm-SDL 11.09x faster** (GPU Shader Offloading) |
| **CanvasDrawing** | 46.25 ms | 0.00 ms | 46.25 ms | 21.6 | 13.88 ms | 0.72 ms | **14.60 ms** | **68.5** | **Wasm-SDL 3.17x faster** (Hardware 2D Primitives) |
| **AnimatedVisibility** | 2.16 ms | 0.00 ms | 2.16 ms | 462.8 | 0.34 ms | 0.49 ms | **0.83 ms** | **1205.0** | **Wasm-SDL 2.60x faster** (Lightweight Loop Overhead) |
| **LazyList** | 6.77 ms | 0.00 ms | 6.77 ms | 147.8 | 1.65 ms | 1.24 ms | **2.89 ms** | **346.3** | **Wasm-SDL 2.34x faster** (Scroll Draw Batching) |
| **LazyGrid-SmoothScroll** | 2.22 ms | 0.00 ms | 2.22 ms | 450.0 | 1.05 ms | 0.55 ms | **1.60 ms** | **626.4** | **Wasm-SDL 1.39x faster** (Incremental Invalidation) |
| **LazyGrid-SmoothScroll-ItemLaunchedEffect** | 2.17 ms | 0.00 ms | 2.17 ms | 461.0 | 1.07 ms | 0.54 ms | **1.61 ms** | **622.6** | **Wasm-SDL 1.35x faster** (Smooth State Updates) |
| **MultipleComponents** | 2.25 ms | 0.00 ms | **2.25 ms** | **445.1** | 1.80 ms | 1.29 ms | 3.09 ms | 323.8 | **Desktop 1.37x faster** (Tree Traversal & JIT) |
| **LazyGrid-ItemLaunchedEffect** | 4.32 ms | 0.00 ms | **4.32 ms** | **231.4** | 5.90 ms | 0.86 ms | 6.76 ms | 147.9 | **Desktop 1.57x faster** (Full Recomposition Pass) |
| **LazyGrid** (Jump Scroll) | 4.35 ms | 0.00 ms | **4.35 ms** | **229.8** | 6.20 ms | 0.84 ms | 7.05 ms | 141.9 | **Desktop 1.62x faster** (Large Hierarchy Layout) |
| **MultipleComponents-NoVectorGraphics** | 2.24 ms | 0.00 ms | **2.24 ms** | **447.2** | 2.24 ms | 1.51 ms | 3.75 ms | 266.8 | **Desktop 1.68x faster** (Pure CPU Layout Measurement) |
| **VisualEffects** | 12.37 ms | 0.00 ms | **12.37 ms** | **80.9** | 21.55 ms | 1.02 ms | 22.57 ms | 44.3 | **Desktop 1.83x faster** (Particle Math & Hierarchy) |
| **TextLayout** | 21.56 ms | 0.00 ms | **21.56 ms** | **46.4** | 46.73 ms | 1.26 ms | 47.99 ms | 20.8 | **Desktop 2.23x faster** (Font Shaping & HarfBuzz) |

---

## 3. Architectural Root Causes & System Mechanics

### 3.1 Hardware GPU Parallelism vs. CPU Software Rasterization

The massive speedups observed in `HeavyShader` (11.09x) and `CanvasDrawing` (3.17x) on Wasm-SDL are driven by the underlying rendering backend:

1. **`HeavyShader`**:
   - Evaluates a custom SkSL fragment shader (`RuntimeEffect`) computing trigonometric and fractal color transformations for every pixel on a 1920×1080 canvas (~2.07 million pixels).
   - **Wasm-SDL (GPU Offloaded)**: Compiles the SkSL shader into native GPU machine instructions and executes concurrently across thousands of GPU shader cores (~1 ms GPU execution time).
   - **Desktop JVM Headless (CPU Software Rasterized)**: Evaluates the fragment shader per-pixel sequentially in CPU memory (~332 ms).

2. **`CanvasDrawing`**:
   - Executes hundreds of 2D canvas primitives per frame (radial gradients, animated bezier paths, anti-aliased circles).
   - **Wasm-SDL**: The Skia GL backend converts paths and gradient fills into hardware-accelerated vertex meshes and textures.
   - **Desktop JVM Headless**: Skia performs manual rasterization, gradient ramp calculation, and pixel-by-pixel alpha blending in CPU system memory.

### 3.2 Why Headless Desktop JVM Runs Lack GPU on macOS / Linux

In standard GUI windowed mode, Compose Multiplatform for Desktop uses Skiko's `MetalRedrawer` on macOS. However, in the **headless benchmark harness**, offscreen GPU context support is constrained by `benchmarks/src/desktopMain/kotlin/GraphicsContext.desktop.kt`:

```kotlin
@OptIn(ExperimentalSkikoApi::class)
fun graphicsContext(): GraphicsContext? = when {
    hostOs.isWindows -> DirectXGraphicsContext()
    else -> {
        println("Unsupported desktop host OS: $hostOs. Using non-GPU graphic context")
        null
    }
}
```

When `graphicsContext()` returns `null`, the harness falls back to CPU rasterization via `Surface.makeRasterN32Premul(width, height)`.

Conversely, **Wasm-SDL** binds directly to the host's GPU via SDL2 and the `native_skiko.node` C++ OpenGL addon (`SdlGraphicsContext`), providing hardware-accelerated Skia rendering offscreen.

### 3.3 Why JVM Produces Timely CPU Rasterization While Software Wasm Would Stall

Despite performing pure software rasterization, the Desktop JVM executes 1,000 frames of `HeavyShader` in ~5.5 minutes, whereas pure software Wasm would take hours:

1. **Native C++ Skia Binaries + SIMD**: On JVM, Skia operations call precompiled native C++ binaries via JNI. Skia’s CPU rasterizer is compiled with host architecture vector instructions (AVX2 / AVX-512 / ARM NEON), processing blocks of 8 to 16 pixels per vector instruction.
2. **HotSpot C2 JIT Optimization**: The surrounding framework logic is compiled to optimized native machine code.
3. **Software Wasm Bottleneck**: Pure software Wasm execution lacks direct native SIMD vectorization and low-level memory access, turning intensive mathematical pixel evaluations into millions of interpreted/JITed bytecode loops.

### 3.4 Why Desktop JVM Outperforms in Layout, Text, and Deep Hierarchies

For workloads dominated by framework logic rather than graphics rasterization:

1. **`TextLayout` (Desktop is 2.23x faster)**:
   - Font metric resolution, HarfBuzz text shaping, paragraph break calculations, and glyph caching are heavily compute-bound on the CPU.
   - The HotSpot JIT compiler optimizes text processing loops and native JNI text transitions significantly more effectively than Kotlin/Wasm bytecode engines.
2. **`LazyGrid` & `VisualEffects` (Desktop is 1.6x - 1.8x faster)**:
   - Full jump-scroll recompositions, particle state calculations, and deep component hierarchy diffs benefit from HotSpot's escape analysis, inline caching, and advanced garbage collection.

---

## 4. In-Depth Metric Analysis: What to Consider

When evaluating benchmark metrics across Compose Multiplatform targets, consider the following technical factors to ensure accurate interpretations:

### 4.1 Total Time vs. CPU Time vs. GPU Time
* **Metric Definition**:
  - `cpuDuration`: Time spent executing Kotlin composable logic, layout measurement, placement, and recording Skia display lists.
  - `gpuDuration`: Time spent waiting for the GPU command queue to finish rasterizing and flushing buffers (`context.flushAndSubmit()`).
  - `totalDuration`: `cpuDuration + gpuDuration`.
* **Key Consideration**: Never compare `totalDuration` in isolation when evaluating compiler or framework efficiency. An unaccelerated target will report 100% of its rendering overhead inside `cpuDuration`, masking framework performance differences.

### 4.2 Percentiles (P50, P90, P99) and Frame Jitter
* **Metric Definition**:
  - `P50` (Median): Typical steady-state frame cost.
  - `P90` / `P99`: Worst-case tail latency frames (jank / stutter).
* **Key Consideration**: Average FPS obscures frame drops. A benchmark averaging 300 FPS may still exhibit noticeable jank if P99 frame times spike above the 16.6 ms (60 Hz) or 8.3 ms (120 Hz) display budget due to GC pauses or dynamic reallocation.

### 4.3 Uncapped Headless FPS vs. Real V-Sync Capping
* **`SIMPLE` / Headless Mode**: Measures raw computational throughput without display throttling. Ideal for detecting small algorithmic regressions.
* **`REAL` Windowed Mode**: Synchronizes rendering with the physical monitor refresh rate (e.g., 60 Hz or 120 Hz).
* **Key Consideration**: In `REAL` mode, fast benchmarks (e.g., `AnimatedVisibility` at 1200 FPS) will appear throttled to 60 or 120 FPS. `REAL` mode measures dropped frames against frame budgets rather than raw throughput headroom.

### 4.4 Warmup Phases and JIT vs. AOT Dynamics
* **`warmupCount` Parameter**: Controls how many untimed frames are rendered before metric capture begins.
* **JVM**: Requires warmup frames (~50–100) for HotSpot C1/C2 JIT compilation and tiered method inlining to stabilize.
* **Kotlin/Native & Kotlin/Wasm**: AOT-compiled native code or pre-parsed Wasm modules achieve stable execution earlier, but warmup is still required to populate glyph caches, shader caches, and layout caches.

---

## 5. Benchmark Execution Matrix & Comparison Protocols

To ensure valid cross-platform performance comparisons, select the appropriate execution protocol:

```
+---------------------------------------------------------------------------------------------------+
| Benchmark Protocol Options                                                                        |
++---------------------------------------------------------------------------------------------------+
| 1. Native macOS Target (macos)  --> Headless Metal GPU (Offscreen) [Direct parity with Wasm-SDL] |
| 2. Wasm-SDL Target (wasm-sdl)    --> Headless OpenGL GPU via SDL2 + Skiko Node addon               |
| 3. Desktop JVM Windowed (real)   --> Interactive GUI Window with Metal GPU on macOS               |
| 4. Desktop JVM Headless          --> CPU Software Rasterizer (Pure CPU baseline)                  |
++---------------------------------------------------------------------------------------------------+
```

### Protocol 1: Symmetrical Headless GPU Parity (`macos` vs. `wasm-sdl`)
* **Objective**: Directly compare Kotlin/Native AOT against Kotlin/Wasm with both utilizing hardware GPU acceleration.
* **Commands**:
  ```bash
  cd benchmarks/multiplatform
  # Run Native macOS (Metal GPU)
  ./run_benchmarks.main.kts macos benchmarks=HeavyShader,CanvasDrawing,TextLayout frameCount=1000 warmupCount=100
  # Run Wasm-SDL (OpenGL GPU)
  export SKIKO_NATIVE_GL_ADDON="/path/to/native_skiko.node"
  ./run_benchmarks.main.kts wasm-sdl benchmarks=HeavyShader,CanvasDrawing,TextLayout frameCount=1000 warmupCount=100
  ```

### Protocol 2: End-to-End Real-World Desktop GUI Evaluation
* **Objective**: Measure real-world JVM desktop application performance with Metal GPU acceleration and window event processing.
* **Commands**:
  ```bash
  cd benchmarks/multiplatform
  ./run_benchmarks.main.kts desktop modes=real benchmarks=HeavyShader,CanvasDrawing,TextLayout
  ```

---

## 6. Actionable Optimization Strategy

1. **For Wasm Target Development**:
   - Focus optimization on **text layout shaping** and **complex hierarchy recompositions** (HarfBuzz caching, paragraph layout diffing).
   - Leverage Wasm-SDL's strong GPU pipeline for graphics-intensive UI components and custom shaders.
2. **For Cross-Platform Benchmarking Suites**:
   - Classify workloads into **Render-Bound / Shader-Bound** vs. **Compute-Bound / Layout-Bound**.
   - Use Native macOS (`macos`) for automated CI headless graphics parity, and Desktop Windowed (`desktop modes=real`) for interactive user-experience profiling.
