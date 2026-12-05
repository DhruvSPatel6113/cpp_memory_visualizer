# C++ Memory Visualizer

> An interactive, browser-based C++ code simulator and memory layout visualizer powered by WebAssembly (Emscripten).

---

## 1. Project Overview (Non-Technical)

**C++ Memory Visualizer** is an educational tool and visual debugger that shows what happens inside a computer's memory while a C++ program runs. Instead of only seeing text output, learners and developers can step forward and backward through every instruction and watch variables, objects, pointers, references, and dynamic arrays appear, change, and get freed in real time.

### Who Is It For?
- **Students & C++ Beginners**: Builds a clear mental model of the **Call Stack** vs. **Heap Memory**, pointers (`*`), references (`&`), and object-oriented concepts like constructors, destructors, and inheritance.
- **Educators**: Useful for live demonstrations of dynamic allocation (`new` / `new[]`), deallocation (`delete` / `delete[]`), and pointer aliasing.
- **Developers**: Helpful for quickly tracing small C++ snippets and visualizing object/member layouts.

### What the Visualizer Shows
- **C++ Code Simulator (Left Panel)**: A code editor where you paste or write C++ code, click **Run Code**, and step through execution using **← Prev** and **Next →** (`Step X / Y`).
- **Call Stack**: Displays active function frames (such as `main()`, helper functions, constructors, and class methods). Local variables are grouped inside each frame, and class instances are rendered inside purple-bordered **Object** boxes with `[Inherited]` badges on inherited fields.
- **Heap Memory**: Displays dynamically allocated objects (`new ClassName`) and dynamic arrays (`new T[N]`) in red-bordered cards, along with their member fields (`addr->member`) or indexed elements (`addr->[i]`).
- **Pointer & Reference Arrows**: Draws animated dashed SVG arrows connecting pointer variables (yellow `#ffcc00`) and reference variables (green `#4CAF50`) directly to the memory addresses they point to.
- **Console Output**: Displays simulated `std::cout` output as well as automatic destructor notifications (`~ Destructor called: <name>`) when stack objects go out of scope.

### Typical User Workflow
1. Open the web app in a browser.
2. Enter a C++ program containing `int main() { ... }` in the editor.
3. Click **Run Code**. The C++ WebAssembly engine parses and simulates the entire program, recording a snapshot for every memory event.
4. Click **Next →** and **← Prev** to inspect the Call Stack, Heap Memory, pointer/reference arrows, and Console Output at each step.

---

## 2. Tech Stack & Dependencies

| Layer | Technology / File | Details |
| :--- | :--- | :--- |
| **Simulation Engine** | C++ (`src/MemoryModel.h`, `src/MemoryManager.h`, `src/MemoryManager.cpp`) | Uses C++ standard library headers only (`<string>`, `<vector>`, `<map>`, `<sstream>`, `<regex>`, `<algorithm>`, `<iostream>`). |
| **Wasm / JS Bridge** | Emscripten Embind (`src/bindings.cpp`) | Uses `<emscripten/bind.h>` (`EMSCRIPTEN_BINDINGS(memory_module)`) to expose structs, `std::vector` types, and `MemoryManager` to JavaScript. |
| **Compiled Wasm Artifacts** | `memory_engine.js`, `memory_engine.wasm` | Pre-compiled Emscripten modularized output exposing `createMemoryEngine()`. |
| **Frontend UI** | HTML5 (`index.html`), CSS3 (`style.css`), Vanilla JS (`app.js`) | Split-pane layout with DOM-rendered memory cards and an `<svg id="arrow-canvas">` overlay for Bezier pointer/reference arrows. |
| **Build / Package Managers** | *None* | No `CMakeLists.txt`, `Makefile`, or `package.json` is present in the repository; Wasm artifacts are committed directly to the root directory. |

---

## 3. System Architecture & Data Flow

The application runs **100% client-side** in the browser. When the page loads, `app.js` initializes the WebAssembly module via `createMemoryEngine()` and instantiates `new Module.MemoryManager()`. Clicking **Run Code** passes the raw C++ source string into the Wasm engine, which simulates execution and returns a vector of `MemorySnapshot` objects to JavaScript for step-by-step rendering.

```mermaid
flowchart LR
    UI["index.html & app.js (Browser UI)"] -->|"1. User clicks Run Code"| Engine["Module.MemoryManager.parseAndSimulate(code)"]
    Engine -->|"2. First pass: parse classes, inheritance, functions"| Parser["Class & Function Registry (classBlueprints, functionDefinitions)"]
    Parser -->|"3. Execute main_0 via executeBlock()"| Sim["Step-by-Step Simulator (Stack, Heap, Console)"]
    Sim -->|"4. saveSnapshot() on every event"| Hist["std::vector<MemorySnapshot> history"]
    Hist -->|"5. getHistory() via Embind"| JS["historyStates[] in app.js"]
    JS -->|"6. updateUI() + drawArrows(state)"| View["Call Stack, Heap Memory, Console & SVG Arrows"]
```

### Simulation Lifecycle
1. **Reset (`clearHistory`)**: Clears `history`, `functionDefinitions`, and `classBlueprints`; resets `nextStackAddress` to `0x1000`, `nextHeapAddress` to `0x8000`, `currentStep` to `0`, and pushes an empty initial `MemorySnapshot`.
2. **Parsing (`parseAndSimulate`)**:
   - Scans line-by-line, tracking brace depth (`bLevel`) and line numbers (`@@@<line>@@@` markers).
   - Extracts `class <Name>` blueprints (`classBlueprints`) including member types, names, and default values.
   - Extracts functions and class constructors/methods (`functionDefinitions`), keying functions as `<name>_<paramCount>` and constructors as `<Class>::<Class>_<paramCount>`.
   - Resolves single/multiple class inheritance (`class Derived : public Base1, ...`), copying inherited properties into `classBlueprints[Derived]` (and qualifying shadowed member names as `Base::member`).
3. **Execution (`executeBlock`)**:
   - Starts if `main_0` exists, pushing `main()` onto the stack, executing its body, and popping it at the end.
   - Every stack push/pop, variable allocation, heap allocation/free, value update, and `cout` print calls `saveSnapshot()`, appending a full copy of the current state to `history`.
4. **Rendering (`app.js`)**:
   - `updateUI()` renders the selected `historyStates[currentStepIndex]` into `#stack-container`, `#heap-container`, and `#console-container`.
   - `drawArrows(state)` iterates all stack and heap `MemoryVariable` items and draws cubic Bezier `<path>` arrows on `#arrow-canvas` whenever `(v.isPointer || v.isReference) && v.pointsTo !== ""`.

---

## 4. Complete Codebase Map (File-by-File Reference)

### Directory Tree

```text
cpp_memory_visualizer/
├── index.html              # Main HTML shell: code editor, controls, Stack/Heap containers, SVG overlay
├── style.css               # Dark-theme IDE styling, stack/heap cards, object boxes, SVG arrow animation
├── app.js                  # Wasm initialization, step navigation, DOM rendering, SVG arrow drawing
├── memory_engine.js        # Pre-compiled Emscripten JS glue (exports createMemoryEngine)
├── memory_engine.wasm      # Pre-compiled WebAssembly binary of the C++ MemoryManager engine
├── README.md               # Project documentation (this file)
└── src/
    ├── MemoryModel.h       # Core data structures: MemoryVariable, StackFrame, MemorySnapshot
    ├── MemoryManager.h     # ClassProperty struct and MemoryManager class declaration
    ├── MemoryManager.cpp   # C++ parser, interpreter, memory allocator, and snapshot recorder
    ├── bindings.cpp        # Emscripten Embind bindings exposing C++ types/methods to JS
    ├── main.cpp            # Standalone C++ CLI test harness for manual MemoryManager API calls
    ├── test_arr.cpp        # Standalone C++ CLI test harness for dynamic array (new int[5]) simulation
    ├── test_arr            # Pre-built native binary (test_arr)
    ├── test_engine         # Pre-built native binary (test_engine; source not in repo)
    └── test_inherit        # Pre-built native binary (test_inherit; source not in repo)
```

---

### Core C++ Engine (`src/`)

#### `src/MemoryModel.h`
Defines the immutable snapshot data model shared between C++ and JavaScript:
- `struct MemoryVariable`:
  - `std::string name`, `type`, `value`, `address`
  - `bool isPointer = false`, `std::string pointsTo = ""`, `bool isReference = false`
- `struct StackFrame`:
  - `std::string functionName`
  - `std::vector<MemoryVariable> variables`
- `struct MemorySnapshot`:
  - `int stepNumber`
  - `std::vector<StackFrame> stack`
  - `std::vector<MemoryVariable> heap`
  - `std::vector<std::string> consoleOut`
  - `int currentLine`

#### `src/MemoryManager.h` & `src/MemoryManager.cpp`
- `struct ClassProperty`: Stores `type`, `name`, `sourceClass`, and `defaultValue` for parsed class fields.
- **Helper Functions** (in `MemoryManager.cpp`):
  - `safeStoi(const std::string& str)`: Safe string-to-integer conversion using `std::stringstream` (returns `0` on parse failure).
  - `findArithOp(const std::string& s)`: Finds the first `+`, `-`, `*`, or `/` operator starting at index `1` (avoids treating a leading `-` sign as subtraction).
- **Address Allocation**:
  - `generateStackAddress()`: Generates `0x1000`, `0x1004`, `0x1008`, ... (`+4` per allocation).
  - `generateHeapAddress()`: Generates `0x8000`, `0x8004`, `0x8008`, ... (`+4` per allocation).
- **Stack & Heap Operations**:
  - `pushStackFrame(name)` / `popStackFrame()`: Pushes/pops `StackFrame`. On pop, checks for stack objects (`var.value == "Object"` without `.` in `var.name`) and logs `~ Destructor called: <name>` to console.
  - `allocateVariable(...)`: Appends a `MemoryVariable` to the top `StackFrame`.
  - `allocateHeapVariable(type, value)`: Allocates a `(Dynamic)` heap entry and, if `type` is in `classBlueprints`, allocates `addr->propName` heap entries (appending ` [Inherited]` to `displayType` when `p.sourceClass != type`).
  - `freeHeapMemory(addr)`: Removes the heap entry matching `addr` and any member/element entries whose `name` starts with `addr + "->"`.
- **Expression Resolution & Updates**:
  - `getValueOf(name, ctx)`: Searches stack frames top-down, then heap, matching `ctx + "->" + name` (if `ctx` starts with `"0x8"`), `ctx + "." + name`, or `name`.
  - `resolveCompoundExpr(expr)`: Resolves `ptr->Base::member`, `ptr->member`, `obj.Base::member`, `obj.member`, `arr[idx]`, `*ptr`, and `**ptr`.
  - `resolveValue(raw, ctx)`: Returns literals (`Uninitialized`, digits, `-...`, `"..."`) as-is, delegates compound expressions to `resolveCompoundExpr`, or looks up variable values via `getValueOf`.
  - `updateVariableValue(...)` / `updateVariableByAddress(...)`: Updates a variable's `value` (and `pointsTo`/`isPointer` if provided) and calls `saveSnapshot()`.
- **Parser & Statement Interpreter**:
  - `parseAndSimulate(sourceCode)`: Clears history, parses classes/methods/functions, resolves inheritance, and executes `main_0`.
  - `executeBlock(code, ctx)`: Handles:
    - `cout << ...`: Supports string literals, `endl`, variables, compound expressions, and binary `+`, `-`, `*`, `/` arithmetic.
    - `for (init; cond; incr) { ... }`: Supports `<`, `<=`, `>`, `>=`, `!=`, `==` conditions and `+=`, `-=`, `++`, `--` increments (capped at `maxIter = 1000`).
    - `delete ptr` / `delete[] arr`: Frees the heap block pointed to by `ptr`.
    - Free function calls (`func(args)`), object method calls (`obj.method()`), and constructors (`ClassName obj(args);`).
    - Dynamic arrays (`T* arr = new T[N];`) and element assignments (`arr[i] = expr;`, including binary arithmetic).
    - Scope-qualified assignments (`obj.Base::member = val;` or `ptr->Base::member = val;`).
    - Variable declarations (`isKnownType`: `int`, `float`, `double`, `char`, `string`, `bool`, `auto`, or any class in `classBlueprints`), pointers (`*`), references (`&`), and `new ClassName`.
    - Standard assignments (`x = val;`, `*ptr = val;`, `obj.prop = val;`, `ptr->prop = val;`).
    - Skips lines containing `vector` or `return`.

#### `src/bindings.cpp`
Uses `EMSCRIPTEN_BINDINGS(memory_module)` to register:
- Value objects: `MemoryVariable`, `StackFrame`, `MemorySnapshot`.
- Vectors: `VectorMemoryVariable`, `VectorStackFrame`, `VectorString`, `VectorMemorySnapshot`.
- Class: `MemoryManager` with `.constructor<>()`, `getHistory`, `parseAndSimulate`, and `clearHistory`.

#### `src/main.cpp` & `src/test_arr.cpp`
- `src/main.cpp`: Minimal C++ driver that manually calls `engine.allocateVariable("x", "int", "10")` and `engine.allocateVariable("ptr", "int*", "0x1000", true, "0x1000")` and prints `history[2].stack[0].variables`.
- `src/test_arr.cpp`: Driver that calls `engine.parseAndSimulate(...)` on a snippet using `int* arr = new int[5];`, a `for` loop (`arr[i] = i * 10;`), and `cout`, then prints the final `consoleOut` and `heap`.

---

### Frontend UI (`index.html`, `style.css`, `app.js`)

#### `index.html`
- `.left-panel`: Heading `C++ Code Simulator`, `#btn-run` (`Run Code`), `#btn-prev` (`← Prev`), `#step-counter`, `#btn-next` (`Next →`), and `<textarea id="code-input">`.
- `.right-panel`: `<svg id="arrow-canvas">`, `#stack-container` (`Call Stack`), and `#heap-container` (`Heap Memory`).
- Loads `memory_engine.js` followed by `app.js`.

#### `style.css`
- Dark VS Code-inspired palette (`#1e1e1e`, `#252526`, `#2d2d2d`, `#3e3e42`).
- `.left-panel` (35% width) and `.right-panel` (65% width, `position: relative`).
- `.stack-frame` with purple left border (`#c586c0`) and `slideIn` animation.
- `.object-box` and `.object-header` for nested object member grouping.
- `#arrow-canvas` (`position: absolute; pointer-events: none; z-index: 10;`) and `.pointer-arrow` dashed animation.

#### `app.js`
- Initializes `engine = new Module.MemoryManager()` inside `createMemoryEngine().then(...)`.
- Dynamically creates `<div id="console-container">` inside `.right-panel` once on initialization.
- `#btn-run` click handler calls `engine.parseAndSimulate(codeInput.value)`, copies `engine.getHistory()` into `historyStates`, and calls `updateUI()`.
- `updateUI()`:
  - Updates `#step-counter` and enables/disables `#btn-prev` / `#btn-next`.
  - Groups stack variables containing `.` into `.object-box` containers; hides `__arg*` variables and renders `"Object"` sentinel variables as hidden `<div id="var-${v.address}" style="display:none;">` elements so arrows can still target them.
  - Groups heap variables containing `->` into `Heap Object: [addr]` boxes.
  - Renders `state.consoleOut` lines into `#console-container`.
  - Schedules `drawArrows(state)` after `50ms`.
- `drawArrows(state)`:
  - Clears `#arrow-canvas` and defines `#arrowhead` (yellow `#ffcc00`) and `#refhead` (green `#4CAF50`) SVG markers.
  - Draws cubic Bezier curves between `var-${v.address}` and `var-${v.pointsTo}` for all pointer/reference variables.

---

## 5. Getting Started

### Prerequisites
- **To run the visualizer**: Any modern web browser (Chrome, Edge, Firefox, Safari) and a local static HTTP server (e.g., Python 3, Node `serve`, or VS Code Live Server).
  > **Note**: Serving over HTTP is recommended rather than opening `index.html` via `file://`, because browsers restrict `fetch()` / `WebAssembly.instantiateStreaming` on local `file://` URLs.
- **To rebuild the WebAssembly engine** *(only needed if you edit `src/*.cpp` or `src/*.h`)*: [Emscripten SDK (`emcc`)](https://emscripten.org/).
- **To run native C++ tests** *(optional)*: A C++17 compiler such as `g++` or `clang++`.

### Running the Web App Locally
1. Clone the repository:
   ```bash
   git clone https://github.com/DhruvSPatel6113/cpp_memory_visualizer.git
   cd cpp_memory_visualizer
   ```
2. Start a local HTTP server from the repository root:
   ```bash
   python -m http.server 8000
   ```
3. Open `http://localhost:8000` in your browser.

### Rebuilding the WebAssembly Engine (`memory_engine.js` & `memory_engine.wasm`)
No build script is included in the repository. Based on `src/bindings.cpp` and the `createMemoryEngine` factory in `memory_engine.js`, recompile from the repository root with Emscripten using:
```bash
emcc src/MemoryManager.cpp src/bindings.cpp \
  -O2 -std=c++17 \
  -lembind \
  -s MODULARIZE=1 \
  -s EXPORT_NAME="createMemoryEngine" \
  -o memory_engine.js
```

---

## 6. Testing & Verification

### Existing Native C++ Test Harnesses
The `src/` directory includes two C++ test source files:
- `src/main.cpp`: Tests manual `MemoryManager::allocateVariable` and snapshot retrieval (`history[2].stack[0].variables`).
- `src/test_arr.cpp`: Tests `MemoryManager::parseAndSimulate` with `int* arr = new int[5];`, a `for` loop, and `cout << arr[0] << endl;`.

Compile and run them natively with `g++`:
```bash
g++ -std=c++17 src/test_arr.cpp src/MemoryManager.cpp -o test_arr
./test_arr

g++ -std=c++17 src/main.cpp src/MemoryManager.cpp -o test_engine
./test_engine
```
*(Note: `src/test_arr`, `src/test_engine`, and `src/test_inherit` are pre-built binaries already present in `src/`.)*

### Manual Browser Verification
After starting the local HTTP server, paste a test snippet into the editor and verify:
- **Stack & Pointers**: `int x = 10; int* p = &x; int& r = x;` shows `x`, `p` (yellow arrow to `x`), and `r` (green arrow to `x`).
- **Heap & Arrays**: `int* arr = new int[3]; arr[1] = 42; delete[] arr;` creates and then removes the heap array block.
- **Classes & Inheritance**: Defining a `Base` and `Derived : public Base` class and instantiating `Derived d;` renders `[Inherited]` badges and logs `~ Destructor called: d` when `main()` exits.

---

## 7. Developer Editing Guide

### Common Extension Recipes

1. **Add a New Supported Primitive Type**
   - In `src/MemoryManager.cpp`:
     - Add the type name to `MemoryManager::isKnownType()` (line ~637).
     - Add the type name to `vRegex` inside `MemoryManager::parseAndSimulate()` (line ~241) if it should also be recognized as a class member variable.
   - Recompile `memory_engine.js` / `memory_engine.wasm` with `emcc`.

2. **Support a New C++ Statement or Expression**
   - Statement-level syntax (e.g., `while`, `if`, compound operators): Add a regex check inside `MemoryManager::executeBlock()` in `src/MemoryManager.cpp`, perform the state mutation, call `saveSnapshot()` (or use `allocateVariable` / `updateVariableValue` which call it automatically), and `continue;`.
   - Expression-level syntax (e.g., new pointer/member access forms): Add a branch in `MemoryManager::resolveCompoundExpr()` or `MemoryManager::resolveValue()` in `src/MemoryManager.cpp`.

3. **Add a New Field to `MemoryVariable` or `MemorySnapshot`**
   - Add the field to the struct in `src/MemoryModel.h`.
   - Register `.field("fieldName", &StructName::fieldName)` in `src/bindings.cpp`.
   - Recompile Wasm with `emcc`.
   - Read and render the new field in `updateUI()` or `drawArrows()` in `app.js`.

4. **Customize Memory Cards or Arrow Appearance**
   - Card layout and DOM grouping: Edit `updateUI()` in `app.js`.
   - Arrow colors, dash patterns, or Bezier curve geometry: Edit `drawArrows(state)` in `app.js`.
   - Colors, fonts, borders, and animations: Edit `style.css`.

### Important Gotchas
- **Regex-based parser, not a full compiler**: `parseAndSimulate()` and `executeBlock()` parse line-by-line with `std::regex`. Statements must generally be single-line; `if`, `while`, `switch`, `vector`, and `return` statements are not executed (`vector` and `return` lines are explicitly skipped).
- **`main()` signature**: `parseAndSimulate()` looks specifically for `"main_0"`, so `main` must take zero parameters (`int main()`).
- **Loop iteration cap**: `for` loops in `executeBlock()` are capped at `maxIter = 1000` to prevent infinite loops from freezing the browser tab.
- **Unused `currentLine` field**: `MemorySnapshot::currentLine` is populated by `@@@<line>@@@` markers in C++ and exposed in `src/bindings.cpp`, but `app.js` does not currently highlight the active line in `#code-input`.
- **Recompilation required for C++ changes**: Editing `src/*.cpp` or `src/*.h` has no effect in the browser until you rebuild `memory_engine.js` and `memory_engine.wasm`.

---

## Output & Screenshots

### C++ Memory Visualizer — Stack & Heap Stepper
Step-by-step C++ WebAssembly execution showing Call Stack (`main()`) and Heap allocations (`0x8000`, `0x8004`) with pointer arrows.

![C++ Memory Visualizer — Stack & Heap Stepper](screenshots/output.png)
