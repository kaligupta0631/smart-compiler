# Smart-C Compiler with ML/RL-Based Adaptive Optimization

<div align="center">

⚡ A complete end-to-end compiler for a C-like language with intelligent optimization selection via Machine Learning and Reinforcement Learning.

</div>

---

## Features

- **Full Compiler Pipeline**: Source Code → Lexer → Parser → AST → TAC (IR) → Optimizer → Assembly
- **5 Optimization Passes**: Constant Folding, Dead Code Elimination, CSE, Copy Propagation, Loop-Invariant Code Motion
- **ML-Based Optimization**: RandomForest classifier predicts optimal pass combinations from IR features
- **RL-Based Optimization**: Q-Learning agent learns adaptive optimization strategies through episodes
- **Web Interface**: Interactive playground with code editor, metrics dashboard, and comparison views
- **CLI**: Full command-line interface for all operations

## Quick Start

### 1. Install Dependencies

```bash
pip install ply flask scikit-learn numpy
```

### 2. Train the Models

```bash
python train_models.py
```

### 3. Start the Web Interface

```bash
python main.py web
```

Open [http://localhost:5000](http://localhost:5000) in your browser.

### 4. CLI Usage

```bash
# Compile a file (normal mode)
python main.py compile tests/programs/01_arithmetic.mc

# Compile with ML optimization
python main.py compile tests/programs/01_arithmetic.mc --mode ml

# Compile with RL optimization
python main.py compile tests/programs/01_arithmetic.mc --mode rl

# Compare all modes
python main.py compare tests/programs/01_arithmetic.mc

# Run all tests
python main.py test
```

## Project Structure

```
mini-compiler/
├── main.py                  # CLI entry point
├── train_models.py          # ML/RL training script
├── requirements.txt         # Python dependencies
│
├── lexer/                   # Phase 2: Tokenizer (PLY-based)
│   └── lexer.py
│
├── parser/                  # Phase 3: LALR(1) Parser (PLY-based)
│   └── parser.py
│
├── ast_nodes/               # Phase 3: AST Node Definitions
│   └── nodes.py             #   20+ node types using dataclasses
│
├── ir/                      # Phase 4: Intermediate Representation
│   └── tac_generator.py     #   Three Address Code generator
│
├── optimizer/               # Phases 6-9: Optimization
│   ├── __init__.py          #   PassManager
│   ├── passes/              #   Classical optimization passes
│   │   ├── constant_folding.py
│   │   ├── dead_code.py
│   │   ├── cse.py
│   │   ├── copy_propagation.py
│   │   └── loop_optimization.py
│   ├── ml/                  #   ML-based optimization
│   │   ├── feature_extractor.py
│   │   └── model.py
│   └── rl/                  #   RL-based optimization
│       └── q_agent.py
│
├── codegen/                 # Phase 5: Code Generation
│   └── asm_generator.py     #   Pseudo-assembly output
│
├── runtime/                 # Phase 9: Smart Pipeline
│   └── pipeline.py          #   End-to-end compilation pipeline
│
├── web/                     # Phase 10: Web Interface
│   ├── app.py               #   Flask application
│   └── templates/
│       └── index.html       #   Interactive playground
│
├── tests/                   # Phase 11: Testing
│   ├── programs/            #   Sample Mini-C programs
│   ├── test_pipeline_quick.py
│   ├── test_optimizer_quick.py
│   └── test_smart_pipeline.py
│
├── docs/                    # Documentation
│   └── language_spec.md     #   Mini-C language specification
│
└── logs/
    └── PROGRESS.md          #   Development progress tracker
```

## Architecture

```
┌─────────┐    ┌────────┐    ┌─────┐    ┌─────┐    ┌────────────┐    ┌─────────┐
│ Source   │───>│ Lexer  │───>│Parse│───>│ AST │───>│ TAC (IR)   │───>│Assembly │
│ Code     │    │ (PLY)  │    │(PLY)│    │     │    │ Generator  │    │ Codegen │
└─────────┘    └────────┘    └─────┘    └─────┘    └──────┬─────┘    └─────────┘
                                                          │
                                                  ┌───────▼───────┐
                                                  │  Optimizer    │
                                                  │  PassManager  │
                                                  ├───────────────┤
                                                  │ • Const. Fold │
                                                  │ • Dead Code   │
                                                  │ • CSE         │
                                                  │ • Copy Prop   │
                                                  │ • Loop Opt    │
                                                  └───────┬───────┘
                                                          │
                                          ┌───────────────┼───────────────┐
                                          │               │               │
                                    ┌─────▼─────┐  ┌─────▼─────┐  ┌─────▼─────┐
                                    │  Normal    │  │  ML Model │  │  RL Agent │
                                    │  (all/none)│  │ (predict) │  │ (Q-table) │
                                    └───────────┘  └───────────┘  └───────────┘
```

## Mini-C Language

Mini-C supports:
- **Types**: `int`, `float`, `void`, `bool`, `char`
- **Variables**: declarations with optional initialization
- **Control Flow**: `if`/`else`, `while`, `for`, `do-while`
- **Functions**: with parameters and return values
- **Arrays**: single-dimension with indexing
- **Operators**: arithmetic, comparison, logical, assignment
- **Comments**: single-line (`//`) and multi-line (`/* */`)

Example:
```c
int fib(int n) {
    if (n <= 1) {
        return n;
    }
    return fib(n - 1) + fib(n - 2);
}

int main() {
    int result = fib(10);
    return result;
}
```

## Optimization Results

On constant-heavy programs:
| Mode | TAC Instructions | Reduction |
|------|:---:|:---:|
| Normal | 13 | — |
| ML Optimized | 1 | **92.3%** |
| RL Optimized | 1 | **92.3%** |

## Technologies

| Component | Technology |
|-----------|------------|
| Lexer/Parser | PLY (Python Lex-Yacc) |
| ML Model | scikit-learn (RandomForest) |
| RL Agent | Custom Q-Learning |
| Web Interface | Flask + CodeMirror |
| Language | Python 3.10+ |

## License

This project is for educational purposes.
