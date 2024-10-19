This documentation concisely guides the development of a new frontend for ESBMC, the Efficient SMT-Based Model Checker.

**1. No Centralized AST-to-GOTO Translation:** ESBMC does not rely on a "central" file to receive an Abstract Syntax Tree (AST) and convert it to a GOTO program. This is because the GOTO intermediate representation does not follow a fixed grammar. Instead, GOTO is generated dynamically during the compilation process. The translation is tightly integrated with the processing steps.

**2. Main Interface – languaget:** The key interface to handle source file processing and GOTO program generation is the languaget class. Every frontend in ESBMC, including C/C++, Python, and Jimple, implements this interface. When creating a new frontend, you'll need to develop your implementation of this interface to handle the input language and generate the corresponding GOTO program.

**3. Using ASTs from Other Frontends:** If your new frontend involves generating an AST (Abstract Syntax Tree), reviewing the existing implementations of the Python and Jimple frontends might be helpful. These provide examples of translating AST nodes to GOTO instructions within ESBMC. For reference, see the [Python and Jimple Frontend Pull Request](https://github.com/esbmc/esbmc/pull/503).

**4. Required Implementation Files:** In the case of integrating a new language, you'll likely need to mirror the file structure and functionality of the existing C/C++ frontend. Specifically, you should implement the following key files:

* _clang_c_language:_ Handles language-specific operations and the integration with ESBMC's core analysis engine.
* _clang_c_convert:_ Converts AST nodes into GOTO instructions.
* _clang_c_adjust:_ Performs final adjustments on the GOTO program, ensuring it conforms to the desired execution model and constraints.

**5. Additional Considerations**

* _Build System:_ Ensure your new frontend is included in the CMake build system. You must modify CMakeLists.txt to register the new language and its dependencies.

* _Solvers:_ ESBMC supports multiple SMT solvers (e.g., Z3, Boolector), so make sure your frontend generates GOTO programs compatible with these backends.
* _Testing:_ Once implemented, extensive testing is required. You can leverage ESBMC’s existing regression test suite to check the correctness of the GOTO generation and validation processes.

**6. Development Resources**

* Explore ESBMC’s [source code repository](https://github.com/esbmc/esbmc) for further insights into existing frontends.

* The community discussions and open pull requests on GitHub often contain valuable information about ongoing development efforts related to new language support.

* Following these steps, you can successfully integrate a new language frontend into ESBMC.