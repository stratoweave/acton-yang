# Test of YANG generated data classes

This project contains tests of the data classes that we can generate from YANG
models.

The data class modules are derived modules: they have no file under `src/`. The
entry in `Build.act` names them. A build calls the function
`gen.derive_modules`, which generates their source from the YANG models in
`src/gen.act`, and writes it to `out/derived/src/`.
