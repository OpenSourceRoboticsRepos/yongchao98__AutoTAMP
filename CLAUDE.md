# CLAUDE.md

AutoTAMP (ICRA 2024, arXiv 2306.06531): a language model translates an instruction into
Signal Temporal Logic (STL), a mixed-integer planner turns the STL into a timed
trajectory, and the model is asked again when the STL has a syntax error or the
trajectory does not fit the instruction.

## Code

- `autotamp_single_agent.py`: main script; settings are edited at the top (domain, model, path).
- `env_and_optimize_single_agent.py`: `NL2action()` = worlds, prompts, both check loops;
  `test()` = pre-order STL list -> `Node` tree -> `plan()`.
- `PWLPlan.py`: `plan()`, the STL planner (piece-wise linear path, MILP, Gurobi; several agents).
- `openai_func.py`: OpenAI calls (openai 0.27), prompts, rule-based syntax check, state sequence.
- `llm_task_plan.py`: baseline in which the model writes the trajectory itself.
- `AutoTAMP_plotting.ipynb`, `Example_results/`: recorded multi-agent plans of Fig. 4.
- `experiment_result/`: instructions; few recorded results.
- The multi-agent script, SayCan, the feedback baseline, the success checkers and the 1400
  test cases of the paper are not in the repository.

## Docker (replication files, no key and no licence needed)

- `Dockerfile`: Python 3.10, OR-Tools CP-SAT (default) or HiGHS instead of Gurobi.
- `docker/gurobi_highs/`: the few gurobipy calls the planner uses, on HiGHS or CP-SAT.
- `docker/demo/run_demo.py`: `default | recorded | pin | multi | house | chip`.
- `docker/demo/pipeline.py`: unmodified `NL2action()` with scripted answers or a local model.
- `docker/demo/check_syntax.py`: authors' syntax checks against a real parser.
- `docker/demo/scenarios.py`, `stl_check.py`: worlds and formulas; independent STL checker.

    docker build -t osrr/yongchao98__autotamp:demo .
    docker run --rm --cpus=2 osrr/yongchao98__autotamp:demo
    docker run --rm --cpus=2 osrr/yongchao98__autotamp:demo house 1 7 --parser authors

`MILP_SOLVER=cpsat|highs`; `HIGHS_TIME_LIMIT` (seconds per plan, both solvers) replaces the planner's own limit of 2000 s.

The demo prints each criterion; its exit code only covers the working parts (`-e STRICT=1` for all). `docker/README.md` has all options, also for a real key or Gurobi licence. `docker/demo/scripted_server.py` gives the scripted answers, `check_remarks.py` shows the remarks of the PR.
