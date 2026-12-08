Should not be used to compare against desktop real?
Reason: It seems like desktop real is running at 60fps capped while wasm-sdl does not.
Can't tell if this has major impacts on the results.

run3 has `SDL_GL_SetSwapInterval(1);` set by hand in `/Users/dustin.feucht/projects/compose-multiplatform/benchmarks/multiplatform/benchmarks/runtimes/core/skiko_sdl_core.cpp`