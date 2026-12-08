# Diet Optimization with Genetic Algorithms (Java)

A reusable **Genetic Algorithm (GA) library** written from scratch in Java, applied to a classic optimization problem: finding the **cheapest combination of foods that still meets daily nutritional requirements**.

## GA Library Features

The engine (`GeneticAlgorithm`) is fully configurable and problem-agnostic:

| Component | Options |
|---|---|
| **Chromosome encoding** | Binary, Integer, Real-valued |
| **Selection** | Roulette wheel, Tournament |
| **Crossover** | One-point, Two-point, Uniform |
| **Mutation** | Bit-flip (binary), random reset (integer), perturbation (real) |
| **Replacement** | Generational, Elitism, Steady-state |
| **Constraints** | Pluggable `InfeasibilityHandler` to repair invalid solutions |
| **Fitness** | Pluggable `FitnessFunction` interface |

Population size, generation count, crossover rate and mutation rate are all set through setters, so a new problem only needs a fitness function and, optionally, a repair strategy.

## Case Study: Diet Problem

Choose how many servings of each food to eat so that cost is as low as possible while meeting:
- **≥ 2000 calories**
- **≥ 50 g protein**

| Food | Cost / serving | Calories | Protein |
|---|---|---|---|
| Chicken | $2.50 | 165 | 31 g |
| Rice | $0.50 | 130 | 2.7 g |
| Milk | $0.80 | 103 | 8 g |
| Eggs | $1.20 | 155 | 13 g |
| Broccoli | $0.70 | 55 | 5 g |

**Setup:** integer chromosomes (servings per food), population 50, 30 generations, roulette-wheel selection, one-point crossover, elitism, penalty-based fitness, plus a repair step for infeasible solutions.

### Sample Run

```
Generation 0: Best Fitness = 984.40
Generation 10: Best Fitness = 988.10
Generation 20: Best Fitness = 988.70

=== Results ===
Rice: 10 servings, Milk: 1, Eggs: 4, Broccoli: 1
Total Cost: $11.30
Total Calories: 2078.0
Total Protein: 92.0g
```

Results vary between runs because the GA is stochastic.

## Project Structure

```
SoftComputingGA/
├── GeneticAlgorithm.java      GA engine (selection, crossover, mutation, replacement)
├── Chromosome.java            abstract chromosome
├── BinaryChromosome.java      binary encoding
├── IntegerChromosome.java     integer encoding
├── RealChromosome.java        real-valued encoding
├── FitnessFunction.java       fitness interface
├── InfeasibilityHandler.java  constraint-repair interface
└── DietCaseStudy.java         diet optimization example (entry point)
```

## Run It

```bash
cd SoftComputingGA
javac -d ../out *.java
java -cp ../out DietCaseStudy
```
