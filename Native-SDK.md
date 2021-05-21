# Getting Started

 * Download and unzip files
 * Include `include/deca/move.h` into your project
 * Link your project against `lib/deca_sdk.lib`
 * Make sure `deca_sdk.dll` is in PATH, or in your working directory, or located in the same directory as executable

For a list and description of supported functions and callbacks please refer to `include/deca/move.h`.

For a basic example of the usage please see `examples/native/main.cpp`.

Notes:

* All callbacks are coming from background threads
* If your application initializes COM library, you need to specify this explicitly in `deca_move_env_desc`